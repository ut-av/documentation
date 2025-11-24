# Implementing PPO from scratch

### 1. Understanding the PPO Objective

PPO uses a clipped surrogate objective to prevent large policy updates. The core idea is to limit how much the new policy can differ from the old policy.

**Theoretical Foundation:**

The standard policy gradient objective is:
```
L^PG(θ) = E_t [log π_θ(a_t|s_t) * Â_t]
```

where `Â_t` is the advantage estimate. However, this can lead to very large updates. PPO clips the probability ratio to keep updates bounded:

```
L^CLIP(θ) = E_t [min(
    r_t(θ) * Â_t,
    clip(r_t(θ), 1-ε, 1+ε) * Â_t
)]
```

where `r_t(θ) = π_θ(a_t|s_t) / π_θ_old(a_t|s_t)` is the probability ratio, and `ε` is the clipping parameter (typically 0.2).

**Why This Works:**

- When the advantage is positive (good action), we want to increase its probability, but we clip it to prevent over-optimization
- When the advantage is negative (bad action), we want to decrease its probability, but again we clip to prevent over-correction
- This creates a "trust region" where updates are conservative, leading to more stable learning

> **Exercise**: Think about what happens when `r_t(θ) = 1.5` and `ε = 0.2` for a positive advantage. How does clipping affect the gradient?

### 2. Setting Up the Project Structure

Before diving into implementation, let's understand the project structure:

```
src/algorithms/
├── ppo_pufferlib.py       # Main PPO implementation
├── rl_utils.py            # Shared utilities (CNN, logging, etc.)
└── pufferlib_wrapper.py   # Environment vectorization wrapper
```

The implementation follows CleanRL principles:
- **Single-file implementation**: All PPO logic in one file for clarity
- **Minimal dependencies**: Only essential libraries
- **Clear separation**: Configuration, network, buffer, and trainer classes

**Key Components:**

1. **PPOConfig**: Dataclass containing all hyperparameters
2. **CNNActorCritic**: Neural network with shared feature extractor
3. **RolloutBuffer**: Storage for collected trajectories
4. **PPOTrainer**: Main training loop orchestrating everything

### 3. Implementing the Actor-Critic Network

The actor-critic architecture uses a shared feature extractor with separate heads for the policy (actor) and value function (critic).

**Network Architecture:**

```python
class CNNActorCritic(nn.Module):
    def __init__(self, observation_space, action_space):
        # Shared CNN feature extractor
        self.feature_extractor = CNNFeatureExtractor(observation_space)
        
        # Actor head: outputs mean of action distribution
        self.actor_mean = nn.Sequential(
            layer_init(nn.Linear(feature_dim, 256)),
            nn.ReLU(),
            layer_init(nn.Linear(256, action_space.shape[0]), std=0.01)
        )
        
        # Learnable log standard deviation for continuous actions
        self.actor_logstd = nn.Parameter(torch.zeros(1, action_space.shape[0]))
        
        # Critic head: outputs value estimate
        self.critic = nn.Sequential(
            layer_init(nn.Linear(feature_dim, 256)),
            nn.ReLU(),
            layer_init(nn.Linear(256, 1), std=1.0)
        )
```

**Key Implementation Details:**

1. **Shared Feature Extractor**: Both actor and critic use the same CNN to extract features from images, reducing computation and allowing shared representations.

2. **Orthogonal Initialization**: The `layer_init` function uses orthogonal initialization with specific standard deviations:
   - Actor output: `std=0.01` (small initial actions)
   - Critic output: `std=1.0` (larger initial values)
   - Hidden layers: `std=√2` (default for ReLU networks)

3. **Continuous Actions**: For continuous control, we use a Gaussian policy:
   - Mean: output from `actor_mean` network
   - Std: `exp(actor_logstd)` (ensures positive standard deviation)
   - Sample actions from `Normal(mean, std)`

**Why Learnable Log Std?**

