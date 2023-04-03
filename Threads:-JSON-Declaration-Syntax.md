# Threads: JSON Declaration Syntax

## Summary

**Entity threads** are supported by a number of constructs throughout the engine. Most notably, this includes features like **[[archetypes|Archetypes#Threads]]** and **[[states|States#Threads]]**.

This article covers the standard behavior that **glare engine** uses to parse and process thread definitions in these circumstances.

## Thread List Syntax

For supported constructs, a `threads` field is commonly used to declare or define what threads are available. This field can be either an **array**, **string**, or **object**.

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

_If the `threads` field is a **string**, the value is used directly as the [content](#Thread-Content) of the string, meaning a single thread will be loaded from the path specified:_
```json
"threads": "path/to/some_thread"
```

## Thread Content

A thread's content may be supplied as either an **array**, **string**, or **object**.