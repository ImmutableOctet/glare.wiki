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

Objects of varying types may be deserialized from JSON or string format using several interfaces within the engine. e.g. `engine::load`, `MetaTypeDescriptor`, `EntityFactory`, etc. To maximize flexibility and maintain consistency between engine features, several syntax options are available to serve this function.

### JSON Object Syntax

JSON objects allow for detailed specification of type instances. The element's `key` is used as the identifier of the targeted data-member, but may also optionally specify the implied type to be used in the construction of the element's `value`.

The syntax for a `key` is `"member_name[:explicit_type]": ...`.

Element `value`s are handled recursively as any other JSON value, with the type either being explicitly provided as part of the `key`, or inferred from the data-member identified by the `key`. (see above)

Non-string and non-identifier based keys are also allowed. The format for these keys is similar to [[standard object syntax|EntityScript#object-construction]], but the `member_name` input may be declared as a parentheses-enclosed `()` expression, or function call. These keys will be evaluated and/or converted immediately in most scenarios.

Examples:
> **my_function_call()**[:intended_value_type] \
> **(** some_value_a + some_value_b * my_func(some_value_c) **)**[:intended_value_type]

<sup>Any expression more advanced than a function call shall be enclosed in parentheses.</sup>

### JSON Array Syntax

JSON arrays are processed as an unnamed sequential input, where each element will either adopt no name, or the member-name associated with the array-index, if applicable. The indexed member-names are resolved using EnTT's data-member enumeration functionality.

Primitive array values are stored/converted to their appropriate native type, with the exception of string values, which follow [the same evaluation rules listed below](#String-Values).

Array values are handled recursively for each applicable data-member, according to their index.

Object values follow the standard [JSON Object Syntax](#JSON-Object-Syntax).

### String Values

String values may be contextually treated as evaluable expressions.

This allows for **indirection**, as the user is allowed to reference established values from other contexts, such as by calling functions exposed by the public API, or referencing the members of other objects. For example, when describing a component within an **[[archetype|Archetypes]]**, you're allowed to reference the public values found in other components.

> NOTE: \
Cyclical dependencies may produce unintended side effects. In most cases, evaluation is performed linearly in the order of declaration.

String values may also be implicitly or explicitly converted to a type using `:` [[cast|EntityScript#type-casts]] or [[construction|EntityScript#object-construction]] `()` syntax.

To avoid implicit evaluation of string values, double quotes `"` may be used to declare a string literal. In the case of JSON formatted strings, these quotes must be escaped using the `\` character.

Example:
> \\\"My String Value\\\"

<sup>NOTE: Single quotes `'` are not currently supported.</sup>

_This syntax is not necessary for standalone [[EntityScript|EntityScript]] files._

### Comma-Separated Values

In the case of a known or _inferred_ type, comma separated values may be used as sequential input, similar to [JSON Array Syntax](#JSON-Array-Syntax). Each separated element of the string is treated as an evaluable [string value](#String-Values), without an implied type. Implicit type conversion may be performed during the [runtime construction phase](#Runtime-Object-Construction-&-Modification) in an attempt to coerce the inputs.

### Container support

...

## Runtime Object Construction & Modification

Generally speaking, actual object construction is a deferred step, such as is the case with **[[components|Components]]**, found in **[[archetypes|Archetypes]]**. This is an intrinsic feature of the engine and is quite useful when the user intends to build several object instances from the same description.

However, there are many cases where construction or in-place modification of a type is performed immediately after the processing and parsing phases. e.g. in the case of `engine::load`, construction or modification is performed right away.

> NOTE: \
The context, configuration and intended side effects of runtime construction are controlled by the system responsible for the instantiation. This means that although a general overview of available construction methods can be provided here, which steps are taken rests largely on the particular application.

In most cases, runtime construction is first attempted as-is, using the _reflected_ constructors for the encoded type. Values and expressions, stored during the [initial parsing and processing phases](#Construction-Syntax), are evaluated as input. If exact construction cannot be performed, default construction, followed optionally by data-member assignment is attempted. Similar evaluation rules are followed when performing assignment of individual data-members.

Members' names (identifiers) are established either through directly provided strings, as is the case of [JSON Object Syntax](#JSON-Object-Syntax), or through sequential (i.e. index-based) lookup, based on EnTT's member-enumeration functionality.

In the case of objects constructed from other objects of the same type, an explicit _fallback_ is provided that uses EnTT's copy-construction functionality for `entt::meta_any` (`engine::MetaAny`).