Using `log_std` instead of `std` ensures the standard deviation is always positive. We initialize it to zero, meaning `std = exp(0) = 1.0` initially.

> **Implementation Detail #1** (from ICLR blog): Orthogonal initialization with small output std for the actor prevents large initial actions that could destabilize training.

### 4. Building the Rollout Buffer

The rollout buffer stores trajectories collected from the environment. This is an on-policy algorithm, so we collect fresh data each update.

**Buffer Structure:**

```python
class RolloutBuffer:
    def __init__(self, num_steps, num_envs, obs_shape, action_shape, device):
        # Shape: (num_steps, num_envs, ...)
        self.obs = torch.zeros((num_steps, num_envs) + obs_shape)
        self.actions = torch.zeros((num_steps, num_envs) + action_shape)
        self.logprobs = torch.zeros((num_steps, num_envs))
        self.rewards = torch.zeros((num_steps, num_envs))
        self.dones = torch.zeros((num_steps, num_envs))
        self.values = torch.zeros((num_steps, num_envs))
```

**Why This Shape?**

- `(num_steps, num_envs, ...)`: We collect `num_steps` from each of `num_envs` parallel environments
- This allows efficient batching: `batch_size = num_steps * num_envs`
- Example: 2048 steps × 4 envs = 8192 samples per update

**Collecting Rollouts:**

During collection, we:
1. Reset environments and get initial observations
2. For each step:
   - Get action from current policy (with `torch.no_grad()` for efficiency)
   - Step all environments in parallel
   - Store: obs, action, logprob, reward, done, value
3. After collection, compute returns and advantages using GAE

> **Implementation Detail #2**: Using `torch.no_grad()` during rollout collection saves memory and computation since we don't need gradients for action sampling.

### 5. Generalized Advantage Estimation (GAE)

GAE reduces variance in advantage estimates by combining multiple n-step returns with an exponential weighting scheme.

**GAE Formula:**

```
δ_t = r_t + γ * V(s_{t+1}) - V(s_t)
Â_t = δ_t + (γλ) * δ_{t+1} + (γλ)² * δ_{t+2} + ...
```

where:
- `δ_t` is the TD error (temporal difference)
- `γ` is the discount factor (0.99)
- `λ` is the GAE parameter (0.95)

**Implementation:**

```python
def compute_returns_and_advantages(self, next_value, next_done, gamma, gae_lambda):
    advantages = torch.zeros_like(self.rewards)
    lastgaelam = 0
    
    # Compute backwards through time
    for t in reversed(range(self.num_steps)):
        if t == self.num_steps - 1:
            nextnonterminal = 1.0 - next_done
            nextvalues = next_value
        else:
            nextnonterminal = 1.0 - self.dones[t + 1]
            nextvalues = self.values[t + 1]
        
        # TD error
        delta = self.rewards[t] + gamma * nextvalues * nextnonterminal - self.values[t]
        
        # GAE: recursively compute advantage
        advantages[t] = lastgaelam = delta + gamma * gae_lambda * nextnonterminal * lastgaelam
    
    # Returns = advantages + values (monte carlo estimate)
    returns = advantages + self.values
    return returns, advantages
```

**Key Points:**

1. **Backward Pass**: We compute advantages backwards through time because each advantage depends on future advantages
2. **Terminal Handling**: `nextnonterminal` masks out values after episode termination
3. **Bootstrap**: We use the value function `V(s_{t+1})` to bootstrap, reducing variance compared to Monte Carlo returns

> **Implementation Detail #3**: Computing GAE in a single backward pass is more efficient than computing n-step returns separately. The recursive formulation reuses previous computations.

### 6. The PPO Update Step

The core of PPO is the clipped surrogate objective. Let's break down the update:

**Step 1: Compute Probability Ratio**

