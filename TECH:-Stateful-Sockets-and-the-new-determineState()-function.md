## The State of Things
At time of writing, connections were established by the server loop and incoming messages are first passed to categorize() to determine which `task` function is called to parse them.

## Changes
In order to better facilitate character generation, and likely a few other commands, incoming messages are first parsed by a new function, determineState(). `determineState()` checks the `sessions` dictionary to determine state. In order to use this effectively, the structure of the dictionary has been changed.
```Python 3.6
sessions = { <some socket object> : {"state":"default", "substate":null} }
```
## Purpose of the State value
The purpose of the state value is to allow `determineState()` to do it's job. Therefore, there will be a fixed list of valid state values to be included here. Currently, the structure of the determineState() function only allows CORE access to states - work is ongoing to determine the best way to have modules also execute state calls.

## Purpose of the substate value
For some states it may be helpful to have some further information to be parsed by that state's handler. In particular this could be used to determine the position of the player in a multistep interactive process, such as character generation.