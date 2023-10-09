# Actor

<p align="justify">An <code>Actor</code> is a <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Body"><code>Body</code></a> with additional capabilities. Most notably:</p>

* Perceiving (for some definition of <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Perceptions"><code>Perception</code></a>).
* Revising its internal beliefs.
* Deciding a set of actions to perform next.
* Attempting a set of actions in parallel in an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a> (possibly the one wrapping the <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Ambient"><code>Ambient</code></a> it resides in).

<p align="justify">An <code>Actor</code> contains sub-components that are specialised in providing the above capabilities. In particular:</p>

* A <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Mind"><code>Mind</code></a> providing the revision and decision capabilities, and overseeing the perceiving and <code>Action</code> attempt capabilities.
* A set of <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Sensors"><code>Sensor</code></a> appendices providing the perceiving capabilities.
* A set of <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actuators"><code>Actuator</code></a> appendices providing the <code>Action</code> attempt capabilities.

<p align="justify">The <code>Actor</code> coordinates the interactions between the <code>Mind</code>, the various appendices, and the <code>Environment</code>. It does so in a cycle, represented by the abstract <code>cycle()</code> method.</p>

<p align="justify">Additionally, any implementation of <code>Actor</code> should make it possible to generate an implementation of <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor-appearance"><code>ActorAppearance</code></a>, representing how such <code>Actor</code> is perceived by other actors.</p>