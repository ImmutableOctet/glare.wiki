# Object Construction: Rules and Syntax

## Summary

Glare Engine utilizes a set of generalized rules for processing and instantiating objects from serial data (e.g. JSON).
This page defines an overview of how this is performed, and what to expect in terms of side-effects or common practices.

See also: [[EntityScript]]

### Types

Data types, including their functions, members, properties, etc. are usable at runtime through the [reflection system](https://github.com/skypjack/entt/blob/master/docs/md/meta.md).

All types are backed by a concrete, _statically defined_ type in the C++ language, meaning the underlying definition must exist in a _single_ loaded binary, and shall be ABI-compatible with all modules attached to the engine. Similarly, a loaded module is responsible for exposing its own public API. Extending the API (i.e. type definitions) of another module may have unintended runtime characteristics and should be avoided if at all possible.

<sup>_Mixing type definitions between binaries may have unintended side effects._</sup>

### Names

Standard convention for type names, with the exception of primitives, is to use CamelCase.

Some types, such as [[Components]], allow for context-specific aliasing via more natural snake_case syntax. These aliases are not exposed under EnTT's `meta` system, but are usable in most evaluation scenarios.

All type names under the `engine` namespace are reserved by the engine itself, and are usable through top-level (unqualified) scope. e.g. `engine::NameComponent` is made available as the `NameComponent` identifier. Name conflicts between modules should be avoided ([see above](#Types)).

See also: [[Hashing and Identifiers]], [[EntityScript]]


***


## Construction Syntax

Objects of varying types may be deserialized from JSON or string format using several interfaces within the engine, e.g. `engine::load`, `MetaTypeDescriptor`, `EntityFactory`, etc. To maximize flexibility and maintain consistency between engine features, several syntax options are available to serve this function.

### JSON Object Syntax

### JSON Array Syntax

### String values

String values may be contextually treated as evaluable expressions.

This allows for **indirection**, as the user is allowed to reference established values from other contexts, such as by calling functions exposed by the public API, or referencing the members of other objects. For example, when describing a component within an [[archetype|Archetypes]], you're allowed to reference the public values found in other components.

> NOTE: \
Cyclical dependencies may produce unintended side effects. In most cases, evaluation is performed linearly in the order of declaration.

String values may also be implicitly or explicitly converted to a type using `:` cast or construction `()` syntax.

To avoid implicit evaluation of string values, double quotes `"` may be used to declare a string literal. In the case of JSON formatted strings, these quotes must be escaped using the `\` character.

Example:
> \\\"My String Value\\\"

<sup>NOTE: Single quotes `'` are not currently supported.</sup>

_This syntax is not necessary for standalone [[EntityScript|EntityScript]] files._

### Comma-Separated Values

In the case of a known or _inferred_ type, comma separated values may be used as sequential input, similar to [JSON Array Syntax](#JSON\ Array\ Syntax). Each separated element of the string is treated as an evaluable [string value](#String values), without an implied type. Implicit type conversion may be performed during the [runtime construction phase](#Runtime Object Construction & Modification) in an attempt to coerce the inputs.

### Container support

...

## Runtime Object Construction & Modification

Generally speaking, actual object construction is a deferred step, such as is the case with [[Components]], found in [[Archetypes]]. This is an intrinsic feature of the engine and is quite useful when the user intends to build several object instances from the same description.

However, there are many cases where construction or in-place modification of a type is performed immediately after the processing and parsing phases. e.g. in the case of `engine::load`, construction or modification is performed right away.

> NOTE: \
The context, configuration and intended side effects of runtime construction are controlled by the system responsible for the instantiation. This means that although a general overview of available construction methods can be provided here, which steps are taken rests largely on the particular application.

In most cases, runtime construction is first attempted as-is, using the _reflected_ constructors for the encoded type. Values and expressions, stored during the [initial parsing and processing phases](#Construction Syntax), are evaluated as input.