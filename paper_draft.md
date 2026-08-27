# Comparative Study of Q-Learning, SARSA, and Expected SARSA on Cliff Walking

## Abstract

Reinforcement learning (RL) studies how agents learn to make decisions through interaction with an environment. The attached survey paper gives a concise overview of RL fundamentals and highlights standard methods such as Q-learning, SARSA, Expected SARSA, policy gradients, and actor-critic methods. This paper presents a reproducible tabular RL study built from that survey. We implement Q-learning as the primary reproduced method and extend it with SARSA and Expected SARSA on the Cliff Walking benchmark. Experiments are run in a self-contained environment under deterministic and stochastic transition settings. In the deterministic case, Q-learning obtains the best evaluation reward, Expected SARSA is close behind, and SARSA is more conservative. Under stochastic slip noise, performance decreases for all methods, but Q-learning still achieves the strongest mean return in the saved run. The codebase, notebook outputs, and presentation are aligned so the study can be replicated and extended easily.

## Index Terms

Reinforcement learning, Q-learning, SARSA, Expected SARSA, Cliff Walking, tabular control, reproducibility

## I. Introduction

Reinforcement learning focuses on training an agent to choose actions by interacting with an environment and maximizing cumulative reward. The survey paper attached to this assignment introduces the key building blocks of RL, including states, actions, policies, rewards, and Markov decision processes, and it also summarizes major RL families such as value-based, policy-based, and hybrid methods.

Because the source paper is a survey rather than an experimental paper, there is no single benchmark table to reproduce directly. To satisfy the assignment goals, we reproduce one core algorithm discussed in the paper, tabular Q-learning, and extend it with two closely related algorithms: SARSA and Expected SARSA. We evaluate all three on Cliff Walking, a standard benchmark that clearly exposes the difference between aggressive and conservative control.

The main contributions of this work are:

1. A clean tabular implementation of Q-learning, SARSA, and Expected SARSA.
2. A reproducible experiment pipeline using multiple random seeds.
3. A baseline-versus-extension comparison on Cliff Walking.
4. A notebook-first codebase, presentation deck, and paper draft that all use the same results.

## II. Related Work

The survey paper emphasizes that Q-learning is an off-policy temporal-difference control method, while SARSA is an on-policy alternative. Expected SARSA is a related on-policy method that replaces a single sampled next action with the expected value under the current policy.

These methods are a natural fit for comparison because they differ in how they bootstrap the next-state target:

- Q-learning uses the maximum next-state action value.
- SARSA uses the value of the next action selected by the behavior policy.
- Expected SARSA uses the expectation over the policy's next-action distribution.

The paper also discusses policy gradients, actor-critic methods, and deep RL methods such as DQN. Those methods are useful context, but this study intentionally stays in the tabular setting so the reproduction remains simple and transparent.

## III. Methodology

### A. Environment

We use a custom Cliff Walking environment on a 4 x 12 grid. The agent starts in the lower-left corner and must reach the lower-right goal cell. The cells between the start and goal along the bottom row form the cliff. Entering the cliff terminates the episode with a large negative reward and returns the agent to the start position. Each normal step receives a reward of -1, the cliff reward is -100, and reaching the goal yields 0.

To extend the baseline experiment, we also evaluate a stochastic version of the environment by introducing action slip with probability 0.15. This makes the transition dynamics noisy and provides a simple robustness test.

### B. Algorithms

All methods are implemented in tabular form with epsilon-greedy exploration.

The Q-learning update is:

`Q(s, a) <- Q(s, a) + alpha * [r + gamma * max_a' Q(s', a') - Q(s, a)]`

The SARSA update is:

`Q(s, a) <- Q(s, a) + alpha * [r + gamma * Q(s', a') - Q(s, a)]`

The Expected SARSA update is:

`Q(s, a) <- Q(s, a) + alpha * [r + gamma * E_pi[Q(s', a')] - Q(s, a)]`

