
### Summary
**Meta Learning Shared Hierarchies (MLSH)** is a reinforcement learning (RL) technique that takes a set of _primitives_ (i.e., a grouping of actions that can be adapted to many different tasks) and uses RL to determine which _policy_ (i.e., a grouping of primitives) should be selected to achiever a higher reward for the artificial intelligence (AI). The current policy is set by the _master policy_, which selects each policy to maximize the reward for the AI. The master policy sets the current policy at regular intervals of actions. This leads to higher efficiency in terms of how many iterations an AI must train, while also increasing the time spent training overall - as each policy must be trained and the master policy must also be trained. However, there is a significant gain if re-training an AI or altering its policy list, as only the new policies and the master policy need to be retrained instead of the entire algorithm.

---
**References**
[arXiv:1710.09767\[cs:LG\]](https://arxiv.org/abs/1710.09767)