```python
# Get new policy probabilities
_, newlogprob, entropy, newvalue = self.agent.get_action_and_value(
    b_obs[mb_inds], b_actions[mb_inds]
)

# Ratio of new to old policy
logratio = newlogprob - b_logprobs[mb_inds]
ratio = logratio.exp()  # π_new / π_old
```

**Step 2: Normalize Advantages**

```python
if self.config.normalize_advantages:
    mb_advantages = (mb_advantages - mb_advantages.mean()) / (mb_advantages.std() + 1e-8)
```

> **Implementation Detail #4**: Advantage normalization is crucial for stability. It ensures advantages have zero mean and unit variance, preventing one large advantage from dominating the update.

**Step 3: Clipped Policy Loss**

```python
# Unclipped policy gradient
pg_loss1 = -mb_advantages * ratio

# Clipped policy gradient
pg_loss2 = -mb_advantages * torch.clamp(
    ratio, 
    1 - self.config.clip_coef, 
    1 + self.config.clip_coef
)

# Take minimum (pessimistic bound)
pg_loss = torch.max(pg_loss1, pg_loss2).mean()
```

**Why `torch.max`?** We take the maximum (least negative) because we're minimizing the negative advantage-weighted ratio. This implements the "pessimistic" clipping that prevents both increases and decreases from being too large.

**Step 4: Value Function Loss**

```python
if self.config.clip_vloss:
    v_loss_unclipped = (newvalue - b_returns[mb_inds]) ** 2
    v_clipped = b_values[mb_inds] + torch.clamp(
        newvalue - b_values[mb_inds],
        -self.config.clip_coef,
        self.config.clip_coef,
    )
    v_loss_clipped = (v_clipped - b_returns[mb_inds]) ** 2
    v_loss = 0.5 * torch.max(v_loss_unclipped, v_loss_clipped).mean()
else:
    v_loss = 0.5 * ((newvalue - b_returns[mb_inds]) ** 2).mean()
```

> **Implementation Detail #5**: Clipped value loss prevents the value function from updating too quickly, which can destabilize policy learning. This is especially important in the early stages of training.

**Step 5: Entropy Bonus**

```python
entropy_loss = entropy.mean()
```

Entropy encourages exploration by penalizing overly confident policies. Higher entropy = more exploration.

**Step 6: Total Loss and Optimization**

```python
loss = pg_loss - self.config.ent_coef * entropy_loss + v_loss * self.config.vf_coef

self.optimizer.zero_grad()
loss.backward()
nn.utils.clip_grad_norm_(self.agent.parameters(), self.config.max_grad_norm)
self.optimizer.step()
```

> **Implementation Detail #6**: Gradient clipping (`max_grad_norm=0.5`) prevents exploding gradients, which is especially important in RL where gradients can be noisy.

### 7. Multiple Epochs and Minibatches

PPO performs multiple optimization passes over the collected data:

```python
for epoch in range(self.config.update_epochs):  # Typically 10 epochs
    # Shuffle data
    b_inds = np.arange(self.batch_size)
    np.random.shuffle(b_inds)
    
    # Process in minibatches
    for start in range(0, self.batch_size, self.minibatch_size):
        mb_inds = b_inds[start:start + self.minibatch_size]
        # ... perform update on minibatch
```

**Why Multiple Epochs?**

- Reusing collected data improves sample efficiency
- Multiple passes allow the policy to learn more from each batch
- However, too many epochs can cause overfitting to the current batch

**Why Minibatches?**

- Smaller batches fit in GPU memory
- Stochastic gradients reduce overfitting
- Shuffling ensures diverse minibatches each epoch

> **Implementation Detail #7**: Shuffling indices each epoch ensures the model sees different combinations of data, improving generalization.

### 8. Key Hyperparameters and Their Effects

Understanding hyperparameters is crucial for successful training:

**Core PPO Parameters:**

- **`clip_coef` (0.2)**: Clipping range. Smaller = more conservative updates, larger = more aggressive. Too small slows learning; too large can destabilize.

