# Tutorial 6: Reinforcement Learning for Lane Following (PPO)

- **Lab Notebook:** Document all deliverables in your **individual** Google Doc Lab Notebook under a dedicated **`Tutorial 6`** tab.

In this tutorial, you will learn how to use the Reinforcement Learning algorithm Proximal Policy Optimization (PPO) to train a lane following policy.

## Introduction: Why Reinforcement Learning?

Classical control methods rely on explicitly designed mathematical models and control theory principles. They are highly interpretable, stable, and computationally efficient, making them ideal for simple, well-understood systems. However, they require significant domain expertise to tune and often struggle with high-dimensional observations like camera images or complex, changing environments where the system dynamics are hard to model perfectly.

Behavior cloning, or imitation learning, bypasses the need for manual controller design by training a neural network to mimic expert demonstrations. This approach is sample-efficient and can handle complex inputs like visual data, leveraging standard supervised learning techniques. The downside is that the agent is limited by the quality of the expert data and cannot exceed the expert's performance. It also suffers from distribution shift, where small errors compound over time, leading the agent into states it has never seen and does not know how to recover from.

Reinforcement learning (RL) addresses these limitations by allowing an agent to learn through trial and error interactions with the environment, optimizing for long-term cumulative rewards. Unlike classical control, it can handle complex sensory inputs without explicit models, and unlike behavior cloning, it can discover novel strategies that exceed human performance. While RL is computationally expensive and can be unstable to train, it is powerful for solving complex tasks where expert data is unavailable or where the optimal strategy is unknown.

RL problems are typically formulated as **Markov Decision Processes (MDPs)**. A Markov Decision Process is a mathematical framework for modeling sequential decision-making problems. It consists of a set of states, a set of actions, a transition probability function, and a reward function. The agent's goal is to learn a policy that maximizes the expected cumulative reward.

**Components of an MDP:**

1. **State (s)**: Current observation of the environment
    - Example: Camera image showing the track ahead
    - Can be fully observable (you see everything) or partially observable (you only see recent history)

2. **Action (a)**: What the agent can do
    - Example: `[steering_angle, throttle]` for an autonomous vehicle
    - Can be discrete (left/right/straight) or continuous (real-valued steering angle)

3. **Reward (r)**: Feedback signal indicating how good the current state-action pair is
    - Example: $+1.0$ for staying on track, $-10.0$ for crashing, $+100.0$ for completing a lap
    - Critically, the reward function determines what the agent learns!

4. **Policy (π)**: The agent's strategy - a function mapping states to actions
    - Deterministic: $a = \pi(s)$ (always same action for same state)
    - Stochastic: $a \sim \pi(\cdot|s)$ (samples action from a probability distribution)

5. **Value Functions**: Estimate how good states or actions are
    - **V(s)**: Expected cumulative reward from state $s$ following policy $\pi$
    - **Q(s,a)**: Expected cumulative reward from taking action $a$ in state $s$, then following $\pi$

**The RL Loop:**

The interaction between the agent and the environment happens in a continuous cycle:

```mermaid
graph LR
    Agent[Agent] -- Action a_t --> Env[Environment]
    Env -- State s_{t+1} --> Agent
    Env -- Reward r_t --> Agent
    style Agent fill:#f9f,stroke:#333,stroke-width:2px
    style Env fill:#bbf,stroke:#333,stroke-width:2px
```

1. **Observation**: At time step $t$, the agent observes the current state of the environment, $s_t$.
2. **Decision**: The agent's policy $\pi$ selects an action $a_t$ based on this observation. This can be deterministic or sampled from a distribution.
3. **Action**: The agent executes action $a_t$ in the environment.
4. **Transition**: The environment changes in response to the action, transitioning to a new state $s_{t+1}$.
5. **Feedback**: The environment provides a reward signal $r_t$, indicating the immediate quality of the action.
6. **Learning**: The agent uses the experience tuple $(s_t, a_t, r_t, s_{t+1})$ to update its policy, aiming to maximize future cumulative rewards.

