# Archetypes

## Table of Contents

* [Summary](#Summary)
* [Imports](#Imports)
* [Components](#Components)
* [Instantiation](#Instantiation)
* [States](#States)
* [Threads](#Threads)
* [Children](#Children)
* [Other Attributes](#Other-Attributes)

## Summary

**Archetypes** provide a means of describing an entity's _structural blueprint_ through [composition](https://en.wikipedia.org/wiki/Composition_over_inheritance).

That is, a document declaring
* what components the entity has,
* what states it can enter,
* what children it has,
* what logic runs concurrently or conditionally with that entity,
* etc.

A good way to view archetypes is; a means of describing a particular piece of data or logic that can be attached to an entity _arbitrarily_.

Archetypes are generally considered _standalone structural elements_ that can be extended and freely reconfigured by a developer, however, they can also be utilized to provide concrete behaviors, such as [**states**](#states), or as a side-effect of attaching a [**component**](#components).

## Composition

**Archetypes** and their contents are used to build a [factory](https://en.wikipedia.org/wiki/Factory_\(object-oriented_programming\)) data structure, used to instantiate multiple instances of a particular entity type.

This means that archetypes themselves are treated as _primitive building blocks_ that are **not uniquely instantiated on their own**, but are instead instantiated _indirectly_ as part of this greater **factory structure**. As such, processed archetypes are able to be mutated as the entity's factory definition is built, allowing for unique combinations that can change the original meaning or behavior of a particular element.

For example, you could have one **archetype** that is responsible for controlling which **[threads](#Threads)** or **[[actions|States#rules--triggers]]** execute when specific events occur, but not provide concrete definitions for anything. You could then, for various entity configurations, use composition to import different implementations that suit the particular entity's needs, without the original archetype knowing anything about the different types of entities, or their implementations.

## Instantiation

### Overview
An instantiation can be performed with any archetype, and in doing so, a shared _[factory](https://en.wikipedia.org/wiki/Factory_\(object-oriented_programming\))_ data structure is created, reducing overhead on repeated executions. It is common to use a _dedicated archetype_ to be invoked for a particular game object implementation. In this pattern, this _dedicated archetype_ would be responsible for aggregating other archetypes in a centralized location, separating what design elements are considered _composite_ vs. what is considered _concrete_.

### Partial Instantiation

An entity is considered partially instantiated prior to attachment of its _environment-dependent_ components (i.e. indirection). Attachment and evaluation of these components is normally delayed until all other derived entities (such as [children](#Children)) are themselves instantiated. This allows the developer to reference elements of other entities and components during the instantiation phase.

### Paths

Paths are used by archetypes in several places, but are especially useful for _**[imports](#Imports)**_ and _[external resources](#model)_.

_Paths are relative, taking into account several working directories established by the instantiating environment. These working directories are, in order of priority:_

* The Instantiated Archetype's Directory
* A Context-Specific Shared Directory
* The Service's Archetype Root Path
* The Engine's Archetype Root Path

## Imports

Imports allow the user to specify the name of another **archetype** to be **merged** in-place into the current entity, allowing for straight-forward composition.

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

_Alternative keys allowed: `imports`, `modules`, `merge`_

## Components

A **[[component|Components]]** is a (reflected) data type used to attach a particular property, behavior, or other attribute to an entity.

Components can be initialized with the same general-purpose [[object construction rules|Object Construction ‐ Rules and Syntax]] used throughout the engine.

An entry for a component can either appear at top-level within the **archetype** object itself, or as an entry in an explicit `components` field of the **archetype** object.

_Example using components as **top-level members** of an **archetype**:_
```json
"CollisionComponent":
{
	"shape:CollisionShapeDescription":
	{
		"primitive": "CollisionShapePrimitive::Capsule",
		
		"radius": 1.5,
		"height": 6.25
	}
},

"TransformComponent": {}
```

The explicit `components` field may be an **array**, **object**, or **string**.

If the type is an object, each key corresponds to the name of a component, whereas the value follows standard [[object construction syntax|Object Construction ‐ Rules and Syntax]].

_Example using dedicated `components` field as an **object**:_
```json
"components":
{
	"AlignmentComponent" : "child(player_model)"
}
```

_If the type is an **array**, each element is treated as the name of the component, and the component itself will be default constructed, if applicable:_
```json
"components": ["TransformComponent"]
```

_If the type is a **string**, the value will be treated as the name of the component, and the component itself will be default constructed, if applicable:_
```json
"components": "MotionComponent"
```

_If both the `components` field, and top-level component definitions exist in the same archetype, the contents of the `components` field shall be processed first._

_Alternative keys allowed: `component`_

For more details on components, please view the [[dedicated article on the subject|Components]].

## States

A **[[state|States]]** is a configuration of an entity that can be activated on demand.

<sup>States can be thought of as a (temporary) change of the entity's archetype.</sup>

By default, an entity is 'stateless' -- that is to say, unless explicitly set using the **[default_state](#default-state) field**, an entity will not activate any of its states, despite being capable of activation.

This can be useful, as we can make the assumption that an entity is in a 'dormant' or 'inactive' state, until an initial state-change operation takes place. While in this dormant state, all other configurations of the archetype are applied, as if the entity had no state definitions at all.

States can be defined using the top-level **`states`** field of the **archetype**. This `states` field may be an **object**, **array**, or **string**.

If the `states` field is an **object**, each entry's key is treated as the name of the state.

_The entry's value may be either an embedded JSON object, containing the state definition:_
```json
"states":
{
	"my_state":
	{
		"add": ["MotionComponent"]
	}
}
```
_or another **string**, providing an `import` path to the state definition:_
```json
"states":
{
	"my_state": "path/to/a_state"
}
```
<sup>This essentially provides a name/alias to the state indicated by the `import` path.</sup>

If the `states` field is an **array**, each element will be enumerated, where **string** values will be treated as state `import` paths, and **object** values will be treated as embedded state definitions. In the case of embedded object values, the object's `name` field may be used to explicitly define the state's name.

```json
"states":
[
	"path/to/my_state",
	
	{
		"name": "other_state_name",
		
		"add":
		{
			"NameComponent": "Some Name"
		}
	}
]
```

If the `states` field is a **string**, the value will be used as an `import` path to the desired definition.
```json
"states": "path/to/my_state"
```

If a state is imported via an _anonymous_ **string** value, the state's name may be deduced via the `import` path.

<sup>e.g. "path/to/my_state" will adopt the name `my_state`.</sup>

_Alternative keys allowed: `state`_

For more details on their inner workings, please view the [[dedicated article on states|States]].

## Threads

Archetypes provide optional support for [[threads|Threads]], which allow for logic to be tied to an instantiated entity.

Top-level threads begin execution immediately, although [[control-flow|Threads#control-flow]] is largely left up to the archetype's implementer. These threads are tied to the archetype itself and will not [[terminate|Threads#termination]] until either [[script|EntityScript]] execution completes, [[termination|Threads#termination]] is explicitly requested, or the originating entity is destroyed.

<sup>This means that if the entity's state changes, these _archetype threads_ **will not** automatically terminate.</sup>

Threads can be defined using the top-level `threads` field of the **archetype**. This field can be either an **array**, **string**, or **object**.

**_For details on how to declare and define threads, please view the [[dedicated article|Threads ‐ JSON Declaration Syntax]] on the subject._**

_Alternative keys allowed: `do`, `execute`_

## Children

**Children** are statically listed entities to be constructed alongside the entity utilizing the **archetype**.

For example, an entity (_factory_, composed of **archetypes**) could feature various components and logic used to implement a 'player' object's functionality, but not care about how that 'player' is represented in a scene.

This entity could remain relatively self-contained, by leveraging a **_child_** entity, whose purpose is to encapsulate the _visual representation_ of the 'player' object through use of a `ModelComponent` and `AnimationComponent`.</sup>

Children can be declared using the top-level `children` field of an **archetype**.

The `children` field can be either a **string** or an **array**.

_In the case of a **string**, the value is used as a path to a definition (**archetype**) to be used to instantiate a **child** entity:_
```json
"children": "path/to/my_child"
```

_If the `children` field is an **array**, each element acts as a path to a **child** entity, instantiated in order of appearance:_
```json
"children":
[
	"first_child",
	"second_child",
	"subdirectory/third_child"
]
```

If an entity has children, that entity will become _partially instantiated_ while its children are being created, only completing once every child is fully instantiated, recursively. For more details, please view the [instantiation](#partial-instantiation) section.

## Other Attributes

### Model
Archetypes have optional support for attaching 3D model data to an entity via the `model` field.

If specified, this field must contain a **string** value representing a path to the desired model data:
```json
"model": "path/to/my_model.xyz"
```

This _resource_ path is similar to _import_ paths as it takes into account the active directory of the archetype file.

For more details, please view the **[paths](#Paths)** section above.

### Default State
As noted in the [states](#States) section, the `default_state` field may be used to specify a **string** value containing the name of a state the entity will immediately activate upon creation:

```json
"default_state": "player_common"
```

If this field is absent, the entity will assume an _inactive_ state, awaiting activation from an external source.