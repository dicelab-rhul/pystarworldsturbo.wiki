# Physics

<p align="justify">The <code>Physics</code> of an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a> represent the rules governing <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actions"><code>Action</code></a> attempts in that <code>Environment</code>. The <code>Physics</code> should be repreented by a set of <code>ActionExecutor</code> implementations, each for a different type of <code>Action</code>. As <code>Action</code> attempts are platform specific, only the abstract stub <code>ActionExecutor</code> is provided.</p>

<p align="justify"><code>ActionExecutor</code> implements the <code>execute(self, env: Environment, action: Action) -> ActionResult</code> method whose logic is as follows:</p>

* The <code>is_possible(self, env: Environment, action: Action) -> bool</code> method is called to check whether or not the preconditions for attempting <code>action</code> in <code>env</code> are met. If not, an <code>ActionResult</code> wrapping <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Action-results-and-outcomes"><code>ActionOutcome.impossible</code></a> is returned.
* The <code>attempt(self, env: Environment, action: Action) -> ActionResult</code> method is called, and its <code>ActionResult</code> return value is collected. If the <code>ActionResult</code> wraps <code>ActionOutcome.failure</code> (i.e., because of an error), it is returned as such.
* Otherwise, the only remaining possibility is that the return value of <code>attempt(self, env: Environment, action: Action) -> ActionResult</code> wraps <code>ActionOutcome.success</code>. Upon collecting it, the post-conditions are checked via the <code>succeeded(self, env: Environment, action: Action) -> bool</code> method. Depending on whether or not the post-conditions are met, an <code>ActionResult</code> wrapping <code>ActionOutcome.success</code> or <code>ActionOutcome.failure</code> is returned.


<p align="justify">The following methods are provided as abstract stubs by <code>ActionExecutor</code>:</p>

* <code>is_possible(self, env: Environment, action: Action) -> bool</code>
* <code>attempt(self, env: Environment, action: Action) -> ActionResult</code>
* <code>succeeded(self, env: Environment, action: Action) -> bool</code>

<p align="justify">Additionally, the abstract <code>ExecutorFactory</code> class provides an abstract method stub for the static method <code>def get_executor_for(action: Action) -> PyOptional[ActionExecutor]</code> whose implementations should return a <code>PyOptional[ActionExecutor]</code> that is empty if no <code>ActionExecutor</code> for <code>action</code> is available, or wrapping the appropriate <code>ActionExecutor</code> otherwise.</p>