During training, the agent gathers many of these interaction tuples into trajectories. These trajectories are then processed by the algorithm to compute advantage estimates and perform policy updates. Repeating this loop over many episodes gradually improves the policy's performance.

### Types of RL Algorithms

1. **Value-based**: Learn $Q(s,a)$, then derive policy (e.g., Q-learning, DQN)
2. **Policy-based**: Directly learn $\pi(\cdot|s)$ (e.g., REINFORCE, PPO)
3. **Actor-Critic**: Combine both - learn both policy and value function (e.g., PPO, A3C)

**On-policy vs Off-policy:**

- **On-policy** (PPO): Learn from data collected by current policy. Must collect fresh data each update.
- **Off-policy** (DQN, SAC): Can learn from data collected by old policies. Can reuse past experience.

### Why PPO?

PPO is particularly well-suited for continuous control tasks (like autonomous racing) because:

1. **Handles continuous actions naturally**: Unlike value-based methods that require either discretization of actions or more expensive workarounds, PPO directly optimizes the actor.

2. **Stable learning**: The clipping mechanism prevents the policy from changing too drastically, which is crucial for continuous control where small changes can have large effects.

3. **Sample efficient (for on-policy)**: While not as efficient as off-policy methods, PPO is more sample efficient than simpler policy gradient methods like REINFORCE.

4. **Works with high-dimensional observations**: The actor-critic architecture with neural networks can process camera images, lidar, etc.

5. **Industry standard**: Widely used in practice (OpenAI, DeepMind, robotics companies) with proven results.

**Trade-offs compared to other RL methods:**

- vs **DQN**: PPO handles continuous actions, but DQN is off-policy (more sample efficient)
- vs **SAC**: SAC is off-policy (more sample efficient), but PPO is simpler and more stable
- vs **TRPO**: PPO is simpler (no second-order optimization), but slightly less stable theoretically

## Tutorial Steps

First, set up the [simulation](../tools/simulation.md) environment on a lab machine, or on your own computer if it runs x86_64 Linux with an NVIDIA GPU. The simulator doesn't run on the car.

> Note: to get the latest simulator code later, run `git -C ~/roboracer_ws/packages/simulator pull`. If its `airfield.yaml` changed, rebuild the image with `airfield package build simulator`.

### 1. Training a PPO Policy

Once your simulation environment is ready, start the `rl_ppo` plan:

```bash
cd ~/roboracer_ws
airfield project up rl_ppo
```

The plan starts the VNC server and, once its display is up, starts training with the default command shown below. The first launch downloads the simulator and installs the Python dependencies, which takes a few minutes.

Connect to your lab machine using the [TurboVNC viewer](../tools/vnc.md), at the machine's address followed by `:5909`, and you should see the simulator running.

When you are done, stop the plan with `airfield project down`.

#### Running your own training commands

Most of this tutorial runs `ppo_pufferlib.py` with different options. To run your own command, press `Ctrl-C` in the training pane to stop the default run, then open a shell in the simulator's container from that pane (or the empty one), and tell it to use the VNC display:

```bash
cd ~/roboracer_ws
airfield package shell simulator
cd ~/workspace/src/simulator
export DISPLAY=:9
```

> The VNC server keeps running in its own pane, so leave the plan up while you work. Each pane is a separate container, which is why the shell needs `DISPLAY=:9` set again.

Every command below is run from that shell. This is the default training command the plan runs:

```bash
cd ~/workspace/src/simulator
uv run python src/algorithms/ppo_pufferlib.py \
  --env-name donkey-roboracingleague-track-v0 \
  --img-w 160 \
  --img-h 120 \
  --num-envs 4 \
  --num-steps 512 \
  --update-epochs 4 \
  --total-timesteps 307200 \
  --learning-rate 3e-4 \
  --anneal-lr \
  --target-kl 0.03 \
  --max-speed 2.0 \
  --max-episode-steps 1500 \
  --random-spawn \
  --random-spawn-max-cte-offset 0.8 \
  --random-spawn-max-rotation-offset 10.0 \
  --reward-done-penalty -5.0 \
  --reward-steer-smooth-weight 0.05 \
  --visualize
```

