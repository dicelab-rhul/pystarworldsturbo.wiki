# The PyStarWorldsTurbo Wiki

<p align="justify">This Wiki is intended to help you familiarise with PyStarWorldsTurbo, a <code>Python3</code> library for multi-agent environments.</p>

## Important information about this Wiki

<p align="justify">Each page has a footer containing a table of contents specyfing the order in which the pages are expected to be read. Please ignore the list to the right of each pages, as it merely shows the pages in alphabetical order.</p>

## What PyStarWorldsTurbo is

<p align="justify">PyStarWorldsTurbo is a <code>Python3</code> library that contain <code>Enums</code> and abstract <code>Classes</code> defining the skeleton of a multi-agent platform. None of the classes can be directy instantiated. One must to subclass each of them, as needed, and implement the relevant contextual behaviours in order to have a proper multi-agent platform.</p>

## What PyStarWorldsTurbo provides
<p align="justify">PyStarWorldsTurbo provides the following:</p>

* An abstract <code>Identifiable</code> class for everything that should have an ID.
* Abstract classes for <code>Identifiable</code> elements and their sub-parts: <code>Body</code>, <code>Actor</code>, <code>Mind</code>, <code>MindCore</code>, <code>Sensor</code>, and <code>Actuator</code>.
* An abstract <code>Event</code> class.
* Abstract classes for inputs and outputs for actors: <code>Perception</code> and <code>Action</code> (the latter being a subclass of <code>Event</code>).
* An abstraction for the appearance of actors, meant to be used in perceptions only: <code>ActorAppearance</code>.
* An abstraction for messages (a form of <code>Perception</code>) and their content: <code>Message</code>, <code>MessageContentSimpleType</code>, <code>MessageContentType</code>, <code>MessageContentBaseType</code>. The latter is only meant for class checks in <code>isinstance()</code> methods.
* An <code>ActionOutcome</code> enumeration to express impossible, successful, and failed <code>action</code> attempts, and an <code>ActionResult</code> wrapper for it.
* An abstract <code>Ambient</code> class for the actors to live and act in, and an <code>Environment</code> wrapper that executes the actors' actions, and feeds back perceptions to them.
* An abstract <code>ActionExecutor</code> class representing the physics of the <code>Environment</code> for what concerns <code>Action</code> attempts.
* An abstract <code>ExecutorFactory</code> class that may or may not create and return an <code>ActionExecutor</code> for a certain <code>Action</code> (hence, the <code>PyOptional</code> wrapper for the return value of the <code>get_executor_for(action: Action)</code> method).
* An abstract <code>LocationAppearance</code> class for the appearance of discrete sub-parts of an <code>Ambient</code>, meant to be used in perceptions only.
* A pool of custom <code>Exception</code> classes.
* A utility method to explicitly ignore unwanted inputs.

