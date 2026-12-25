# Tutorial 5: Imitation Learning Policy (Behavior Cloning & GPU Training)

- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 5`** tab.

Imitation learning is a type of machine learning where a model is trained to imitate the behavior of an expert. In this case, the expert is the driver of the car. The model is trained to imitate the behavior of the driver by learning from the dataset collected from manual driving.

This tutorial will guide you through the process of training an imitation learning policy using a dataset collected from manual driving. The main steps are:

1. Collect a dataset of expert driving demonstrations suitable for training a policy.
2. Process the data to create individual training examples.
3. Train a neural network to imitate the behavior of the expert.
4. Deploy the trained network on the autonomous vehicle and evaluate the policy's behavior.

## Prerequisites

- Completed [Navigation](navigation.md) with the workspace built on the car (`scripts/build`). Also build the packages added by this tutorial: `scripts/build av_recorder av_imitation`.
- Confirm the `av_imitation` image has CUDA PyTorch available (`airfield package cmd av_imitation -- python3 -c "import torch; print(torch.cuda.is_available())"` prints `True`).

## Learning Objectives

- Students can collect a dataset of expert driving demonstrations suitable for training a policy.
- Understand data processing to transform the recorded data into data suitable for training a policy.
- Gain hands-on experience with the neural network training process.
- Learn how to roll out the trained policy on the autonomous vehicle and evaluate the policy's behavior.

## Tutorial Steps

We will use behavior cloning to train an imitation learning policy.

In particular, we are going to train a neural network to approximate the behavior of the driver. The neural network will take as input a short sequence of camera images and output vehicle velocity and steering angle commands.

We will record data by having an expert demonstrator (you) drive the car around while recording images and joystick commands.

The process of behavior cloning will teach the neural network to imitate your commands given the images as input. For example, imagine as you drive the car around that all you can see is the image from the camera. How would you control the car? This is what we will be teaching the neural network.

This process requires several careful considerations. First, the car will only be able to approximate the behavior that _it has seen_. That is, if it sees a new image, unlike anything it's seen before, it won't know what to do and could output a command that seems random. This is the problem of "out of distribution" data. The new image is outside of the distribution of images that the policy has seen during the training process. Second, how well you control the car will determine how well the policy can drive. For example, if you are training a policy that is intended to drive straight down a sidewalk, but you weave back and forth across the edges of the sidewalk during your recording, the car will learn to weave back and forth across the edges of the sidewalk as well.

### 1. Data Collection

The quality and consistency of your demonstrations determine how well your policy drives. Read through the tutorial before recording.

Launch the `record_sensors` plan from the car's GUI or over SSH:

```bash
cd ~/roboracer_ws
airfield project up record_sensors
```

The GUI displays `REC` with a red square when the recorder is ready. Press the **red circle** button on the PlayStation controller to toggle recording on and off.

Drive the car smoothly around the track. `.db3` (SQLite3) rosbags are saved to `~/roboracer_ws/data/rosbags/` on the car. When finished, tear the session down cleanly with `airfield project down`.

!!! success "Lab Notebook: Data Collection Protocol"
    Document where and how you recorded your demonstrations (track geometry, lighting, total duration, number of bags), and explain what **causal observation–action separation** means when training from camera images (inputs are strictly past and current frames $I_{t-k}, \dots, I_t$, while targets are strictly future driver commands $a_{t+\Delta}, \dots, a_{t+H}$ — preventing the policy from peeking at current/future outcome frames) and why **bag-level splitting** prevents overlapping sliding windows from leaking between training and validation.

### 2. Data Processing

When we recorded our data, it was saved continuously, as it was published by the sensor nodes and received by the recorder. We now need to process this _continuous_ data and transform it into individual training examples that can be used during neural network training. We will also apply data cleaning during this step to remove any data that is not relevant or is incorrect.

There are many choices to be made when transforming the recorded data into training examples, including:

- The data sampling rate
- How data is combined
- What observations and actions are extracted for each training sample

Our data was recorded as rosbag files. We will use the AV Imitation Annotator to transform the rosbag files into individual training examples.

Copy your bags from the car onto your assigned **UTCS GPU lab machine** (the primary training host; avoid training large CNNs on the car's 8 GB Orin Nano). Store data in `/var/local/$USER/data/` so you do not exceed your UTCS `$HOME` disk quota. If `~/roboracer_ws/data` already exists as a normal directory, move it aside before creating the symlink (`ln -sfn` places a symlink *inside* an existing real directory instead of replacing it):

```bash
# Run on your assigned UTCS lab machine (NOT the car)
mkdir -p /var/local/$USER/data/rosbags /var/local/$USER/data/rosbags_processed /var/local/$USER/data/experiments
if [ -d ~/roboracer_ws/data ] && [ ! -L ~/roboracer_ws/data ]; then
    mv ~/roboracer_ws/data ~/roboracer_ws/data.bak
