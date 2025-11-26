# Reinforcement Learning for Lane Following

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

1.  **Observation**: At time step $t$, the agent observes the current state of the environment, $s_t$.
2.  **Decision**: The agent's policy $\pi$ selects an action $a_t$ based on this observation. This can be deterministic or sampled from a distribution.
3.  **Action**: The agent executes action $a_t$ in the environment.
4.  **Transition**: The environment changes in response to the action, transitioning to a new state $s_{t+1}$.
5.  **Feedback**: The environment provides a reward signal $r_t$, indicating the immediate quality of the action.
6.  **Learning**: The agent uses the experience tuple $(s_t, a_t, r_t, s_{t+1})$ to update its policy, aiming to maximize future cumulative rewards.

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

1. **Handles continuous actions naturally**: Unlike value-based methods that require discretization, PPO directly outputs continuous action distributions.

2. **Stable learning**: The clipping mechanism prevents the policy from changing too drastically, which is crucial for continuous control where small changes can have large effects.

3. **Sample efficient (for on-policy)**: While not as efficient as off-policy methods, PPO is more sample efficient than simpler policy gradient methods like REINFORCE.

4. **Works with high-dimensional observations**: The actor-critic architecture with neural networks can process camera images, lidar, etc.

5. **Industry standard**: Widely used in practice (OpenAI, DeepMind, robotics companies) with proven results.

**Trade-offs compared to other RL methods:**
- vs **DQN**: PPO handles continuous actions, but DQN is off-policy (more sample efficient)
- vs **SAC**: SAC is off-policy (more sample efficient), but PPO is simpler and more stable
- vs **TRPO**: PPO is simpler (no second-order optimization), but slightly less stable theoretically

## Tutorial Steps

First, setup the [simulation](../tools/simulation.md) environment on your computer or a lab machine.

### 1. Training a PPO Policy

Once your simulation environment is ready, you can train a PPO policy to follow the lane with the command:

```bash
cd ~/simulator
uv run python src/algorithms/ppo_pufferlib.py  \
  --num-envs 1 \
  --total-timesteps 2000000 \
  --visualize \
  --env-name donkey-roboracingleague-track-v0
```

> Note: to train faster, you can use `--num-envs 4` to use 4 environments in parallel. There are many options you can use to modify the training behavior of the PPO policy in the `ppo_pufferlib.py` script. Inspect the `ppo_pufferlib.py` script or run the help command to see the available options: `uv run python src/algorithms/ppo_pufferlib.py --help`.

The environments you can try are:

- donkey-roboracingleague-track-v0
- donkey-avc-sparkfun-v0 
- donkey-warehouse-v0
- donkey-circuit-launch-track-v0

> Note: Only the roboracingleague and circuitlaunch environments have been tested.

You'll first see the simulator window open, then you'll see the visualization window open.

- The simulator window shows a 3rd person view of the car.
- The visualization window shows the car's camera view, the steering and throttle values, and the reward.

    <iframe width="560" height="315" src="https://www.youtube.com/embed/jQLP7CrZ0cs?si=9bqciYiguTA6sfEl" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>

As you train, the associated data will be saved in 3 folders within the `output` directory. Within each of the following folders, a new run folder is created corresponding to the time at which the run was started:

- `models`: Contains the latest checkpoint of the policy.
- `tensorboard`: Contains the training metrics.
- `videos`: Contains the videos of the car following the lane.

As the policy begins to train, launch tensorboard to view the training metrics:

> Note: uv commands should be run outside the container

```bash
cd ~/roboracer_ws/simulator
uv run tensorboard --logdir ./output/tensorboard/ --host 0.0.0.0
```

And open `http://localhost:6006` in your browser to view the training metrics.

![rl_tensorboard](../img/rl_tensorboard.png)

!!! success "Lab Notebook"
   - Explore the available evaluation metrics and losses in tensorboard and record your observations in your lab notebook.
   - Identify the most important losses and metrics, explain how they are related to the process of learning the policy.
   - Watch training for a while and write down your observations of the policy's behavior.

After a period of time, you should start to see the car follow the lane and make it further along the race track.

When training completes, you'll see something like the following in your terminal:

```bash
Update 487/488 | Step 997376 | SPS: 18
  PG Loss: -0.0928 | V Loss: 2601.1689
  Entropy: 0.0044 | KL: 4.8266
Update 488/488 | Step 999424 | SPS: 18
  PG Loss: -0.0772 | V Loss: 1803.9480
  Entropy: -0.0298 | KL: 1.8249

Saved final model to ./output/models/2025-11-07_16-39-57/ppo_donkey_final.pt

Training complete! Total time: 55028.61s
Average SPS: 18
```

