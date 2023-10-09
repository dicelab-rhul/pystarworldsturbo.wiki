# Mind Core

<p align="justify">A <code>MindCore</code> is an optional sub-component of a <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Mind"><code>Mind</code></a> that provides custom revising and deciding functionalities as implemented by a user of the platform.</p>

<p align="justify">The <code>MindCore</code> class defines abstract stubs for the following methods:</p>

* <code>revise(self) -> None</code> for the revising functionality.
* <code>decide(self) -> Iterable[Action]</code> for the deciding functionality.

<p align="justify">Please note that:</p>

* Unlike in <code>Mind</code> objects, <code>decide(self) -> Iterable[Action]</code> returns the decided actions.
* Otherwise, the meaning of <code>revise(self) -> None</code> and <code>decide(self) -> Iterable[Action]</code> is the same as in a <code>Mind</code> object.