- **`update_epochs` (10)**: Number of optimization passes. More epochs = better data efficiency but risk of overfitting. Typical range: 3-10.

- **`num_minibatches` (32)**: Number of minibatches per epoch. Larger = smaller minibatches. Balance memory usage vs. gradient variance.

- **`gamma` (0.99)**: Discount factor. How much we value future rewards. Higher = more long-term planning. For racing: 0.99-0.999.

- **`gae_lambda` (0.95)**: GAE parameter. Higher = more bias (towards value function), lower = more variance (towards Monte Carlo). 0.95 is a good default.

**Loss Coefficients:**

- **`vf_coef` (0.5)**: Value function loss weight. Balance between policy and value learning. Too high = value function dominates; too low = poor value estimates.

- **`ent_coef` (0.01)**: Entropy bonus weight. Encourages exploration. Higher = more exploration, lower = more exploitation. Adjust based on task: sparse rewards need more exploration.

**Optimization:**

- **`learning_rate` (3e-4)**: Adam learning rate. Standard for RL. Can use learning rate scheduling for long training.

- **`max_grad_norm` (0.5)**: Gradient clipping threshold. Prevents exploding gradients. Essential for stability.

> **Implementation Detail #8**: The Adam optimizer uses `eps=1e-5` for numerical stability. This is important when advantages are normalized to have small values.

### 9. Monitoring and Debugging Training

**Key Metrics to Watch:**

1. **Policy Loss (`pg_loss`)**: Should decrease over time. Sudden spikes indicate instability.

2. **Value Loss (`v_loss`)**: Should decrease as value function improves. If it increases, value function may be overfitting.

3. **Entropy**: Should decrease as policy becomes more confident. If it drops too fast, exploration may be insufficient.

4. **KL Divergence (`approx_kl`)**: Measures how much policy changed. Should be small (< 0.1 typically). Large KL = policy updated too much.

5. **Clip Fraction (`clipfrac`)**: Percentage of updates that were clipped. 0-30% is normal. >50% suggests clipping is too aggressive or learning rate too high.

6. **Explained Variance**: How well value function predicts returns. Should increase towards 1.0. Negative = value function is worse than just predicting mean.

**Common Issues and Solutions:**

**Issue: Policy loss increases, returns decrease**
- **Cause**: Learning rate too high or clipping too aggressive
- **Solution**: Reduce learning rate or increase `clip_coef`

**Issue: Value loss very high, explained variance negative**
- **Cause**: Value function learning too fast or returns have high variance
- **Solution**: Reduce `vf_coef` or increase `update_epochs` for value function

**Issue: Entropy drops to zero quickly**
- **Cause**: Too much exploitation, insufficient exploration
- **Solution**: Increase `ent_coef` or add exploration bonus

**Issue: Training is slow**
- **Cause**: Too few parallel environments or small batch size
- **Solution**: Increase `num_envs` (if resources allow) or reduce `num_steps`

> **Implementation Detail #9**: Tracking KL divergence helps detect when the policy is updating too aggressively. Early stopping based on KL can prevent performance collapse.

### 10. Running Your First Training Session

Now let's put it all together and train an agent:

**Basic Training:**

```bash
cd /home/ntsoi/src/sim/roboracer_sim
python src/algorithms/ppo_pufferlib.py \
    --env-name donkey-circuit-launch-track-v0 \
    --num-envs 4 \
    --total-timesteps 1000000 \
    --learning-rate 3e-4 \
    --num-steps 2048
```

**What Happens:**

1. **Initialization**: Creates 4 parallel environments, initializes network, sets up logging
2. **Rollout Collection**: Collects 2048 steps from each environment (8192 total samples)
3. **Policy Update**: Performs 10 epochs of optimization with 32 minibatches
4. **Logging**: Writes metrics to TensorBoard, saves model checkpoints
5. **Repeat**: Continues until `total_timesteps` reached

**Monitoring Training:**

