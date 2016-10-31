| Name        | Implementation           | Observation Space  | Action Space | Paper |
| ----------- |-------------| -----| ----| -----|
| DQN | `rl.agents.DQNAgent` | Discrete or Continuous | Discrete | [\[1\]](http://arxiv.org/abs/1312.5602), [\[2\]](http://home.uchicago.edu/~arij/journalclub/papers/2015_Mnih_et_al.pdf) |
| Double DQN | `rl.agents.DQNAgent` | Discrete or Continuous | Discrete | [\[3\]](http://arxiv.org/abs/1509.06461) |
| DDPG | `rl.agents.DDPGAgent` | Discrete or Continuous | Continuous | [\[4\]](http://arxiv.org/abs/1509.02971) |
| Continuous DQN (NAF) | `rl.agents.ContinuousDQNAgent` | Discrete or Continuous | Continuous | [\[5\]](http://arxiv.org/abs/1603.00748) |
| CEM | `rl.agents.CEMAgent` | Discrete or Continuous | Discrete | [\[6\]](http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.81.6579&rep=rep1&type=pdf) |


### Agent.fit(\*args, \*\*kwargs)
* env - OpenAI-Gym compat environment
* nb_steps - the number of steps to train for
* action_repition - aka. frame skipping, the number of times each selected action should be performed in the environment before a new action is selected