> On a UTCS workstation with a Quadro P1000 GPU (`special-k`), this configuration runs at **~50–53 SPS average** (using **~2.1 / 4.0 GiB VRAM** via VirtualGL EGL), finishing all `307,200` timesteps (150 updates) in **~1h 37m** (`5754.17s`) — roughly **93× faster** than the previous software-rendered `llvmpipe` setup (`~0.57 SPS`). You can stop early once playback performance meets your target, or add `--record-videos --record-video-freq 15` to save periodic MP4 rollouts (`update_1.mp4` is always recorded).

> Note: `--num-envs 4` (with `--backend serial`) is now the default. There are many options to customize PPO training in `ppo_pufferlib.py` — inspect the script or run `uv run python src/algorithms/ppo_pufferlib.py --help` to see all available flags.

The environments you can try are:

- donkey-roboracingleague-track-v0
- donkey-avc-sparkfun-v0
- donkey-warehouse-v0
- donkey-circuit-launch-track-v0

> Note: Only the roboracingleague and circuitlaunch environments have been tested.

You'll first see the simulator window open, then you'll see the visualization window open.

- The simulator window shows a 3rd person view of the car.
- The visualization window shows the car's camera view, the steering and throttle values, and the reward.

    As the model trains, you should see the car stay on track longer and achieve higher rollout returns. For example, from reference run `2026-12-24_22-42-38` (`Entropy ≈ 2.83` throughout stochastic training), here is Update 120:

    ```
    Update 120/150 | Step 245760 | SPS: 53
      Mean Return: 70.67 ± 80.36 | Length: 88.5
      CTE: 0.538 | Speed: 1.04 | Distance: 6.5m | KL: 0.0472
    ```

    | Update | Timesteps | Mean Return ± Std | Length | CTE (m) | Speed (m/s) | Dist (m) | KL | Notes |
    | --- | --- | --- | --- | --- | --- | --- | --- | --- |
    | 1 | 2,048 | 5.58 ± 7.64 | 36.2 | 0.691 | 0.57 | 2.4 | 0.0002 | `off_track: 55` |
    | 15 | 30,720 | 16.05 ± 18.67 | 35.2 | 0.730 | 0.94 | 3.4 | 0.0417 | — |
    | 45 | 92,160 | 38.69 ± 28.60 | 52.8 | 0.643 | 1.14 | 5.4 | 0.1379 | — |
    | 90 | 184,320 | 36.98 ± 23.41 | 69.3 | 0.670 | 0.92 | 5.5 | 0.1488 | — |
    | 100 | 204,800 | 49.11 ± 34.93 | 80.0 | 0.677 | 1.02 | 6.7 | 0.0643 | — |
    | 120 | 245,760 | 70.67 ± 80.36 | 88.5 | 0.538 | 1.04 | 6.5 | 0.0472 | — |
    | 134 | 274,432 | 81.21 ± 63.69 | 107.5 | 0.558 | 0.96 | 7.5 | 0.0589 | Saved `ppo_donkey_best.pt` |
    | 150 | 307,200 | 71.56 ± 50.37 | 92.0 | 0.620 | 1.14 | 8.2 | 0.1017 | Saved `ppo_donkey_final.pt` |

    <!-- TODO(youtube): replace embed ID after uploading 03_late_training_update120.mp4 (or 02_mid_training_update45.mp4) -->
    <iframe width="560" height="315" src="https://www.youtube.com/embed/f5kQBD96aVg?si=_RiXFX5RnAk4ik_y" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

As you train, the associated data will be saved in 3 folders within the `output` directory: `~/workspace/src/simulator/output` in the container, which is `~/roboracer_ws/packages/simulator/output` on the lab machine, so it's kept after the container exits. Within each of the following folders, a new run folder is created corresponding to the time at which the run was started:

