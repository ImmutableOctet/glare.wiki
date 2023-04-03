# Threads: JSON Declaration Syntax

## Summary

**Entity threads** are supported by a number of constructs throughout the engine. Most notably, this includes features like **[[archetypes|Archetypes#Threads]]** and **[[states|States#Threads]]**.

This article covers the standard behavior that **glare engine** uses to parse and process thread definitions in these circumstances.

## Thread List Syntax

If the `threads` field is an object, each element's key will be used as the [[thread's name|Threads#Names]], whereas the element's value will be used as the thread's [content](#Thread-Content):
```json
"threads":
{
	"my_thread":
	[
		"print(\"Hello from my_thread\")"
	]
}
```


## Thread Content

A thread's content may be supplied using one of [] methods.