# Tutorial 7: Foundation Models — Fine-Tuning & Deploying Cosmos 3 (DriveDC)

- **Sense–Plan–Act Classification:** `Slot: Sense → Act` | `Span: 3 (End-to-End VLA)` | `Regime: Foundation Model Fine-Tuning & Distillation`

In Tutorials 4–6, you built a classical navigation stack (`Nav2`), trained a small convolutional behavior-cloning policy (`av_imitation`), and trained an RL policy in simulation (`PPO`). In this capstone tutorial, you apply the **exact same Sense–Plan–Act contracts (`R1`) and data-to-deployment harness (`R3`, `R4`)** to **DriveDC**, a Vision-Language-Action (VLA) diffusion policy fine-tuned from **NVIDIA Cosmos 3** (`Cosmos3-Edge-Policy-DROID`).

Instead of mapping one image directly to one instantaneous command, DriveDC takes a single forward-facing RGB image $I_t$ plus a natural-language instruction $l_t$ (such as `"loop_ccw"` or `"pass_right"`) and predicts a **32-step future action chunk** in $\mathbb{R}^9$ (`3D translation` + `6D continuous rotation`).

## Prerequisites

- Completed [Tutorial 5: Imitation Learning](imitation_learning.md) with recorded `.db3` (SQLite3) ROS 2 driving bags from your car.
- Completed [Tutorial 4: Navigation](navigation.md) (`car.lua` calibrated and `/ackermann_curvature_drive` verified).
- **TACC account & course allocation** (set up in Week 1 — e.g., Lonestar6 `ls6.tacc.utexas.edu` or Vista `vista.tacc.utexas.edu` — for dataset conversion, evaluation, and fine-tuning).
- Car reachable over WireGuard VPN (and optionally an **8 GB+ UTCS GPU workstation** such as `nuummite.cs.utexas.edu` for low-latency live INT4 serving).

## Learning Objectives

- Run robotics data pipelines, offline VLA diagnostics, and Slurm GPU jobs (`idev` / `sbatch`) on **TACC** (`$WORK` and `$SCRATCH`).
- Convert raw ROS 2 driving bags into **LeRobot v3** datasets using episode-level (session-level) train/val/test splits and $\mathbb{R}^9$ (`pos_xyz + rot6d`) relative pose deltas.
- Understand Cosmos 3's two-tower architecture (frozen VLM **Reasoner** + fine-tuned diffusion **Generator**) and why `mode="joint"` training prevents action collapse while `mode="policy"` validation prevents **causal leakage**.
- Visually debug VLA action-chunk predictions against ground truth (`check_roboracer_predictions.py`) *before* touching hardware.
- Understand 7B→4B distillation and NF4/INT4 quantization (`31 GB → ~5.7 GB` total footprint) and safely deploy the 15 Hz receding-horizon chunk-buffered client (via a TACC SSH tunnel or an 8 GB+ UTCS GPU desktop) with **Understand-Before-It-Acts** dry-run verification.
- Synthesize quantitative and qualitative tradeoffs across all four paradigms (`Classical Nav2`, `CNN BC`, `PPO RL`, and `Cosmos 3 VLA`).

---

## Background: Why Cosmos 3 Needs First-Principles Robotics Debugging

Four real engineering failures discovered during the development of DriveDC show why fundamentals from Tutorials 1–6 scale directly to 4B–7B foundation models:

