## Summary

Entity **[[threads|Threads]]** are supported by a number of constructs throughout the engine.

Most notably, this includes features like **[[archetypes|Archetypes#Threads]]** and **[[states|States#Threads]]**.

This article covers the standard behavior that **glare engine** uses to parse and process thread definitions in these circumstances.

## Thread List Syntax

For supported constructs, a `threads` field is commonly used to declare or define what threads are available.

This field can be either an **array**, **string**, or **object**.

_If the `threads` field is an **object**, each element's key will be used as the [[thread's name|Threads#Names]], whereas the element's value will be used as its [content](#Thread-Content):_
```json
"threads":
{
	"my_thread":
	[
		"print(\"Hello from my_thread\")"
	],
	
	"my_other_thread": "path/to/my_other_thread"
}
```

_If the `threads` field is an **array**, each element is enumerated and processed as an **_anonymous thread_**, meaning that the [[thread's name|Threads#Names]] is not explicitly set in the declaration phase, but could be later defined in the thread's [contents](#Thread-Content), using a [[name instruction|EntityScript#Name]]:_
```json
"threads":
[
	[
		"print(\"Hello from an anonymous thread\")"
	],
	
	"path/to/my_other_anonymous_thread",
	
	[
		"name(\"named_thread\")",
		"print(\"Hello from named_thread\")"
	]
]
```

_If the `threads` field is a **string**, the value is used directly as the [content](#Thread-Content) of the thread, meaning a single thread will be loaded from the path specified:_
```json
"threads": "path/to/some_thread"
```

When a string/path is used to load a thread, that thread's filename (excluding its extension) is adopted as its name.

## Thread Content

A thread's content may be supplied as either an **[array](#array-syntax)**, **[string](#string-syntax)**, or **[object](#object-syntax)**.

### Array Syntax:
If the thread's content is an **array**, each element will be treated as an [[instruction|EntityScript#instructions]]. In most cases, these will be string values presenting lines of [[Entity Script|EntityScript]] source code, although both nested **array** and **object** syntax is also supported.

_Example of **string** elements:_
```json
[
	"print(\"Waiting 10 seconds...\")",
	"sleep(10)",
	"print(\"10 seconds are up.\")"
]
```

If a nested **array** is used, each element of the array is treated as an instruction to be bundled into a [[multi-instruction block|EntityScript#multi-instruction-blocks]], allowing for multiple actions to take place on one update tick.

_Example of **array** elements:_
```json
[
	[
		"print(\"First operation, executed on first tick, along with Second and Third\")",
		"print(\"Second operation, executed on first tick, along with First and Third\")",
		"print(\"Third operation, executed on first tick, along with First and Second\")"
	],
	
	"print(\"Fourth operation, executed on second tick\")",
	"print(\"Fifth operation, executed on third tick\")",
]
```
<sup>Sub-instructions in a multi-instruction block are always executed in-order, on the same thread update tick.</sup>

If a nested **object** is used, the result is a manual `update` instruction. These instructions can be useful, as they provide a natural way of updating one or more components' members in a similar manor to a **[[state|States]]**, or **[[archetype|Archetypes#Components]]**:
```json
[
	{
		"NameComponent": "Some Name"
	}
]
```

Manual `update` instructions also have an optional `target` field, which allows for specification of a _different entity_ to be updated than the _context entity_. This can be performed using [[Entity Reference Syntax|EntityScript#entity-references]]:
```json
[
	{
		"target": "child(my_child)",
		
		"NameComponent": "Some Name for my_child",
	}	
]
```

These manual `update` instructions behave similarly to any other instruction, in that they execute in their entirety once reached. This means that multiple components may be updated in a single update tick.

### String Syntax

Direct usage of a **string** value (i.e. un-nested) allows for specification of a file path to an [[Entity Script|EntityScript]] detailing the thread's contents.

_This syntax allows for a thread's content to be stored remotely, allowing for a more intuitive development experience:_
```json
"path/to/my_script"
```

Paths are relative to the _owning construct_'s working directory. This in turn allows for better encapsulation for things like **[[states|States]]** or **[[archetypes|Archetypes]]** as script files can be contained in designated sub-directories.

### Object Syntax

Object syntax allows for the entirety of a thread's contents to be a manual `update` instruction. For more details, please view the nested **object** segment of the [Array Syntax section](#array-syntax) above.

_Example using **object** syntax:_
```json
{
	"target": "parent",
	
	"+camera": { "fov": 120.0 }
}
```