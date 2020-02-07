**environment** - the game/problem we are trying to solve

**episode** - one game between the agent and the environment (from `env.reset()` to `done` flag)

**agent** - an algorithm trying to solve the environment

**action** - next move proposed by the agent and executed by the environment

**step** - change of the state of the environment after executing an action

**reward** - reward returned from environment after the action from the agent was executed

**return** - sum of the rewards from the actual step to the end of the episode

**observation** - raw data returned from the environment after env.step(). Called state in the code for convinience.

**state** - a representation of a state of environment build by the agent based on the episode history (list of past observations, actions and rewards) 

**total reward** - sum of the rewards from the episode (without discount factor) for the monitoring of the training process