fi
ln -sfn /var/local/$USER/data ~/roboracer_ws/data
ls -la ~/roboracer_ws/data/rosbags
rsync -avP utavXX@utavXX:roboracer_ws/data/rosbags/ /var/local/$USER/data/rosbags/
```

Before starting the webapp on your UTCS lab machine:

1. Update Airfield and `roboracer_ws` (`cd ~/roboracer_ws && airfield run update -- --no-build`) so per-architecture `base_image` selection and `dependencies/x86_64/torch.yaml` are up to date.
2. Confirm `~/roboracer_ws/.air` mounts both `~/roboracer_ws/data` and `/var/local/$USER/data` (otherwise Apptainer cannot resolve the symlink and the Bags tab will be empty; see [The `.air` file](../tools/airfield.md#the-air-file)).
3. Configure Apptainer and GPU flags (`AIRFIELD_CONTAINER_ENGINE=apptainer`, `AIRFIELD_TORCH_INSTALL_TARGET=gpu`); see [UTCS Linux Lab Machines](../tools/airfield.md#utcs-linux-lab-machines-apptainer-podman). Airfield automatically uses `osrf/ros:jazzy-desktop` on `x86_64` with no changes to `av_imitation/airfield.yaml`.

Start the AV Imitation Annotator webapp:

```bash
cd ~/roboracer_ws
airfield package cmd av_imitation -- ros2 run av_imitation start_webapp
```

> Note: The webapp binds to port `5000` (`debug=False` by default). Forward it over SSH from your laptop rather than exposing it directly on public Wi-Fi:
>
> ```bash
> ssh -N -L 5000:localhost:5000 <csid>@<lab-machine>.cs.utexas.edu
> ```
>
> Then open [http://localhost:5000](http://localhost:5000) in your browser.

![av_imitation_tmuxinator.png](../img/av_imitation_tmuxinator.png)

The webapp has 5 tabs: **1. Bags**, **2. Dataset**, **3. Visualize**, **4. Analysis**, and **5. Inference**. Data processing uses Tabs 1–4; the Inference tab is covered in [step 5](#5-check-the-models-output-on-the-validation-set-and-convert-to-onnx).

1. **Bags tab:** You will see a list of rosbag files recorded on the car (`.db3` or `.mcap`).

    ![aia_bags.png](../img/aia_bags.png)

    Click a bag to preview the recorded frames and reconstructed steering/velocity telemetry. The sections of the timeline marked in red are times when the **`L1`** trigger was **not** held down, and are excluded from the processed frames and dataset. Adjust cuts if needed using the drag handles or **Mark Cut Start `[`** / **Mark Cut End `]`**, add a description or tags, and click **Save Metadata**. (Click **Reset** to restore the original `L1`-derived cuts.)

    In the **Process Bag** section, choose your image options (`RGB`, `Gray`, or `HSV`), optionally click **Preview** to verify the output on the current frame, and then click **Start Processing** (or **Process All** in the sidebar to batch-process every bag with the current options).

    > Note: `RGB`, `Gray`, and `HSV` channels are supported end-to-end by on-car `play.py` ONNX rollout; experimental `Canny` and `Depth` filters are disabled in the webapp because `play.py` does not replicate them during inference.

2. **Dataset tab:** Compile processed bags into a training dataset JSON. Choose the **History** and **Future** sampling rates and durations (e.g., `5 Hz`, `H = 2 s`, `F = 1 s`). Any window that overlaps a cut interval is automatically skipped. Click **Generate Dataset** to create the metadata file referencing the images and actions.

    ![aia_datasets.png](../img/aia_datasets.png)

3. **Visualize tab:** Select a dataset, pick a bag and sample, and step through frames to verify the green projected curvature spline matches the steering motion you expect.

    ![av_imitation_webui_3.png](../img/av_imitation_webui_3.png)

4. **Analysis tab:** Inspect the **Velocity** and **Curvature** histograms for your dataset before training. Straight-heavy driving produces a tall spike near curvature `0.0` (and near-constant speed if you drove at a single throttle). If turns are underrepresented or speed spikes dominate, consider collecting more varied turns or enabling `--augment`, `--weighted-loss`, or `--oversample` during training.

> Note: Step 2 in the screenshot above uses `--batch-size 32`, which needs more memory than the Jetson Orin Nano has. Run that command as shown only on the lab computer; on the car, use `--batch-size 4`.

### 3. Neural Network Training (Primary Workflow: Assigned UTCS GPU Lab Machine)

Run training on your assigned **UTCS GPU lab machine** (which has fast GPU memory and avoids straining the car's 8 GB Orin Nano). Verify CUDA is active inside the `av_imitation` container:

```bash
cd ~/roboracer_ws
airfield package cmd av_imitation -- python3 -c "import torch; print(torch.cuda.is_available())"
```

Run a quick 1-epoch smoke test with the `train` entrypoint:

```bash
airfield package cmd av_imitation -- ros2 run av_imitation train \
  --model cnn --dataset <dataset_name> --epochs 1 --batch-size 32 --augment
