# States

## Table of Contents
* [Summary](#Summary)
* [Imports](#Imports)
* [Merge Operations](#Merge-Operations)
* [Threads](#Threads)
* [Delayed Activation](#Delayed-Activation)
* [Rules & Triggers](#Rules--Triggers)
* [Component Manipulation](#Component-Manipulation)

## Summary

A state is a configuration of an entity that can be activated on demand.

States can be thought of as a combination of **logic** <sup>(event-triggers, threads)</sup> and **data** <sup>(components, variables)</sup>.

States are inherently self-contained, although side effects from entering a state may be exposed by its implementation.

For example, a state can opt to change a component in such a way that the modifications are persistent [between state changes](#Modify). Likewise, states also have the ability to alter [[global variables|EntityScript#variables]] that in turn may impact the behavior of other states and routines. Developers utilizing states should take into consideration the possible side effects of a state before switching to it.

With that said, the concept behind a state is to be able to switch to it in order to **_conditionally change the behavior of an entity_**. This does have the implication that the state will behave consistently, although _this may not always be the case in practice_.

## Imports

Imports allow for states to _transitively_ include other states into the final entity. These imported states are commonly referred to as 'sub-states', and may be seen as sub-operations to be performed under specific conditions.

An import declaration may be performed using the top-level `import` field. This field behaves identically to an **archetype**'s `states` field.

**For details on how to declare imports, [[click here|Archetypes#states]].**

_Alternative keys allowed: `imports`, `state`, `states`_

## Merge Operations

A **merge** operation is a means of combining two or more **states** into one. This is similar to how archetypes are _composed_, as it allows for states themselves to be split into _composite_ elements, giving greater flexibility in construction.

A merge operation can be performed using the state's top-level `merge` field.

The `merge` field can be either a **string**, **object**, or **array** value.

_In the case of a **string**, the value is used as a path to the state with which to merge:_
```json
"merge": "path/to/composite_state"
```

_In the case of an **object**, the contents will be used in-line as the merging state:_
```json
"merge":
{
	"rules":
	{
		"OnButtonPressed|Button::Jump":
		"print": ["Jump button pressed"]
	}
}
```

_In the case of an **array**, the contents will be enumerated, merging each **string** or **object** element accordingly:_
```json
"merge":
[
	"path/to/some_state",
	"path/to/some_other_state",
	
	{
		"delay": 3.5
	}
]
```

<sup>**Merge operations** differ from state **[imports](#Imports)**, by allowing the combination of multiple state definitions into one activatable state.</sup>

_Alternative keys allowed: `merge_state`, `merge_states`, `using`_

## Threads

Upon activation a state launches any top-level [[threads|Threads]] associated with it. These threads begin execution immediately, unless otherwise configured. Threads themselves may also spawn their own sub-threads.

Sub-threads usually do not have a tie to their originating thread, but they are inherently tied to the **state** that spawned their originating thread. This means that in the case of sub-threads, unless they are [[detached|Threads#Detachment]], the lifetime of the thread is still tied to the **state** that spawned it, **_implicitly terminating if the entity's state changes_**.

Threads can be defined using the top-level `threads` field of the **state**. This field can be either an **array**, **string**, or **object**.

**_For details on how to declare and define threads, please view the [[dedicated article|Threads: JSON Declaration Syntax]] on the subject._**

_Alternative keys allowed: `do`, `execute`_

## Delayed Activation

States allow for delayed activation through the top-level `delay` field. If specified, all non-critical operations that would take place on state-change will be delayed.

```json
"delay": 10
```
<sup>Delays completion of a transition to this state for 10 seconds.</sup>

_Alternative keys allowed: `timer`, `wait`_

## Rules & Triggers

...

## Component Manipulation

States provide several features that allow the developer to manipulate an entity's state through the configuration of its components.

### Modify

Mutates an entity in a way that persists indefinitely, regardless of the active state.

This feature can be invoked using the state's top-level `modify` field, which uses [[standard component syntax|Archetypes#components]] for modification:
```json
"modify":
{
	"NameComponent": "New Entity Name"
}
```

<sup>Modifies components without guaranteeing preservation of previous member-values.</sup>

Please take note that since this is a component mutation, any _unmodified_ data members are _left as-is_.

In the above example, this doesn't mean much, since we're updating the whole `NameComponent`, but if we were to modify a _specific member_ of a component, like so:
```json
"modify":
{
	"ModelComponent":
	{
		"casts_shadow": false
	}
}
```

...then no other field would be affected.

As noted above, these changes will persist, even after the state's lifetime.

_Alternative keys allowed: `persist`, `share`, `shared`, `=`_

### Local

Defines **local** component instances to be encapsulated by the **state**.

This feature allows a state to own a completely isolated version of a component, whose lifetime is linked with the current activation of the state. The benefit of this is that any existing components are stored while the state is active, meaning all changes to these isolated instances are effectively temporary, decaying with the state they originated from.

This feature can be invoked using the state's top-level `local` field, which uses [[standard component syntax|Archetypes#components]] for initialization:
```json
"local":
{
	"NameComponent": "Local Instance of NameComponent"
}
```
```json
"local": ["VelocityComponent"]
```

_Alternative keys allowed: `local_storage`, `isolate`, `isolated`_

### Copy

Creates an isolated, state-local **copy** of one or more components. This functions similarly to **[local](#Local)** in that the component instances created are completely isolated from the components the entity had prior to state activation.

The main benefit of **copy** over **local** is that **copy** allows the developer to adopt a snapshot of a component at the point of state activation, rather than supplying completely new values.

<sup>_Copy operations happen **repeatedly**, on each activation of the state._</sup>

This feature can be invoked using the state's top-level `copy` field, which uses [[standard component syntax|Archetypes#components]] for _modification_:
```json
"copy": ["VelocityComponent"]
```
```json
"copy":
{
	"PointLightComponent":
	{
		"linear": "0.005"
	}
}
```

_Alternative keys allowed: `local_copy`_

### Clone

Creates a divergent (persistently stored) copy of one or more components at the time of _first state activation_.

A cloned component has similar properties to **local** and **copy** in that its existence is contained within the state that created it. The way in which **clone** differs, however, is that a clone is created the first time a state is activated, tying its lifetime not to a _particular_ activation of a state, but rather _all activations_ of that state for that entity. This in turn turns a component into a semi-permanent store of data that can be referenced across state activations.

<sup>**Local** components have similar isolative properties, but may include modifications that overwrite existing component-state.</sup>

This feature can be invoked using the state's top-level `clone` field, which uses [[standard component syntax|Archetypes#components]] for _modification_:
```json
"clone":
{
	"TransformComponent": {},
	
	"CameraComponent":
	{
		"far_plane": 400
	}
}
```
```json
"clone": ["AnimationComponent"]
```

_Alternative keys allowed: `init_copy`, `local_modify`, `copy_once`_

### Add

**Adds** one or more components to an entity for the duration of the state. The added components are **implicitly removed** upon state-change.

<sup>NOTE: If the entity had these components _prior_ to this **add** operation, the components will **still be implicitly removed** upon state-change.</sup>

This feature can be invoked using the state's top-level `add` field, which uses [[standard component syntax|Archetypes#components]] for modification:
```json
"add": "GravityComponent"
```
```json
"add":
{
	"GravityComponent":
	{
		"intensity": 0.25
	}
}
```

Please note that since this is a component mutation, any _unmodified_ data members are left **as-is**.

This means that in the case of an existing `GravityComponent`, such as in the first example, no modification will take place. However, the _decaying_ behavior of `add` **does** take place, meaning that even though we didn't modify the members of `GravityComponent`, it will still be removed at the end of the state's lifetime.

Additionally, if `GravityComponent` did not previously exist in these examples, it would be (default) initialized, then modified if applicable.

_Alternative keys allowed: `+`_

### Remove

**Removes** a component from an entity during the activation of the state. The removed component **will not** be implicitly restored upon state-change. For _temporary removal_ of a component, see **[exclude](#Exclude)**.

This feature can be invoked using the state's top-level `remove` field. Unlike `add`, this does not take advantage of standard component syntax, instead opting for component names as input.

_These component names can be provided either as a **string**:_
```json
"remove": "ModelComponent"
```

_...or as an **array** of strings:_
```json
"remove": ["ModelComponent", "GravityComponent"]
```

As noted above, the removed components are **dropped completely**, regardless of any further transitions to another state.

_Alternative keys allowed: `-`_

### Include

Captures a component, tying its lifetime with subsequent activations of the state.

An **include** operation works opposite to an **[exclude](#Exclude)** operation, in that rather than _freezing_ a component while the state is active, an **include** operation captures a component instance, effectively **transferring its ownership to the _state_**.

<sup>_Capture happens once, during the initial activation of the state._</sup>

While the _included_ component is in use, any prior component instance is stored, similar to an **[exclude](#Exclude)** operation.

Please take note that since the nature of **include** is to capture an instance of a component, **the entity may be left without the (now captured) component if the state is no longer active**.

This feature can be invoked using the state's top-level `include` field.

Similar to `exclude`, this does not take advantage of standard component syntax, as no modification is performed. Instead, a list of component names is expected as input.

_These component names can be provided either as a **string**:_
```json
"include": "NameComponent"
```

_...or as an **array** of strings:_
```json
"include": ["NameComponent", "AnimationComponent"]
```

_Alternative keys allowed: `store`, `storage`, `temp`, `temporary`, `#`_

### Exclude

Similar to **[remove](#Remove)**, **exclude** allows for components to be _deactivated_ during the lifetime of a **state**.

The way in which **exclude** differs however, is that rather than outright _detaching_ the component, **exclude** essentially freezes the existing component instance in a temporary store while the **state** is active, **reinstating the component once the state deactivates**.


This feature can be invoked using the state's top-level `exclude` field.

Similar to `remove`, this does not take advantage of standard component syntax, as no modification is performed. Instead, a list of component names is expected as input.

_These component names can be provided either as a **string**:_
```json
"exclude": "GravityComponent"
```

_...or as an **array** of strings:_
```json
"exclude": ["GravityComponent", "VelocityComponent"]
```

_Alternative keys allowed: `frozen`, `freeze`, `%`, `^`_