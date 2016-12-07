An implementation of the DQN agent as described in Mnih (2013) and Mnih (2015).
* http://arxiv.org/pdf/1312.5602.pdf
* http://arxiv.org/abs/1509.06461

### DQNAgent(\*args, \*\*kwargs)
* model - a Keras model
* nb_actions - the number of discrete actions defined in the model output
* memory - a buffer for storing action replays
* policy - the exploration/exploitation algorithm for selecting actions
* gamma - the discount used to compute the discounted return, i.e. `r_t + gamma * max_a' Q(x', a')`
* batch_size - the number of experiences sampled from the replay buffer when training for mini-batch gradient descent
* nb_steps_warmup - the number of steps to perform before training starts, ensures replay buffer is filled before samples are drawn
* train_interval - the number of steps between training steps
* memory_interval - the number of experiences that should be skipped in between observations