```

(`python3 av_imitation/src/main.py ...` inside `airfield package shell av_imitation` also works.)

**Key training flags:**

- `--model {cnn,mlp,transformer}` — architecture to train (`cnn` is the recommended default).
- `--split-strategy {bag,temporal,random,auto}` — defaults to `bag`, assigning entire driving sessions exclusively to train, val, or test so overlapping temporal windows cannot leak across splits. (For a single-bag dataset, it falls back automatically to a chronological `temporal` split with a guard gap.)
- `--augment` — applies physically valid horizontal mirroring (flipping image frames left-to-right **and** negating target curvature) plus mild brightness/contrast jitter on the training split.
- `--spatial-pool HxW` — preserves spatial layout in `cnn`/`transformer` (`2x4` default so the network retains left-vs-right lane position; pass `--legacy-gap` for `1x1` global average pooling).
- `--weighted-loss` / `--oversample` — emphasize turning frames when curvature is heavily concentrated near `0.0`.
- `--lr-scheduler {plateau,cosine,none}` — learning-rate schedule (default: `plateau`), paired with `AdamW` (`--weight-decay 1e-4`) and gradient clipping (`--grad-clip 1.0`).
- `--cache-images` / `--no-cache-images` — caches compressed JPEG bytes in RAM when within host memory budget (enabled by default for faster epochs).

Launch your full training run in a 2-pane `tmux` session on your lab machine:

- **Pane 1 (Training):**

    ```bash
    cd ~/roboracer_ws
    airfield package cmd av_imitation -- ros2 run av_imitation train \
      --model cnn --dataset <dataset_name> --epochs 100 --batch-size 32 \
      --early-stopping-epochs 10 --augment
    ```

- **Pane 2 (TensorBoard):**

    ```bash
    cd ~/roboracer_ws
    airfield package cmd av_imitation -- tensorboard \
      --logdir ~/roboracer_ws/data/experiments --port 6006 --bind_all
    ```

??? note "Fallback: training directly on the car (smaller batch size)"
    If you must train on the car's Jetson Orin Nano, plug the car into wall power, close unused processes (`jtop`), and reduce `--batch-size` to `4` (using `--batch-size 32` on the Orin will trigger CUDA OOM).

Monitor both the terminal output and TensorBoard. Each epoch logs normalized MSE losses **plus** unnormalized validation metrics (`Curv MAE`, turn-only curvature MAE for `|c| > 0.1`, Pearson correlation `r`, and `Vel MAE`):

```bash
Epoch [1/100] Train Loss: 0.8448 Val Loss: 5.1228 | Curv MAE: 0.0858 (turn: 0.1846, r=0.313) | Vel MAE: 0.0188 | LR: 3.00e-04 | 61.45s
Saved best model to /u/<csid>/roboracer_ws/data/experiments/<experiment_name>/models/best_model.pth
...
Early stopping triggered after 11 epochs.
Training finished.
```

> Tip: If your training bags are mostly constant speed (small `vel_std`), even a single brief slowdown or reverse in a held-out validation bag can inflate normalized `Val Loss` dramatically because squared z-scores grow as $1/\sigma_v^2$. Always inspect the unnormalized `Curv MAE`, `turn` MAE, `r`, and `Vel MAE` alongside `Val Loss`.

### 4. Check the Training Curves

With TensorBoard running (Step 3), forward port `6006` over SSH from your laptop:

```bash
ssh -N -L 6006:localhost:6006 <csid>@<lab-machine>.cs.utexas.edu
```

Then open [http://localhost:6006](http://localhost:6006) in your browser. (If you trained locally on the car or a workstation with a display, you can open `http://localhost:6006` directly.)

