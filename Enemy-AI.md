Once you start writing State Machine Behaviours, the Unity animator becomes quite powerful since it just turns into a state machine with a GUI.

I use this by combining enemy AI with their animation graph, with the help of various attached sensors to set animation parameters. For example, the `PlayerSensor` class sets two floats, `PlayerXDist` and `PlayerYDist` that you can refer to when setting animation transitions.

In a lot of enemy AI state machines, I move them from the Idle state to the Attack state when the player is within a certain X and Y distance.

It's not just limited to that, though. The `MoveXInState` and `MoveYInState` classes both add functionality for, say, walking forward in the animation state, or jumping at the beginning. 