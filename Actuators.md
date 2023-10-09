# Actuators

<p align="justify">An <code>Actuator</code> is a component of an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a> that is responsible for attempting actions in the <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a>.</p>

<p align="justify">Each <code>Actuator</code> has a whitelist of <code>Action</code> types it is subscribed to, and will throw an error upon receiving an input that does not match any type in the whitelist.</p>

<p align="justify">An <code>Actuator</code> object exposes the following methods:</p>

* <code>subscribe_to_event_type(self, event_type: Type[Action]) -> None</code>: adds <code>event_type</code> to the whitelist, if not already present.
* <code>unsubscribe_from_event_type(self, event_type: Type[Action]) -> None</code>: removes <code>event_type</code> from the whitelist, if present.
* <code>is_subscribed_to(self, event_type: Type[Action]) -> bool</code>: returns whether or not <code>event_type</code> is in the whitelist.
* <code>sink(self, perception: Action) -> None</code>: sinks an <code>Action</code> for a future attempt.
* <code>has_pending_actions(self) -> bool</code>: returns whether or not there are any actions available for future attempts.
* <code>source(self) -> PyOptional[Action]</code>: returns a <code>PyOptional[Action]</code> that is empty, if there is no <code>Action</code> available for future attempts, and contains the oldest <code>Action</code> that was not attempted yet, otherwise.
* <code>source_all(self) -> Iterable[Action]</code>: returns an <code>Iterable</code> containing all the available actions that have not been attempted yet.

<p align="justify">An <code>Actuator</code> implementation must specify the whitelist in the constructor.</p>