- `models`: Contains periodic (`ppo_donkey_update<N>.pt`, controlled by `--save-model-freq`, default every 10 updates), best rollout (`ppo_donkey_best.pt`, updated starting at update 5 by `total_laps * 1000.0 + mean_ret`), interrupt (`ppo_donkey_interrupt.pt` on `Ctrl-C`), and final (`ppo_donkey_final.pt`) policy checkpoints. With the default `compact` CNN (`160×120`), checkpoints are **`~6.8 MB`** (down from **`352 MB`** for the `legacy` `320×240` network) and store `arch`, `img_w`, `img_h`, `frame_stack`, and `max_speed` metadata so playback and resume auto-detect them.
- `tensorboard`: Contains step-averaged training metrics, including `termination/stuck`, `termination/time_limit`, and `steer_smooth_penalty_mean`.
- `videos`: Contains H.264 MP4 rollouts encoded via the bundled `imageio-ffmpeg` package (no system `ffmpeg` needed). When `--record-videos` is set, training saves `update_1.mp4` and then every `--record-video-freq` updates; playback saves up to `min(3, num_episodes)` episodes from environment 0.

As the policy begins to train, launch tensorboard to view the training metrics, from a second `airfield package shell simulator`:

```bash
cd ~/workspace/src/simulator
uv run tensorboard --logdir ./output/tensorboard/ --host 0.0.0.0
```

