# The PyStarWorldsTurbo Wiki

<p align="justify">This Wiki is intended to help you familiarise with PyStarWorldsTurbo, a <code>Python 3.10+</code> library for multi-agent environments.</p>

## Important information about this Wiki

<p align="justify">Each page has a footer containing a table of contents specyfing the order in which the pages are expected to be read. Please ignore the list to the right of each pages, as it merely shows the pages in alphabetical order.</p>

## What PyStarWorldsTurbo is

<p align="justify">PyStarWorldsTurbo is a <code>Python 3.10+</code> library that contain <code>Enums</code> and abstract <code>Classes</code> defining the skeleton of a multi-agent platform. With the exception of <code>ActionResult</code>, none of the classes can be directy instantiated. One must to subclass each of them, as needed, and implement the relevant contextual behaviours in order to have a proper multi-agent platform.</p>

## What PyStarWorldsTurbo provides
<p align="justify">PyStarWorldsTurbo provides the following:</p>

* An abstract <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Identifiable"><code>Identifiable</code></a> class for everything that should have an ID.
* Abstract classes for <code>Identifiable</code> elements and their sub-parts: <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Body"><code>Body</code></a>, <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a>, <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Mind"><code>Mind</code></a>, <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Mind-Core"><code>MindCore</code></a>, <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Sensors"><code>Sensor</code></a>, and <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actuators"><code>Actuator</code></a>.
* An abstract <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Events"><code>Event</code></a> class.
* Abstract classes for inputs and outputs for actors: <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Perceptions"><code>Perception</code></a> and <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actions"><code>Action</code></a> (the latter being a subclass of <code>Event</code>).
* An abstraction for the appearance of actors, meant to be used in perceptions only: <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor-appearance"><code>ActorAppearance</code></a>.
* An abstraction for messages (a form of <code>Perception</code>) and their content: <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Messages"><code>Message</code></a>, <code>MessageContentSimpleType</code>, <code>MessageContentType</code>, <code>MessageContentBaseType</code>. The latter is only meant for class checks in <code>isinstance()</code> methods.
* An <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Action-results-and-outcomes"><code>ActionOutcome</code></a> enumeration to express impossible, successful, and failed <code>action</code> attempts, and an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Action-results-and-outcomes"><code>ActionResult</code></a> wrapper for it.
* An abstract <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Ambient"><code>Ambient</code></a> class for the actors to live and act in, and an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a> wrapper that executes the actors' actions, and feeds back perceptions to them.
* An abstract <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Physics"><code>ActionExecutor</code></a> class representing the physics of the <code>Environment</code> for what concerns <code>Action</code> attempts.
* An abstract <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Physics"><code>ExecutorFactory</code></a> class that may or may not create and return an <code>ActionExecutor</code> for a certain <code>Action</code> (hence, the <code>PyOptional</code> wrapper for the return value of the <code>get_executor_for(action: Action)</code> method).
* An abstract <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Location-appearance"><code>LocationAppearance</code></a> class for the appearance of discrete sub-parts of an <code>Ambient</code>, meant to be used in perceptions only.
* A pool of custom <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Exceptions"><code>Exception</code></a> classes.
* A utility method to explicitly ignore unwanted inputs.