The following screenshot shows three different model architectures trained on the same dataset:

![imitation_tensorboard.png](../img/imitation_tensorboard.png)

Ideally, training loss decreases smoothly while validation loss plateaus (or `Val/curv_mae` decreases and `Val/curv_r` rises). Note that with **bag-level splitting** (`--split-strategy bag`), validation loss is honestly harder than a random per-sample split because no overlapping windows from the same driving session leak between train and val.

!!! success "Lab Notebook: Training, Early Stopping & Validation Inference"
    1. Record your training machine hostname, exact `train` command, dataset sample count, split strategy (`bag` vs `temporal`), and the **epoch** at which early stopping selected `best_model.pth`.
    2. Include a screenshot of your TensorBoard training/validation loss and `Val/curv_mae` curves and explain how early stopping prevents overfitting.
    3. Include a screenshot from the Inference tab showing offline validation metrics (`Curv MAE`, `Turn MAE`, `r`, `Vel MAE`), histograms, and confirm `"ONNX Available"`.

We use early stopping to prevent overfitting: even when `--epochs` is set high, training stops automatically after `--early-stopping-epochs` epochs without validation improvement and retains the checkpoint with the lowest validation loss.

### 5. Check the model's output on the validation set and convert to ONNX

In the webapp's **5. Inference** tab:

1. Select your experiment from the left sidebar and click **Convert to ONNX**. The export automatically selects ONNX opset `>= 14` for Transformers, checks the ONNX graph, verifies **PyTorch-vs-ONNX numerical parity** (`max_abs_diff < 1e-4`), benchmarks CPU latency, and flips the status immediately to **“ONNX Available”**.

    ![imitation_convert_to_onnx.png](../img/imitation_convert_to_onnx.png)
    ![av_imitation_omnx.png](../img/av_imitation_omnx.png)

2. Choose the same dataset you trained on and the **Validation** split, then click **Run Inference**. Inspect the **quantitative metrics card** (`Curvature MAE`, `Curvature RMSE`, `Turn MAE (|c|>0.1)`, `Curvature r`, `Velocity MAE`, `Velocity RMSE`, and backend/split), the **GT vs. Prediction histograms**, and the **trajectory overlay playback**.

Alternatively, export from the CLI through Airfield (replacing `<experiment_name>` with your experiment folder name):

```bash
cd ~/roboracer_ws
airfield package cmd av_imitation -- ros2 run av_imitation export_onnx --experiment-name <experiment_name>
```

> The ONNX export and the webapp's "Run Inference" tab use `onnxruntime`'s CPU execution provider on the car, because there is no GPU `onnxruntime` wheel for the Orin's JetPack yet. That is fine: the models are small and run well within the camera's frame rate. The comments in `roboracer_ws/dependencies/arm64/onnxruntime.yaml` explain why, and how to switch to a GPU build once one exists.

### 6. Rollout the policy on the car

> Note: If you trained the policy on a different machine, copy the experiment directory (containing `best_model.onnx` and `best_model_onnx_metadata.json`) to the car:
>
> ```bash
> ssh utavXX@utavXX mkdir -p roboracer_ws/data/experiments
> rsync -avz ~/roboracer_ws/data/experiments/<experiment_name>/ utavXX@utavXX:roboracer_ws/data/experiments/<experiment_name>/
> ```

