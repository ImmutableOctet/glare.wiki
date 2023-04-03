# Archetypes

## Table of Contents

* [Imports](#Imports)
* [States](#States)

## Summary

Archetypes provide a means of describing an entity's _structural blueprint_ through [composition](https://en.wikipedia.org/wiki/Composition_over_inheritance).

That is, a document declaring
* what components the entity has,
* what states it can enter,
* what children it has,
* what logic runs concurrently or conditionally with that entity,
* etc.

A good way to view archetypes is; a means of describing a particular piece of data or logic that can be attached to an entity _arbitrarily_.

Archetypes are generally considered _standalone structural elements_ that can be extended and freely reconfigured by the user, however, they can also be utilized to provide concrete behaviors, such as [**states**](#states), or as a side-effect of attaching a [**component**](#components).

Archetypes and their contents are used to build a [factory](https://en.wikipedia.org/wiki/Factory_\(object-oriented_programming\)) data structure, used to instantiate multiple instances of a particular entity type.

### Imports

Imports allow the user to specify the name of another **archetype** to be merged in-place into the current entity, allowing for straight-forward composition.

Imports are processed first-to-last, meaning the latest import always takes precedence in the case of a conflict. e.g. if two archetypes contain definitions for the same component, the component definition from the archetype imported last will be used.

With that in mind, however, imports are the first elements processed in an archetype. This means that if the archetype performing the import, for example, overrides the definition of a component, that archetype's definition will take precedence over its imported definitions.

Although archetypes are generally JSON files, the `.json` suffix should be avoided when specifying archetypes by name.

**Import declarations may be performed using `string` or `array` syntax. e.g.**

```
"import": "some_archetype_name"
```
```
"import": ["first_archetype", "second_archetype"]
```

> NOTE: \
Cyclic imports may produce undefined behavior. Be sure to only ever establish one-way relationships between archetypes. \
\
e.g. Assuming archetype `A` imports archetype `B`, which in turn imports archetype `C`, \
**`C` shall never import `A` or `B`, and `B` shall never import `A`**

### Components

A component is a reflected data type used to attach a particular property, behavior, or other attribute to an entity. Components commonly have the `Component` suffix, which under default configuration of the engine may be omitted by using `lower_snake_case` syntax. e.g. uses of `NameComponent` can be replaced with `name`, `CollisionComponent` with `collision`, etc.

Components can range from simplistic [POD](https://en.wikipedia.org/wiki/Passive_data_structure)-like data structures to fully featured classes, but are commonly kept as simple as possible to allow for ease-of-use in composition.

Components utilize the same general-purpose [[object construction rules|Object Construction: Rules and Syntax]] used throughout the engine.

### States

A state is a configuration of an entity that can be activated on demand.

States are a combination of **logic** <sup>(event-triggers, threads, etc.)</sup> and **data** <sup>(components, variables, etc.)</sup>.

> <sup>States can be thought of as a (temporary) change of the entity's archetype.</sup>

States are inherently self-contained, although side effects from entering a state may be exposed by its implementation.

For example, a state can opt to change a component in such a way that the modifications are persistent between state changes. Likewise, states also have the ability to alter [[global variables|EntityScript#variables]] that in turn may impact the behavior of other states and routines. Developers utilizing states should take into consideration the possible side effects of a state before switching to it.

With that said, the concept behind a state is to be able to switch to it in order to **_conditionally change the behavior of an entity_**. This does have the implication that the state will behave consistently, although _this may not always be the case in practice_.

Upon activation a state launches any top-level [[threads|Threads]] associated with it. These threads begin execution immediately, unless otherwise configured. Threads themselves may also spawn their own sub-threads. Sub-threads usually do not have a tie to their originating thread, but they are inherently tied to the **state** that spawned their originating thread. This means that in the case of sub-threads, unless they are [[detached|Threads#Detachment]], the lifetime of the thread is still tied to the **state** that spawned it, <u>_implicitly terminating if the entity's state changes_</u>.