# Actor Appearance

<p align="justify"><code>ActorAppearance</code> is a stub class for the appearance of an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a>.</p>

<p align="justify">The idea is to have a custom temporary and immutable class for inclusion in perceptions such that it shows the relevant "features" of the <code>Actor</code> without allowing access to the internals of it.</p>

<p align="justify">One who implements a subclass of <code>Actor</code> should also implement a compatible subclass of <code>ActorAppearance</code>, and make it possible to quickly generate the latter from the former.</p>