1. **Action Collapse (`mode="policy"` vs. `mode="joint"`):** When fine-tuned solely in `mode="policy"`, the shared Generator backbone had to reconstruct future video frames *and* predict actions from a single frame—collapsing to straight-line driving. Mixing `forward_dynamics`, `inverse_dynamics`, and `policy` objectives per sample (`mode="joint"`) restored responsive turning, while keeping validation strictly in `mode="policy"`.
2. **Causal Leakage (`mode="inverse_dynamics"`):** Validating in `inverse_dynamics` gave a deceptively low loss because the model received **real future video frames**—effectively reading off a turn that had already happened rather than predicting it causally (violating `R1`!).
3. **Observational Aliasing:** When the same hallway or intersection appears in clockwise and counter-clockwise recordings (or `pass_left` vs. `pass_right` vs. `wait`), a model that ignores language regresses to the mean straight path. Standardizing minimal-pair direction tokens resolves the ambiguity.
4. **Normalization Drift:** Expanding a dataset changes velocity mean and yaw range. `minmax` action normalization statistics (`compute_roboracer_stats.py`) must be recomputed and versioned alongside every model checkpoint.

---

## Tutorial Steps

### 1. TACC HPC Setup & Bag Quality Audit

Log in to your assigned **TACC** cluster (`ssh <tacc-user>@<tacc-host>`, e.g., `ls6.tacc.utexas.edu` or `vista.tacc.utexas.edu`). Keep TACC storage quotas and policies in mind:

- **`$HOME`**: Small quota — do not store virtualenvs, HF caches, datasets, or checkpoints here.
- **`$WORK`**: Persistent across purges — store your `ut-av/dcdrive` checkout, `.venv`, and model checkpoints here.
- **`$SCRATCH`**: High-capacity fast filesystem (subject to TACC's periodic purge policy) — store `UV_CACHE_DIR`, `HF_HOME`, `.db3` bags, LeRobot datasets, and evaluation plots here.

!!! warning "Never run GPU workloads on TACC login nodes"
    Login nodes (`login1`, `login2`, ...) are shared among all users for SSH, file transfers, and submitting Slurm jobs. Heavy `uv` builds, dataset conversions, training, and model inference **must** run on compute nodes via `idev` (interactive) or `sbatch` (batch).

Configure your cache paths on TACC (consider adding the exports to `~/.bashrc`) and clone [`ut-av/dcdrive`](https://github.com/ut-av/dcdrive) (`roboracer-action-policy` branch) into `$WORK`:

```bash
export UV_CACHE_DIR="$SCRATCH/.cache/uv"
export HF_HOME="$SCRATCH/.cache/huggingface"
mkdir -p "$UV_CACHE_DIR" "$HF_HOME" "$SCRATCH/roboracer_bags" "$WORK/models"

git clone -b roboracer-action-policy https://github.com/ut-av/dcdrive.git "$WORK/dcdrive"
cd "$WORK/dcdrive"
```

Install the Python environment (if `uv` is not loaded yet, run `curl -LsSf https://astral.sh/uv/install.sh | sh`; use `--group cu128-train` for CUDA 12.x systems or `--group cu130-train` for CUDA 13.x systems):

```bash
cd "$WORK/dcdrive"
uv venv --python 3.13
UV_CACHE_DIR="$UV_CACHE_DIR" uv sync --group cu128-train --extra train
UV_CACHE_DIR="$UV_CACHE_DIR" VIRTUAL_ENV=.venv .venv/bin/uv pip install bitsandbytes
```

Stage the course-provided distilled INT4 checkpoint and `Wan2.2_VAE_fp16.pth` from your course `$COURSE_SHARED` directory on TACC (or the course Hugging Face link announced on Canvas) into `$WORK/models/`, and point `tokenizer.vae_path` inside `config.json` to your copy:

```bash
cp -r "$COURSE_SHARED/model_best_4200_int4" "$WORK/models/"
cp "$COURSE_SHARED/Wan2.2_VAE_fp16.pth" "$WORK/models/"

python3 -c '
import json, os, pathlib
cfg_path = pathlib.Path(os.environ["WORK"]) / "models/model_best_4200_int4/config.json"
cfg = json.loads(cfg_path.read_text())
cfg["tokenizer"]["vae_path"] = str(pathlib.Path(os.environ["WORK"]) / "models/Wan2.2_VAE_fp16.pth")
cfg_path.write_text(json.dumps(cfg, indent=2) + "\n")
'
```

Transfer 2–4 clean driving bags from your Tutorial 5 collection (on your car or UTCS lab machine) to TACC `$SCRATCH/roboracer_bags/`:

```bash
# Run from the machine holding your .db3 bags (car over WireGuard or UTCS lab machine)
rsync -avP ~/roboracer_ws/data/rosbags/<bag_dir> <tacc-user>@<tacc-host>:"\$SCRATCH/roboracer_bags/"
```

Start an interactive TACC compute session (`idev`, adjusting `-p` queue and `-A <allocation>` for your TACC system, e.g. `-p gpu-a100-small` on Lonestar6 or `-p gh-dev` on Vista) and audit your bags for odometry glitches before training or evaluation:

```bash
idev -p gpu-a100-small -N 1 -n 1 -t 01:00:00 -A <allocation>
# Wait for compute prompt (e.g. c301-001$):
cd "$WORK/dcdrive"
.venv/bin/python3 scan_roboracer_bag_quality.py --bags-dir "$SCRATCH/roboracer_bags"
```

> Why audit first? A single bag with dropped `/odom` frames or corrupted timestamps produces NaN pose deltas that silently poison normalization statistics.

### 2. Convert ROS 2 Bags to LeRobot v3 (Session-Level Splits)

On your TACC compute node, create a session-level split file `team_bag_split.json` with `"train"`, `"eval"`, and `"test"` keys listing your team's bag directory names (see `roboracer_bag_split.json` for the JSON structure). Then run `convert_roboracer_to_lerobot.py` to pair camera frames with nearest-timestamp `/odom` readings and compute relative $\mathbb{R}^9$ pose deltas (`[dx, dy, dz, rot6d]`) — `--subgoal-lookahead-s` defaults to `0.0` to match the shipped checkpoints:

```bash
cd "$WORK/dcdrive"
.venv/bin/python3 convert_roboracer_to_lerobot.py \
  --bags-dir "$SCRATCH/roboracer_bags" \
  --output-dir "$SCRATCH/roboracer_lerobot_train" \
  --bag-split-json team_bag_split.json \
  --split train
```

Repeat with `--split eval` (note: `"eval"`, not `"val"`) and `--split test` into separate output directories (`$SCRATCH/roboracer_lerobot_eval`, `$SCRATCH/roboracer_lerobot_test`) using separate recording bags listed in your split JSON. Then compute corpus-level `minmax` action normalization stats from the **train split only**:

```bash
.venv/bin/python3 compute_roboracer_stats.py --train-root "$SCRATCH/roboracer_lerobot_train"
```

> **Why split by recording session, not by frame?** At 15–30 Hz, consecutive frames are 33–67 ms apart and nearly identical. Random frame-level splitting leaks near-duplicate frames into validation and hides overfitting.

!!! success "Lab Notebook — Step 1 (Data Conversion & Normalization)"
    1. Document how many bags, episodes, and total frames your team converted into LeRobot v3.
    2. Explain in 2–3 sentences why DriveDC uses **relative $\mathbb{R}^9$ (`pos_xyz + rot6d`) pose deltas** instead of global `(x, y)` coordinates or Euler yaw angles.
    3. Record the `minmax` velocity and yaw ranges printed by `compute_roboracer_stats.py`.

### 3. Inspect Training Config & Check Causal Leakage Visually on TACC

Open and inspect `cosmos_framework/configs/base/experiment/action/posttrain_config/action_policy_roboracer_nano.py`:

- Notice **`keys_to_select`**: only the Generator expert, timestep embedder, and action bridges train; the vision-language **Reasoner stays frozen** so a few hours of driving data does not overwrite pretrained visual grounding.
- Notice **`dataloader_train` (`mode="joint"`)** vs. **`dataloader_val` (`mode="policy"`)**.

Run `check_roboracer_predictions.py` on held-out test episodes using the distilled Hugging Face INT4 checkpoint in **deployable `policy` mode** (single RGB frame + instruction) and compare against **`inverse_dynamics` mode** (which leaks future frames). You can run these commands inside your active `idev` GPU session or submit them as a Slurm batch job (`sbatch eval_vla.slurm`):

```bash
#!/bin/bash
#SBATCH -J vla-eval
#SBATCH -o %x_%j.out
#SBATCH -p gpu-a100-small          # or gh-dev on Vista; check your TACC system's GPU queue
#SBATCH -N 1
#SBATCH -n 1
#SBATCH -t 00:30:00
#SBATCH -A <allocation>

export UV_CACHE_DIR="$SCRATCH/.cache/uv"
export HF_HOME="$SCRATCH/.cache/huggingface"
cd "$WORK/dcdrive"

.venv/bin/python3 check_roboracer_predictions.py \
  --checkpoint-path "$WORK/models/model_best_4200_int4" \
  --dataset-root "$SCRATCH/roboracer_lerobot_test" \
  --mode policy \
  --plot-dir "$SCRATCH/vla_eval_policy"

.venv/bin/python3 check_roboracer_predictions.py \
  --checkpoint-path "$WORK/models/model_best_4200_int4" \
  --dataset-root "$SCRATCH/roboracer_lerobot_test" \
  --mode inverse_dynamics \
  --plot-dir "$SCRATCH/vla_eval_invdyn"
```

Copy the generated trajectory plots, curvature/velocity curves, and camera-frame heading arrows back to your laptop to inspect them:

```bash
# Run on your laptop
rsync -avP <tacc-user>@<tacc-host>:"\$SCRATCH/vla_eval_*" ./
```

*(Optional fine-tuning on TACC: launch `torchrun` training scripts against `$SCRATCH/roboracer_lerobot_train` inside a multi-GPU or single-GPU `sbatch` script targeting `gpu-a100` / `gh`, saving checkpoints to `$WORK` or `$SCRATCH`.)*

!!! success "Lab Notebook — Step 2 (Visual Prediction & Causal Leakage Analysis)"
    1. Include side-by-side trajectory and camera-overlay plots from `vla_eval_policy` and `vla_eval_invdyn`.
    2. Explain why `mode="inverse_dynamics"` achieves lower error offline yet **cannot drive a real car**, and relate this directly to the **Understand-Before-It-Acts** principle.

### 4. Launch the Quantized VLA Server & Smoke-Test (Off-Car)

Recall the Orin Nano memory budget (`8 GB` unified CPU+GPU RAM):
- Full BF16 4B model: `~8.34 GB` (exceeds Orin Nano memory)
- Distilled 4B **INT4/NF4 checkpoint (`4.3 GB`) + fp16 Wan2.2 VAE (`1.4 GB`) = `~5.7 GB`**

Choose **either** of the two supported tethered serving options:

#### Option A: Serve from a TACC GPU Compute Node + SSH Tunnel

Start an interactive GPU allocation on TACC (`idev`), note the assigned compute node hostname (`hostname -s`, e.g., `c301-001`), and launch the WebSocket server:

```bash
idev -p gpu-a100-small -N 1 -n 1 -t 01:00:00 -A <allocation>
hostname -s   # example output: c301-001

export HF_HOME="$SCRATCH/.cache/huggingface"
cd "$WORK/dcdrive"
.venv/bin/python3 -m cosmos_framework.scripts.action_policy_server_roboracer \
  --checkpoint-path "$WORK/models/model_best_4200_int4" \
  --vae-path "$WORK/models/Wan2.2_VAE_fp16.pth" \
  --eval-root "$SCRATCH/roboracer_lerobot_eval" \
  --port 18766 \
  > "$SCRATCH/roboracer_int4_server.log" 2>&1 &

tail -f "$SCRATCH/roboracer_int4_server.log"
```

From the car (or from a WireGuard-connected laptop), forward local port `18766` through the TACC login node to `<compute-node>:18766`:

```bash
# Run on the car in a separate terminal (then client uses --server-ip 127.0.0.1 --server-port 18766):
ssh -N -L 18766:<compute-node>:18766 <tacc-user>@<tacc-host>
```

> **Note on TACC tunnels & latency:** SSH port forwarding routes frames through the TACC login node, adding WAN latency compared to a lab-local GPU. Keep your `idev` session running only while testing and exit `idev` when finished so you do not consume allocation hours.

#### Option B: Serve from an 8 GB+ UTCS GPU Desktop (e.g., `nuummite.cs.utexas.edu`)

Because the distilled INT4 model + fp16 VAE uses `~5.7 GB` VRAM, an 8 GB+ UTCS GPU desktop (such as `nuummite.cs.utexas.edu` with its NVIDIA T1000 8 GB) can host live inference directly over campus/WireGuard for lower latency, while heavy fine-tuning stays on TACC. Place caches and checkpoints under `/var/local/$USER` rather than `$HOME`:

```bash
nvidia-smi   # verify GPU memory is free
cd /var/local/$USER/dcdrive
CUDA_VISIBLE_DEVICES=0 \
setsid nohup .venv/bin/python3 \
  -m cosmos_framework.scripts.action_policy_server_roboracer \
  --checkpoint-path /var/local/$USER/models/model_best_4200_int4 \
  --vae-path /var/local/$USER/models/Wan2.2_VAE_fp16.pth \
  --eval-root /var/local/$USER/roboracer_lerobot_eval \
  --port 18766 \
  < /dev/null > /tmp/roboracer_int4_server_$USER.log 2>&1 &

tail -f /tmp/roboracer_int4_server_$USER.log
```

Wait until you see `"ready"` + `"listening on ws://0.0.0.0:18766"`. Run a quick WebSocket smoke test (pointing at `ws://localhost:18766` via your tunnel or on the server host) to confirm `curvature` is roughly in `[-1, 1]` and `velocity` in `[0, 2]` with no `NaN`:

```bash
python3 - <<'EOF'
import asyncio, msgpack, numpy as np, websockets

async def main():
    async with websockets.connect("ws://localhost:18766", max_size=None) as ws:
        print("handshake:", msgpack.unpackb(await ws.recv(), raw=False))
        image = (np.random.rand(256, 256, 3) * 255).astype(np.uint8)
        await ws.send(msgpack.packb({"image": image.tobytes(), "shape": list(image.shape), "direction": "loop_ccw"}))
        res = msgpack.unpackb(await ws.recv(), raw=False)
        print("curvature[:5]:", res["curvature"][:5], "velocity[:5]:", res["velocity"][:5])

asyncio.run(main())
EOF
```

### 5. Understand-Before-It-Acts Dry Run & Live Car Rollout (15 Hz)

On your car (`ssh utavXX@<car-ip>`):

1. Verify reachability to your inference endpoint:
   - **TACC Option A:** confirm your SSH tunnel terminal (`ssh -N -L 18766:<compute-node>:18766 <tacc-user>@<tacc-host>`) is open (`SERVER_IP=127.0.0.1`).
   - **UTCS GPU Desktop Option B:** confirm VPN/network reachability to your GPU workstation (`SERVER_IP=<gpu-host-ip>`).
2. Start the base sensor/VESC nodes (`airfield project up teleop` or `navstack` camera + VESC + GUI).
3. Copy `car_deploy/roboracer_chunk_buffered_client.py` from your `ut-av/dcdrive` checkout onto the car and run inside `airfield package shell ut_automata` (`ut_automata` includes `python3-websockets` and `python3-msgpack`; copying to `/tmp/roboracer_chunk_buffered_client.py` or `~/roboracer_ws/packages/ut_automata/` works directly), then run a **dry-run sanity check FIRST** (no `--live` flag — prints predictions without publishing to `/ackermann_curvature_drive`):

```bash
python3 /tmp/roboracer_chunk_buffered_client.py \
  --server-ip <127.0.0.1-or-gpu-host-ip> \
  --server-port 18766 \
  --direction loop_ccw
```

Verify on the terminal and `ut_automata gui` that predicted curvatures and velocities respond sensibly when you point the car left vs. right by hand.

4. Now run **live** with `R1` held for autonomy (and `L1` / release `R1` ready for instant human override; recall the VESC `0.5 s` watchdog means the chunk buffer publishes continuously at 15 Hz):

```bash
python3 /tmp/roboracer_chunk_buffered_client.py \
  --server-ip <127.0.0.1-or-gpu-host-ip> \
  --server-port 18766 \
  --live \
  --direction loop_ccw
```

5. Tear down cleanly with `airfield project down` when finished, stop your server process, close the SSH tunnel, and exit your TACC `idev` allocation (or `scancel` your Slurm job).

!!! success "Lab Notebook — Step 3 (Dry-Run & Live VLA Rollout)"
    1. Paste terminal output from your **dry-run** check showing predicted `(velocity, curvature)` values when pointing the car at a left turn vs. a straight hallway.
    2. Include a video of your live `--direction loop_ccw` car rollout and document observed inference latency vs. 15 Hz chunk-buffer smoothness and failure modes.

### 6. Phase 1 Capstone: Cross-Paradigm Evaluation (`R6`)

You have now operated **four distinct Sense–Plan–Act paradigms** on the same UT-AUTOmata car and software contracts. Complete the capstone comparison table in your Lab Notebook.

!!! success "Lab Notebook — Step 4 (Cross-Paradigm `R6` Synthesis Table)"
    Fill in a comparison table across **1) Classical Nav2**, **2) CNN Behavior Cloning**, **3) PPO Reinforcement Learning (Sim)**, and **4) Cosmos 3 VLA (DriveDC)** comparing:
    - **SPA Slot / Span / Regime**
    - **Data / Map / Sim Requirements**
    - **Compute & Latency Footprint**
    - **Interpretability & Debugging Method**
    - **Failure Mode Observed on Your Team's Car/Track**
    - **When You Would Choose This Paradigm in a Real Research Project**