The shared hyperparameters in the saved run are:

- learning rate `alpha = 0.5`
- discount factor `gamma = 1.0`
- initial epsilon `0.2`
- epsilon decay `0.995` for the deterministic condition
- epsilon decay `0.990` for the stochastic slip condition

### C. Experimental Setup

We train each method for 500 episodes and repeat the experiment across 5 random seeds. After training, we evaluate each learned policy for 100 greedy episodes. The evaluation metrics are:

- mean return
- standard deviation of return
- mean episode length
- success rate

This setup matches the behavior shown in the notebook and the presentation deck.

## IV. Results

### A. Deterministic Cliff Walking

The saved run produced the following deterministic evaluation summary:

- Q-learning: mean reward `-12.0`, success rate `1.0`, mean steps `13.0`
- Expected SARSA: mean reward `-14.0`, success rate `1.0`, mean steps `15.0`
- SARSA: mean reward `-52.8`, success rate `0.8`, mean steps `53.6`

Q-learning learned the most efficient policy in the deterministic setting. Expected SARSA was close behind and remained stable, while SARSA was more conservative and less consistent.

### B. Stochastic Cliff Walking

With slip probability 0.15, the saved run produced:

- Q-learning: mean reward `-26.65`, success rate `0.93`, mean steps `20.65`
- SARSA: mean reward `-38.422`, success rate `0.878`, mean steps `27.42`

The stochastic setting is harder for both methods. Q-learning still achieved the stronger mean return, but both methods degraded relative to the deterministic setting. This confirms that policy quality is sensitive to transition noise.

### C. Learning Behavior

The learning curves in the notebook and presentation show that Q-learning converges faster in the deterministic setting. The episode length also decreases as training progresses, which indicates that the agent learns shorter paths to the goal. Under slip noise, the learning curves remain stable but more variable.

## V. Discussion

The results support the standard RL intuition highlighted in the survey paper. Q-learning tends to learn a more aggressive shortest-path policy because it bootstraps from the greedy next-state action. SARSA, being on-policy, is typically more cautious because it learns from the behavior policy that includes exploration. Expected SARSA sits between these two behaviors.

The extension experiment with slip noise is useful because it shows how the methods behave when the environment is not perfectly deterministic. In this setting, the conservative policy of SARSA does not fully compensate for transition uncertainty, and Q-learning still gives the best mean return in the saved run.

This study is intentionally limited to a simple tabular benchmark. That makes the reproduction easy to understand and verify, but it also means the results should be treated as a foundational comparison rather than a comprehensive RL evaluation.

## VI. Conclusion

This paper reproduced a core tabular RL method discussed in the survey paper and extended it with two closely related baselines. On Cliff Walking, Q-learning achieved the best performance in both the deterministic and stochastic settings used in the saved run. Expected SARSA remained close in the deterministic case, while SARSA was more conservative and less stable. The notebook-first codebase, presentation, and paper draft are aligned to provide a reproducible assignment submission.

## References

[1] M. Ghasemi and D. Ebrahimi, "Introduction to Reinforcement Learning," arXiv:2408.07712v3, 2024.

[2] R. S. Sutton and A. G. Barto, *Reinforcement Learning: An Introduction*, 2nd ed. MIT Press, 2018.

[3] C. J. C. H. Watkins, "Learning from Delayed Rewards," Ph.D. dissertation, King's College, Cambridge, 1989.

[4] G. A. Rummery and M. Niranjan, *On-line Q-learning Using Connectionist Systems*, Cambridge University Engineering Department, 1994.

[5] H. Van Seijen et al., "A Theoretical and Empirical Analysis of Expected SARSA," in *Proc. IEEE Symposium on Adaptive Dynamic Programming and Reinforcement Learning*, 2009.

## Appendix. Reproducibility

The notebook-first codebase is stored in `RL_Codebase.ipynb`, and the presentation deck is in `RL_Presentation.pptx`. Together they document the same experiment setup and the same saved results.