```bash
# In another terminal, launch TensorBoard
tensorboard --logdir ./output/tensorboard

# Open browser to http://localhost:6006
```

**What to Look For:**

- **`charts/episodic_return`**: Should increase over time (main success metric)
- **`losses/policy_loss`**: Should decrease and stabilize
- **`losses/value_loss`**: Should decrease
- **`losses/approx_kl`**: Should stay small (< 0.1)
- **`losses/clipfrac`**: Should be 0-30%

### 11. Advanced Topics and Extensions

**Learning Rate Scheduling:**

For long training runs, you can anneal the learning rate:

```python
# In PPOTrainer.__init__
self.lr_scheduler = optim.lr_scheduler.LinearLR(
    self.optimizer, 
    start_factor=1.0, 
    end_factor=0.1,
    total_iters=num_updates
)

# In train loop
self.lr_scheduler.step()
```

**Reward Shaping:**

For sparse reward environments, consider reward shaping:

```python
# In collect_rollouts, after getting reward
if reward > 0:
    reward = reward * reward_scale  # Amplify positive rewards
```

**Action Clipping:**

Always clip actions to the environment's action space:

```python
action_np = clip_action_to_space(action, self.envs.single_action_space)
```

This prevents invalid actions that could crash the environment.

**Early Stopping:**

Stop training if KL divergence gets too large:

```python
if train_stats["approx_kl"] > 0.1:
    print("Warning: KL divergence too large, consider reducing learning rate")
```

### 12. Implementation Checklist

Based on the [ICLR 2022 PPO implementation details](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/), here's a checklist of critical implementation details:

**Core Implementation Details:**
- [x] Orthogonal initialization with appropriate std
- [x] Adam optimizer with `eps=1e-5`
- [x] Advantage normalization (zero mean, unit variance)
- [x] Clipped surrogate objective
- [x] Clipped value loss
- [x] Gradient clipping (`max_grad_norm=0.5`)
- [x] Multiple epochs with shuffled minibatches
- [x] GAE with proper terminal handling
- [x] Learnable log std for continuous actions
- [x] Shared feature extractor for actor-critic
- [x] Proper handling of `done` flags in advantage computation
- [x] Action clipping to environment bounds
- [x] KL divergence tracking for monitoring

**Continuous Control Specific:**
- [x] Gaussian policy with learnable std
- [x] Sum log probabilities across action dimensions
- [x] Proper entropy computation for multivariate Gaussian

**Training Stability:**
- [x] Random seed setting for reproducibility
- [x] Deterministic operations where possible
- [x] Proper device handling (CPU/GPU)
- [x] Efficient data collection with `torch.no_grad()`

### 13. Understanding the Code Flow

Let's trace through a complete training iteration:

```
1. PPOTrainer.train() called
2. collect_rollouts()
   - Reset environments
   - For each step (0 to num_steps-1):
     * Get action from policy (no_grad)
     * Step environments in parallel
     * Store: obs, action, logprob, reward, done, value
   - Compute returns and advantages using GAE
3. update_policy(returns, advantages)
   - Flatten batch: (num_steps, num_envs) → (batch_size,)
   - For each epoch (0 to update_epochs-1):
     * Shuffle indices
     * For each minibatch:
       - Get new logprobs and values
       - Compute clipped policy loss
       - Compute clipped value loss
       - Compute entropy
       - Total loss = pg_loss - ent_coef*entropy + vf_coef*v_loss
       - Backward and step optimizer
   - Return training statistics
   ↓
4. Log metrics to TensorBoard
5. Save model checkpoint (if needed)
6. Repeat from step 2
```

### 14. Practical Exercises

**Exercise 1: Modify the Clipping Range**

Try training with different `clip_coef` values:
- `0.1` (more conservative)
- `0.2` (default)
- `0.3` (more aggressive)

Observe how this affects:
- Training stability (watch KL divergence)
- Sample efficiency (episodes to convergence)
- Final performance

