# Messages

<p align="justify">A <code>Message</code> is a form of <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Perceptions"><code>Perception</code></a> that enables <a href="https://github.com/dicelab-rhul/pystarworldsturbo/wiki/Actor"><code>Actor</code></a> communication.</p>

<p align="justify">A message is made by the following:</p>

* A content whose type is <code>MessageContentType</code>.
* A <code>str</code> sender ID.
* A (potentially empty) <code>Iterable[str]</code> of recipients IDs.

<p align="justify">In particular, <code>MessageContentType</code> is a recursive <code>TypeAlias</code> defined as follows:</p>

* <code>MessageContentSimpleType: TypeAlias = int | float | str | bool</code>
* <code>MessageContentType: TypeAlias = MessageContentSimpleType | bytes | list["MessageContentType"] | dict[MessageContentSimpleType, "MessageContentType"]</code>

<p align="justify">Additionally, <code>MessageContentBaseType</code> is defined for use in <code>isinstance()</code> methods:</p>

* <code>MessageContentBaseType: Any = (int, float, str, bool, bytes, list, dict)</code>