---

## Extra Credit EC3: Cosmos 3 VLA Research Challenge (`+2.0 pts`)

To earn **Extra Credit EC3 (`+2.0 pts`)** (due `Fri 3/26 @ 11:59 PM`), complete **one** of the following documented investigations in your Lab Notebook:

1. **Option A — Minimal-Pair Language Conditioning Test:** Hold the camera stationary (or feed identical recorded frames) while querying the server across minimal-pair tokens (`pass_left`, `pass_right`, `wait`, `loop_cw`, `loop_ccw`, plus 1 out-of-distribution `--caption` prompt via `car_deploy/roboracer_chunk_buffered_client.py --caption "..."`). Plot predicted curvature/velocity distributions across tokens and analyze whether the policy genuinely grounds language or collapses to visual priors.
2. **Option B — VLA DAgger Data Collection & Evaluation:** Record a corrective VLA rollout bag using `car_deploy/roboracer_chunk_buffered_client.py --server-ip <127.0.0.1-or-gpu-host-ip> --server-port 18766 --live --direction loop_ccw --record-bag roboracer_$(date +%Y%m%d_%H%M%S)_dagger`, copy it to TACC `$SCRATCH/roboracer_bags`, convert it into LeRobot v3, inspect `scan_roboracer_bag_quality.py`, and evaluate where the baseline VLA failed vs. your human correction.
3. **Option C — On-Device Jetson Orin Nano Quantization Benchmark:** Benchmark standalone on-device inference latency and memory (`jtop`) on the Orin Nano (verifying JetPack/CUDA compatibility per `ut-av/dcdrive` `docs/roboracer_int4_deployment.md` and `car_deploy/README.md`) and compare tethered TACC/workstation serving vs. onboard execution.