**Exercise 2: Adjust Exploration**

Modify `ent_coef` to see its effect:
- `0.001` (less exploration)
- `0.01` (default)
- `0.1` (more exploration)

Monitor entropy over time. Does the agent explore enough?

**Exercise 3: Value Function Analysis**

Plot value function estimates vs. actual returns:
- Are values well-calibrated?
- Does value loss correlate with policy performance?
- Try different `vf_coef` values

**Exercise 4: Batch Size Effects**

Experiment with different batch configurations:
- `num_steps=1024, num_envs=8` (same batch size, different structure)
- `num_steps=4096, num_envs=2` (longer rollouts, fewer envs)

How does this affect:
- Training speed (samples per second)
- Sample efficiency
- Memory usage

### 15. Common Pitfalls and How to Avoid Them

**Pitfall 1: Forgetting to Normalize Advantages**

Without normalization, a single large advantage can dominate the update, causing instability.

**Fix:** Always normalize advantages per minibatch:
```python
mb_advantages = (mb_advantages - mb_advantages.mean()) / (mb_advantages.std() + 1e-8)
```

**Pitfall 2: Using Old Policy Values in GAE**

If you recompute values during the update, make sure to use the old values for GAE computation.

**Fix:** Store values during rollout collection, use those for GAE.

**Pitfall 3: Not Handling Episode Termination**

If you don't properly mask terminal states, the value function will bootstrap from invalid next states.

**Fix:** Use `nextnonterminal` mask in GAE computation.

**Pitfall 4: Too Many Update Epochs**

If you do too many epochs on the same data, the policy can overfit and performance can collapse.

**Fix:** Monitor KL divergence. If it gets too large (> 0.1), reduce `update_epochs` or learning rate.

**Pitfall 5: Incorrect Action Clipping**

For continuous actions, always clip to the environment's action space bounds.

**Fix:** Use `clip_action_to_space` utility function.

### 16. Next Steps and Further Reading

**Extending the Implementation:**

1. **Discrete Actions**: Modify the actor to output logits and use Categorical distribution
2. **LSTM Support**: Add recurrent layers for partial observability
3. **Multi-Discrete Actions**: Handle action spaces with multiple discrete components
4. **Distributed Training**: Use Ray or similar for multi-GPU training

**Recommended Reading:**

- [PPO Paper](https://arxiv.org/abs/1707.06347): Original PPO paper by Schulman et al.
- [ICLR 2022 PPO Implementation Details](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/): Comprehensive guide to implementation details
- [CleanRL PPO Documentation](https://docs.cleanrl.dev/rl-algorithms/ppo/): Clean implementation reference
- [Spinning Up PPO](https://spinningup.openai.com/en/latest/algorithms/ppo.html): Educational resource with theory
- [What Matters in On-Policy RL](https://arxiv.org/abs/2009.10897): Large-scale study of implementation details

**Key Takeaways:**

1. PPO's strength comes from its simplicity and stability, not from complex tricks
2. Implementation details matter enormously - small changes can have large effects
3. Monitoring is crucial - use TensorBoard to track all metrics
4. Hyperparameter tuning is environment-specific - start with defaults, then adjust
5. Understanding the theory helps debug issues and make informed modifications

!!! success "Lab Notebook"
    Document your training experiments in your lab notebook:
    - Hyperparameters used for each run
    - Training curves (screenshots from TensorBoard)
    - Observations about what worked and what didn't
    - Any modifications you made to the base implementation
    - Final performance metrics and model checkpoints

## Conclusion

You now have a complete understanding of PPO implementation from theory to practice. The implementation in `ppo_pufferlib.py` follows best practices from the research community while remaining clear and modifiable. Use this as a foundation for your own RL experiments, and don't hesitate to experiment with modifications to see how they affect performance.

Remember: RL is an empirical science. Theory guides us, but experimentation and careful monitoring are essential for success. Happy training!