!!! success "Lab Notebook"
   - Record the name of the machine you used and the command you ran to train the model.
   - When training completes, record the last few lines in the terminal into your lab notebook.

### 2. Testing the Policy

Once the policy is trained, you can test it by running the following command, replace `2025-11-21_14-10-20` with the name of your run folder:

```bash
cd ~/simulator
uv run python src/algorithms/ppo_pufferlib.py --playback --model-path ./output/models/2025-11-21_14-10-20/ppo_donkey_final.pt --visualize --env-name donkey-roboracingleague-track-v0
```

> Note: be sure to use the `--env-name donkey-roboracingleague-track-v0` flag, which matches the environment name you used in training to see how well your policy performs with the "in distribution" environment.

Once the 10 runs complete, you'll see something like the following in your terminal:

```bash
============================================================
PLAYBACK COMPLETE - AGGREGATE STATISTICS
============================================================
Total Episodes: 10
Total Steps: 2259
Total Time: 114.47s
Average SPS: 19
============================================================

Lap Performance:
  Total Laps Completed: 0
  Avg Laps per Episode: 0.00
  Episodes with Laps: 0/10

Driving Performance:
  Cross-Track Error: Mean=10.063, Std=0.047, Min=10.022, Max=10.165
  Speed: Mean=1.38, Std=0.03, Min=1.34, Max=1.41
  Forward Velocity: Mean=1.39, Std=0.03

Collision Statistics:
  Collision Rate: 0.0%
  Episodes with Collisions: 0/10
============================================================
```

!!! success "Lab Notebook"
   - Observe how well your policy performs with the "in distribution" environment.
   - Record the training command and the evaluation command in your lab notebook.
   - Following this, in a "results" section, record your subjective observations of the policy's performance.
   - Include a screenshot from the run

Now, test how well your policy performs in an environment that it was _not_ trained on, by running: 

```bash
cd ~/simulator
uv run python src/algorithms/ppo_pufferlib.py --playback --model-path ./output/models/2025-11-21_14-10-20/ppo_donkey_final.pt --visualize --env-name donkey-circuit-launch-track-v0
```

!!! success "Lab Notebook"
   - Observe how well your policy performs with the "out of distribution" environment.
   - Record the training command and the evaluation command in your lab notebook.
   - Following this, in a "results" section, record your subjective observations of the policy's performance.
   - Include a screenshot from the run

### 3. Improving the Policy

#### Curriculum Learning

Curriculum learning is a technique that gradually increases the difficulty of the task as the policy learns. We'll use this technique to gradually increase the speed of the car as the policy learns. 

```bash
uv run python src/algorithms/ppo_pufferlib.py \
  --curriculum-learning \
  --curriculum-initial-speed 0.25 \
  --curriculum-target-speed 2.5 \
  --num-envs 1 \
  --total-timesteps 2000000 \
  --visualize \
  --env-name donkey-roboracingleague-track-v0
```

#### Varying the starting position

```bash
uv run python src/algorithms/ppo_pufferlib.py \
  --random-spawn \
  --random-spawn-max-cte-offset 0.8 \
  --random-spawn-max-rotation-offset 10.0 \
  --num-envs 1 \
  --total-timesteps 2000000 \
  --visualize \
  --env-name donkey-roboracingleague-track-v0
```

#### Reward Shaping

There are two main components of the reward used for training the car:

1. The speed reward
2. The centering reward

You can adjust these rewards in two ways. First, you can apply a linear transformation to the reward. For example, to make the centering reward twice as important as the speed reward, you would set:

```bash
  --reward-speed-weight 1.0 \
  --reward-centering-weight 2.0 \
```

Secondly, you can adjust how the centering reward is calculated. Instead of just using the linear distance from the car's center to the centerline of the track, we can use a 5-point spline to define the reward. For example, if we set:

```bash
  --centering-setpoint-x 0.4 \
  --centering-setpoint-y 0.7 \
```

#### Putting it all together

```bash
uv run python src/algorithms/ppo_pufferlib.py \
  --curriculum-learning \
  --curriculum-initial-speed 0.25 \
  --curriculum-target-speed 2.5 \
  --random-spawn \
  --random-spawn-max-cte-offset 0.8 \
  --random-spawn-max-rotation-offset 10.0 \
  --reward-speed-weight 1.0 \
  --reward-centering-weight 2.0 \
  --centering-setpoint-x 0.3 \
  --centering-setpoint-y 0.8 \
  --num-envs 1 \
  --total-timesteps 2000000 \
  --visualize \
  --env-name donkey-roboracingleague-track-v0
```

!!! success "Lab Notebook"
   - Observe your new policy and record your subjective observations of the policy's performance.
   - Has it improved? If so, how?
   - Does it generalize to an out-of-distribution environment?
   - How could you improve it further?
