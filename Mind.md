# Mind

<p align="justify">A <code>Mind</code> is a component of an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a> that provides stubs for the autonomous revising and deciding capabilities of the <code>Actor</code>, as well as stubs for the perceiving and <code>Action</code> attempting capabilities which are expected to work in collaboration with <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Sensors"><code>Sensor</code></a> and <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actuators"><code>Actuator</code></a> appendices, and the <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a> itself.</p>

<p align="justify">A <code>Mind</code> implementation can provide the revising and deciding functionalities directly, or wrap a <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Mind-Core"><code>MindCore</code></a> provided by the user which implements such functionalities.</p>


<p align="justify">Either way, the <code>Mind</code> class defines four abrstact methods:</p>

* <code>perceive(self, *args: Any, **kwargs: Any) -> None</code> for the perceiving functionality. Its arguments are expected to be a combination of implementations of the <code>Perception</code> class, and/or an <code>Iterable</code> of them. The method is expected to have side effect, so to store the received perceptions.
* <code>revise(self) -> None</code> for the revising functionality. It is expected to have side effects, in order to update the <code>Actor</code> internal beliefs, given the latest stored perceptions. 
* <code>decide(self) -> None</code> for the deciding functionality (see note below).
* <code>execute(self) -> Iterable[Action]</code> for the <code>Action</code> attempt functionality. It should return the actions that vere previously decided by <code>decide(self) -> None</code>, so that the <code>Actor</code> can feed each of them to the appropriate <code>Actuator</code>.

<p align="justify">Please note that:</p>

* Unlike in <code>MindCore</code> objects, <code>decide(self) -> None</code> does not return anything (i.e, it is expected to have side effects, and store the actions in some instance attribute, e.g., <code>self.__next_actions</code>). Potentially, it can call the <code>decide(self) -> Iterable[Action]</code> method of a wrapped <code>MindCore</code>.
* Potentially, the <code>revise(self) -> None</code> method can call the <code>revise(self) -> None</code> method of a wrapped <code>MindCore</code>.
