# Action results and outcomes

<p align="justify">After an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actions"><code>Action</code></a> is attempted according to the <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Physics"><code>Physics</code></a> of an <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Environment"><code>Environment</code></a>, an <code>ActionResult</code> is created to be potentially included in the resulting <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Perceptions"><code>Perception</code></a>. <code>ActionResult</code> is a simple wrapper for the <code>ActionOutcome</code> returned by the <code>Physics</code> after the attempt.</p>

<p align="justify"><code>ActionOutcome</code> is an <code>Enum</code> with the following values:</p>

* <code>impossible</code>, representing attempts where the pre-conditions are not met.
* <code>failure</code>, representing attempts where either an error happened, or the post-conditions are not met.
* <code>success</code>, representing errorless attempts where both the pre-conditions and the post-conditions are met.
