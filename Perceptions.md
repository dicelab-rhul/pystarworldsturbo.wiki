# Perceptions

<p align="justify"><code>Perception</code> is an abstract class representing a generic feedback <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Events"><code>Event</code></a> from the <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a> to an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a>.</p>

<p align="justify">After an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actions"><code>Action</code></a> attempt, the <code>Environment</code> sends one or more perceptions (depending on the implementation) to the relevant <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actuators"><code>Actuator</code></a> of the <code>Actor</code>, if available.</p>
