[State Machine Tutorial -- GdQuest](https://www.gdquest.com/tutorial/godot/design-patterns/finite-state-machine/)

![finite_state_machine_sketch](https://github.com/user-attachments/assets/0f644edd-dab8-43bc-aaaf-0f97d9de517c)

The bubbles represent states, and the arrows indicate transitions. Next to each arrow, we have a corresponding input that triggers the transition: it can be the player pressing a key or something happening in the game world, like the character colliding with the floor.

You use finite state machines to:

Make it easier to add new states and behaviors to your game. For example, you can add a new state for a character to glide without changing the code for the other states.
Control better the transitions between states, ensuring that the character doesn’t play the wrong animation in a given state, for example.
Split your code into separate states, making reading and isolating behaviors easier.