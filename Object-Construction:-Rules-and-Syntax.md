# Object Construction: Rules and Syntax

## Summary

Glare Engine utilizes a set of generalized rules for processing and instantiating objects from serial data (e.g. JSON).
This page defines an overview of how this is performed, and what to expect in terms of side-effects or common practices.


### Types

Data types, including their functions, members, properties, etc. are usable at runtime through the [reflection system](https://github.com/skypjack/entt/blob/master/docs/md/meta.md). All types are backed by a concrete, _statically defined_ type in the C++ language, meaning the underlying definition must exist in a loaded binary, and shall be ABI-compatible with all modules attached to the engine. i.e. mixing type definitions between binaries may have unintended side effects.

### Names

Standard convention for type names (excluding primitives), is to use CamelCase, although some types, such as [[Components]] allow for aliasing via more natural snake_case syntax. All type names under the `engine` namespace are reserved by the engine itself, and are usable through top-level (i.e. unqualified) scope. e.g. `engine::NameComponent` is made available as the `NameComponent` identifier.

See also: [[Hashing and Identifiers]]

### Reflection



### Syntax