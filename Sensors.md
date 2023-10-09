# Sensors

<p align="justify">A <code>Sensor</code> is a component of an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a> that is responsible for receiving perceptions from the <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a>, and storing them in a queue for future retrieval.</p>

<p align="justify">Each <code>Sensor</code> has a whitelist of <code>Perception</code> types it is subscribed to, and will throw an error upon receiving an input that does not match any type in the whitelist.</p>

<p align="justify">A <code>Sensor</code> object exposes the following methods:</p>

* <code>subscribe_to_event_type(self, event_type: Type[Perception]) -> None</code>: adds <code>event_type</code> to the whitelist, if not already present.
* <code>unsubscribe_from_event_type(self, event_type: Type[Perception]) -> None</code>: removes <code>event_type</code> from the whitelist, if present.
* <code>is_subscribed_to(self, event_type: Type[Perception]) -> bool</code>: returns whether or not <code>event_type</code> is in the whitelist.
* <code>sink(self, perception: Perception) -> None</code>: sinks a <code>Perception</code> for later retrieval.
* <code>has_perception(self) -> bool</code>: returns whether or not there are any perceptions available for retrieval.
* <code>source(self) -> PyOptional[Perception]</code>: returns a <code>PyOptional[Perception]</code> that is empty, if there is no <code>Perception</code> available for retrieval, and contains the oldest <code>Perception</code> that was not retrieved yet, otherwise.
* <code>source_all(self) -> Iterable[Perception]</code>: returns an <code>Iterable</code> containing all the available perceptions that have not been retrieved yet.

<p align="justify">A <code>Sensor</code> implementation must specify the whitelist in the constructor.</p>