And open `http://<lab machine address>:6006` in your browser (`http://localhost:6006` if you're sitting at it) to view the training metrics.

![rl_tensorboard](../img/rl_tensorboard.png)

You'll also be able to view the videos of the car in tensorboard:

![rl_tensorboard_videos](../img/rl_tensorboard_videos.png)

After a period of time, you should start to see the car follow the lane and make it further along the race track.

> Note: **Stochastic training vs. deterministic playback.** Training rollouts sample noisy actions (`Entropy ≈ 2.83`), so episode return during training does not always rank checkpoints identically to deterministic `--playback`. In reference run `2026-12-24_22-42-38`, `ppo_donkey_best.pt` (Update 134) had the highest stochastic rollout return (`81.21` vs. `71.56`) yet stalled (`stuck: 10`, `0/10` laps) during deterministic playback, while `ppo_donkey_final.pt` (Update 150) completed **20/20 laps across 10/10 episodes**. Always evaluate both `ppo_donkey_final.pt` and `ppo_donkey_best.pt` (plus nearby periodic checkpoints) in playback mode.

!!! success "Lab Notebook: PPO Training & Diagnostics"
    1. Record your training machine hostname and exact training command.
    2. Identify the most important losses and metrics in TensorBoard (e.g., policy loss, value loss, entropy, KL divergence, CTE, speed) and explain how they reflect policy learning.
    3. Record your observations of how the car's driving behavior evolved during training. If performance increased and then degraded, explain why that can happen in PPO.

#### Resuming Training

If you are satisfied with the performance of the policy, press `Ctrl-C` to stop training cleanly. `ppo_pufferlib.py` saves `ppo_donkey_interrupt.pt` (along with the model weights, optimizer state, `update`, and `global_step`) before exiting. Periodic checkpoints are also saved automatically every `--save-model-freq` updates (default `10`; set `--save-model-freq 0` to disable). To resume training later, run the same command with `--model-path` pointing to any saved checkpoint, for example:

```bash
cd ~/workspace/src/simulator
uv run python src/algorithms/ppo_pufferlib.py \
  --env-name donkey-roboracingleague-track-v0 \
  --img-w 160 \
  --img-h 120 \
  --num-envs 4 \
  --num-steps 512 \
  --update-epochs 4 \
  --total-timesteps 307200 \
  --learning-rate 3e-4 \
  --anneal-lr \
  --target-kl 0.03 \
  --max-speed 2.0 \
  --max-episode-steps 1500 \
  --random-spawn \
  --random-spawn-max-cte-offset 0.8 \
  --random-spawn-max-rotation-offset 10.0 \
  --reward-done-penalty -5.0 \
  --reward-steer-smooth-weight 0.05 \
  --visualize \
  --model-path ./output/models/2026-12-24_22-42-38/ppo_donkey_update120.pt
```

When resuming, `ppo_pufferlib.py` restores the model weights, optimizer state, update counter, global step, and saved architecture metadata (`arch`, `img_w`, `img_h`, `frame_stack`, `max_speed`), and reports SPS relative to the resumed session while writing new logs and checkpoints into a fresh timestamped run folder. Be sure to write down both the old run name (`2026-12-24_22-42-38`) and the new run name along with the training commands so someone else can reproduce your results.

```bash
============================================================
Starting PPO training with PufferLib
============================================================
Total timesteps: 307200
Num environments: 4
Steps per rollout: 512
Batch size: 2048
Minibatch size: 64
Device: cuda
Tensorboard logs: ./output/tensorboard/2026-12-24_22-42-38
Model checkpoints: ./output/models/2026-12-24_22-42-38
============================================================
```

#### Replaying a Pretrained Policy

With the updated compact GPU PPO pipeline (`2026-12-24_22-42-38`), `ppo_donkey_final.pt` (Update 150, `307,200` timesteps, `6.8 MB`) completes **2 full laps on every single deterministic playback episode** (`10/10` episodes, `20/20` total laps, `0.0%` collisions and off-track events, evaluated in run `2026-12-25_00-21-23`):

<!-- TODO(youtube): replace embed ID after uploading 04_trained_2laps_playback_ep1.mp4 -->
<iframe width="560" height="315" src="https://www.youtube.com/embed/WLiWNv4UDfk?si=TKhrlkonwEgEoC5K" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

| Checkpoint | Arch / Res | Size | Episodes w/ Laps | Total Laps | Lap Time (s) | CTE (m) | Speed (m/s) | Termination |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `ppo_donkey_final.pt` (Update 150) | `compact` `160×120` | `6.8 MB` | **10/10** | **20/20** | **28.14 ± 0.06** (best `28.02`, worst `28.25`) | **0.409 ± 0.004** | **1.73 ± 0.00** | `time_limit: 10` |
| `ppo_donkey_best.pt` (Update 134) | `compact` `160×120` | `6.8 MB` | 0/10 | 0/20 | — | 0.353 ± 0.013 | 0.86 ± 0.08 | `stuck: 10` |
| Legacy `update_217.pt` | `legacy` `320×240` | `352 MB` | 1/10 | 2 | 28.71 ± 0.00 | 1.767 ± 0.774 | 1.67 ± 0.91 | — |

> `ppo_donkey_final.pt` (Update 150) achieves `Mean Return: 2254.28 ± 7.03` across 10 episodes (`Length: 1501.0`, `0.0%` collisions, `0.0%` off-track, proximity best lap ~`26.68s`).

<!-- TODO(release): add ppo_donkey_final_update150.pt release link -->
You can also replay the earlier legacy checkpoint ([update_217.pt](https://github.com/ut-av/simulator/releases/download/v1.0.0/update_217.pt)) by placing it in `~/roboracer_ws/packages/simulator/output/models/2025-12-03_15-56-49` and running the command below. Because `ppo_pufferlib.py` auto-infers `arch`, `img_w`, `img_h`, `frame_stack`, and `max_speed` from saved checkpoints (including older legacy files), no extra architecture flags are needed:

```bash
cd ~/workspace/src/simulator
uv run python src/algorithms/ppo_pufferlib.py \
  --playback \
  --visualize \
  --env-name donkey-roboracingleague-track-v0 \
  --model-path ./output/models/2025-12-03_15-56-49/update_217.pt
```

For reference, the legacy `update_217.pt` checkpoint produced the following 10-episode summary:

```bash
============================================================
PLAYBACK COMPLETE - AGGREGATE STATISTICS
============================================================
Total Episodes: 10
Total Steps: 3915
Total Time: 197.25s
Average SPS: 19
============================================================

Lap Performance:
  Total Laps Completed: 2
  Avg Laps per Episode: 0.20
  Episodes with Laps: 1/10
  Best Lap Time: 28.71s
  Mean Lap Time: 28.71s ± 0.00s
  Worst Lap Time: 28.71s

Driving Performance:
  Cross-Track Error: Mean=1.767, Std=0.774, Min=0.216, Max=2.266
  Speed: Mean=1.67, Std=0.91, Min=0.00, Max=2.65
  Forward Velocity: Mean=1.68, Std=0.92

Collision Statistics:
  Collision Rate: 0.0%
  Episodes with Collisions: 0/10
============================================================
```

### 2. Testing the Policy

Once the policy is trained, you can test it by running the following command — replace `2026-12-24_22-42-38` with your run folder and `ppo_donkey_final.pt` with the checkpoint you want to evaluate (add `--record-videos` to save up to 3 MP4 playback episodes):

```bash
cd ~/workspace/src/simulator
uv run python src/algorithms/ppo_pufferlib.py \
  --playback \
  --visualize \
  --max-speed 2.0 \
  --max-episode-steps 1500 \
  --env-name donkey-roboracingleague-track-v0 \
  --model-path ./output/models/2026-12-24_22-42-38/ppo_donkey_final.pt
```

> Note: Use `--env-name donkey-roboracingleague-track-v0` (matching training) to evaluate **in-distribution** performance. Playback also prints a `Termination Reasons` breakdown (`time_limit`, `stuck`, `off_track`, `car_fully_crossed`).

Next, test **out-of-distribution** generalization on an unseen track:

```bash
cd ~/workspace/src/simulator
uv run python src/algorithms/ppo_pufferlib.py \
  --playback \
  --visualize \
  --max-speed 2.0 \
  --max-episode-steps 1500 \
  --max-cte 5.0 \
  --env-name donkey-circuit-launch-track-v0 \
  --model-path ./output/models/2026-12-24_22-42-38/ppo_donkey_final.pt
```

> Note: On `donkey-circuit-launch-track-v0`, the car spawns ~`3.95 m` from the centerline — beyond the default `--max-cte 2.0` — so without `--max-cte 5.0` episodes terminate immediately after 2–3 steps (`car_fully_crossed`).

!!! success "Lab Notebook: Baseline In-Distribution vs. Out-of-Distribution Evaluation"
    Record both playback commands, include screenshots from each track, and summarize your subjective and quantitative observations comparing in-distribution (`donkey-roboracingleague-track-v0`) vs. out-of-distribution (`donkey-circuit-launch-track-v0`) performance.

### 3. Improving the Policy

Many different techniques can be used to improve the policy. Here are a few examples:

#### Curriculum Learning

Curriculum learning is a technique that gradually increases the difficulty of the task as the policy learns. We'll use this technique to gradually increase the speed of the car as the policy learns (note that `--max-speed` is ignored when `--curriculum-learning` is enabled).

```bash
uv run python src/algorithms/ppo_pufferlib.py \
  --curriculum-learning \
  --curriculum-initial-speed 0.25 \
  --curriculum-target-speed 2.5 \
  --img-w 160 \
  --img-h 120 \
  --num-envs 4 \
  --num-steps 512 \
  --update-epochs 4 \
  --total-timesteps 307200 \
  --anneal-lr \
  --target-kl 0.03 \
  --visualize \
  --env-name donkey-roboracingleague-track-v0
```

#### Camera Resolution, Rendering Quality & CNN Architecture

The updated defaults are tuned for fast iteration on 4 GiB lab GPUs without sacrificing lane visibility:

- `--img-w 160 --img-h 120`: Lower camera resolution cuts transfer, encoding, and CNN overhead (auto-inferred from checkpoints during playback/resume).
- `--img-quality 80 --super-sampling 1 --anti-aliasing 1`: Reduces simulator JPEG and MSAA overhead compared to the older `q=100, SS=4, AA=4` settings.
- `--cnn-arch compact` (default) vs. `legacy`: The `compact` encoder uses a 4-layer strided CNN with `AdaptiveAvgPool2d((3, 5))` feeding a `960`-dim spatial vector (`587,589` parameters at `--frame-stack 1`, `592,389` at `--frame-stack 3`, `~6.8 MB` checkpoints), compared to `30.75M` parameters (`352 MB`) for `legacy`. `legacy` remains available for backwards compatibility with older checkpoints.
- Rollout observations are buffered in CPU `uint8` memory (`RolloutBuffer.obs`) and streamed to the GPU per minibatch, keeping VRAM usage low (`~2.1 / 4.0 GiB` with 4 envs).

#### Batching, Learning-Rate Annealing & Stability

- `--num-envs 4 --num-steps 512 --update-epochs 4 --num-minibatches 32`: Collects `2,048` transitions per update (`64`-sample minibatches) with fewer epochs per rollout to limit policy drift.
- `--anneal-lr`: Linearly decays the learning rate from `--learning-rate` (`3e-4`) down to `5%` of its initial value across training.
- `--target-kl 0.03`: Stops remaining PPO update epochs early if approximate KL divergence exceeds the threshold.
- `--max-speed 2.0`: Caps fixed maximum vehicle speed in `m/s` (ignored when `--curriculum-learning` is enabled).
- `--max-episode-steps 1500`: Truncates episodes after `N` steps (`termination_reason="time_limit"`; `0` = unlimited during training, defaults to `1500` during playback).

#### Sim-to-Real Robustness

Several flags help narrow the sim-to-real gap and can be combined with the default command:

- `--reward-steer-smooth-weight 0.05`: Adds a quadratic penalty on step-to-step steering changes (enabled by default in `rl_ppo.yaml`; logged as `steer_smooth_penalty_mean`).
- `--domain-rand`: Enables pure-PyTorch GPU visual domain randomization (applied consistently before action sampling and buffer storage).
- `--frame-stack 3`: Stacks consecutive RGB frames along channels to give the policy temporal/velocity cues (default `1`).
- `--action-delay-steps 1`: Delays executed commands by `N` control steps to emulate camera-to-actuation pipeline latency (default `0`).

#### Varying the starting position

Randomizing initial lateral and heading offsets (`--random-spawn`, `--random-spawn-max-cte-offset 0.8`, `--random-spawn-max-rotation-offset 10.0`) is already enabled in the default training command because it is essential for learning recovery behavior. You can widen or narrow these bounds to study robustness.

#### Reward Shaping

> Note: The reward calculation is defined in `src/gym_donkeycar/envs/donkey_sim.py`. Feel free to use the flags here or directly modify the reward calculation in the source code.

The default reward calculation encourages the robot to move quickly and stay close to the centerline of the track, which we call Cross Track Error (CTE). The reward is calculated as the product of the speed reward and the CTE reward:

```python
reward = (1.0 - |CTE|/max_cte) * speed_reward
```

Alternatively, you can change the reward from the product of the speed reward and the CTE reward to a linear combination of the reward elements. This is done by setting the `--reward-lin-combination` flag and the weights of the reward elements. For example, to make the centering reward twice as important as the speed reward, you would set:

```bash
  --reward-lin-combination \
  --reward-speed-weight 1.0 \
  --reward-centering-weight 2.0 \
```

There are other elements of the reward you can change.

- **Cross Track Error (CTE)**

You can try to adjust how the CTE error is calculated. Instead of just using the linear distance from the car's center to the centerline of the track, we can use a 5-point spline to define the reward. For example, if we set:

```bash
  --centering-setpoint-x 0.4 \
  --centering-setpoint-y 0.7 \
```

This will keep the reward high close to the centerline of the track, but make it drop off more quickly as the car moves further away from the centerline.

- **Reward Distance**

`--reward-distance-weight` controls the weight of the distance reward. A higher weight will increase the reward when the car travels further down the track.

- **Done Penalty**

`--reward-done-penalty` controls the penalty when the car collides with the track or goes off the track. A higher penalty will make the car avoid collisions and going off the track.

#### Performing Smoother Actions

You can enable action smoothing to prevent the car from making jerky movements. This is useful for transferring the policy to the real world.

- `--action-smoothing`: Enable action smoothing (default: False).
- `--action-smoothing-sigma`: Controls the smoothness of the actions. A higher value will make the actions smoother. (default: 1.0)
- `--action-history-len`: The number of past actions to use for smoothing. (default: 120)
- `--min-throttle`: The minimum throttle value to apply. (default: 0.0)

!!! success "Lab Notebook: Baseline & OOD Quantitative Comparison"
    Create a structured comparison table in your `Tutorial 6` tab reporting **Baseline PPO vs. Improved PPO** across **In-Distribution (`donkey-roboracingleague-track-v0`)** and **Out-of-Distribution (`donkey-circuit-launch-track-v0`)** (10 playback episodes each):
    - Episodes with Laps / Total Laps Completed
    - Mean Lap Time (s)
    - Mean ± Std Cross-Track Error (`CTE`)
    - Mean Speed (`m/s`) and Collision Rate (`%`)
    - Short reflection: Explain what happened on the unseen track, why your reward, curriculum, or smoothing change helped or hurt, and how PPO compares to Classical Nav2 and Behavior Cloning.

    **Researcher's Challenge (Optional):** Test two distinct reward shaping weights (e.g., high speed weight vs. high centering weight) at identical training timesteps and analyze the speed-vs-safety Pareto tradeoff.

### 4. Extra Credit EC2 (`+2.0 pts`): Sim-to-Real RL Deployment on the Physical Car

Simulation policies must bridge visual appearance, camera geometry, and actuation latency (**the Sim-to-Real Gap**) to drive a real 1/10th-scale car. To earn **Extra Credit EC2 (`+2.0 pts`, due `Fri 3/26`)**:

1. Export your trained PyTorch PPO actor (`update_*.pt`) to ONNX (matching the image resize, crop, and RGB normalization expected by `ppo_pufferlib.py`).
2. Write or adapt a lightweight ROS 2 inference node inside your Airfield package that subscribes to `/camera_0/image_rect` (or `/camera_0/image_raw`) and publishes `amrl_msgs/msg/AckermannCurvatureDriveMsg` on `/ackermann_curvature_drive` (mapping policy steering/throttle outputs to physical `velocity` in `m/s` and `curvature` in `1/m`).
3. Run a dry-run check in `ut_automata gui` (with `R1` released) to confirm commanded velocity and curvature respond sensibly to track edges before driving live.
4. Roll out on the physical track with `R1` held and `L1`/release ready for safety.

!!! success "Lab Notebook: Extra Credit EC2 (`+2.0 pts`)"
    Document in your `Tutorial 6` tab:
    1. Your ONNX export & ROS 2 observation/action scaling mapping.
    2. Dry-run `ut_automata gui` verification output.
    3. A video of your live physical track rollout and a 1-paragraph root-cause analysis of **Sim-to-Real failure modes** (lighting, lens FOV, latency, steering dynamics).

## Troubleshooting

### Missing display (`No available video device`)

If the simulator fails to start, inspect the log path printed as `Logging simulator output to: ...` under `~/roboracer_ws/packages/simulator/logs/`:

```text
Error getting num native displays: Video subsystem has not been initialized
Desktop is 0 x 0 @ 0 Hz
error: XDG_RUNTIME_DIR not set in the environment.
Error creating MainPlayerWindow: No available video device
```

To fix `"No available video device"`, make sure the `rl_ppo` plan's VNC pane is running, and export `DISPLAY=:9` inside your `airfield package shell simulator` session before running `ppo_pufferlib.py`:

```bash
export DISPLAY=:9
```

If you are running locally on a machine with its own desktop instead of VNC, set `DISPLAY` to your desktop's display (for example `:1`).