The `imitation_inference` plan runs `ros2 run av_imitation play` (with built-in NaN checks and safety velocity/curvature clamping via `--max-velocity` / `--max-curvature`) alongside the recorder, camera, joystick, VESC driver, robot description, GUI, VNC desktop, and `rviz2`. Launch it from a plain SSH shell (not inside an existing tmux session, so `EXPERIMENT` reaches the panes):

```bash
cd ~/roboracer_ws
EXPERIMENT=20251215_033702_cnn_sidewalk_grey_25min_5hz_h-5s_f-2s airfield project up imitation_inference
```

Wait for the camera to load, connect the joystick, and check the model's outputs before driving: with `R1` released, point the car toward a turn vs. a straight hallway and watch `ut_automata gui` to confirm predicted steering curvature responds sensibly. Then hold `R1` to let the car drive autonomously.

When you are done, tear the session down cleanly with `airfield project down`.

!!! success "Lab Notebook: Live Rollout & Failure Diagnosis"
    1. Include a video of your Behavior Cloning ONNX rollout on the car.
    2. **Analytical Diagnosis:** Where did your BC policy drift or fail, and why do small per-step prediction errors compound under distribution shift ($O(\epsilon T^2)$)?

    **Researcher's Challenge (Optional):** Compare two models trained with different history lengths (`h-0s` single-frame vs. `h-1s` temporal window) or sampling rates (`5 Hz` vs. `15 Hz`) on the same track and report which generalized better.

### 7. Extra Credit EC1 (`+2.0 pts`): Closed-Loop Improvement with DAgger

DAgger (Dataset Aggregation; Ross, Gordon, and Bagnell 2011) collects corrective human demonstrations on the exact states visited by your learned policy. Launch `imitation_inference`, hold `R1` to let the policy drive, press the red circle on your joystick to record, and whenever the car begins drifting off-course, **release `R1` and hold `L1`** to steer it back cleanly onto the track before handing control back to `R1`.

> Note: Correct the car with `L1`, not by moving the sticks while holding `R1`. The annotator only keeps segments where `L1` was held.

Process the corrective bags, merge them into your dataset, retrain your policy on your lab machine, export the updated ONNX model, and roll out the DAgger-refined policy on the same track.

!!! success "Lab Notebook: Extra Credit EC1 (`+2.0 pts`)"
    To earn EC1 credit (due `Fri 3/26`), include:
    1. Video evidence of both the **baseline BC rollout** and the **DAgger-refined rollout** on the same track.
    2. A **quantitative comparison table** reporting before-vs-after human interventions per lap, distance traveled before intervention, and lap completion rate.

## Troubleshooting

### GPU Out of Memory

If you run into a GPU out of memory error (example error shown below), try reducing the batch size.

```bash
$ python3 av_imitation/src/main.py --model mlp --dataset outdoor_v1 --epochs 1000 --batch-size 8
Starting experiment: 20251124_235734_mlp_outdoor_v1
Using device: cuda
Loading dataset metadata...
...
Output Steps: 2
...
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
NvMapMemAllocInternalTagged: 1075072515 error 12
NvMapMemHandleAlloc: error 0
Traceback (most recent call last):
  File "/home/utavXX/workspace/src/av_imitation/av_imitation/src/main.py", line 147, in <module>
    train(args)
  File "/home/utavXX/workspace/src/av_imitation/av_imitation/src/main.py", line 88, in train
    optimizer.step()
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/optimizer.py", line 487, in wrapper
    out = func(*args, **kwargs)
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/optimizer.py", line 90, in _use_grad
    ret = func(self, *args, **kwargs)
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/adam.py", line 216, in step
    has_complex = self._init_group(
  File "/usr/local/lib/python3.12/dist-packages/torch/optim/adam.py", line 160, in _init_group
    state["exp_avg_sq"] = torch.zeros_like(
RuntimeError: NVML_SUCCESS == r INTERNAL ASSERT FAILED at "/opt/pytorch/pytorch/c10/cuda/CUDACachingAllocator.cpp":838, please report a bug to PyTorch.
```
