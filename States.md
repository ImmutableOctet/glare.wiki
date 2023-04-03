# States

## Table of Contents
* [Summary](#Summary)
* [Thread Semantics](#Thread Semantics)
* [Rules & Triggers](#Rules--Triggers)

## Summary

A state is a configuration of an entity that can be activated on demand.

States can be thought of as a combination of **logic** <sup>(event-triggers, threads, etc.)</sup> and **data** <sup>(components, variables, etc.)</sup>.

States are inherently self-contained, although side effects from entering a state may be exposed by its implementation.

For example, a state can opt to change a component in such a way that the modifications are persistent between state changes. Likewise, states also have the ability to alter [[global variables|EntityScript#variables]] that in turn may impact the behavior of other states and routines. Developers utilizing states should take into consideration the possible side effects of a state before switching to it.

With that said, the concept behind a state is to be able to switch to it in order to **_conditionally change the behavior of an entity_**. This does have the implication that the state will behave consistently, although _this may not always be the case in practice_.

## Thread Semantics

Upon activation a state launches any top-level [[threads|Threads]] associated with it. These threads begin execution immediately, unless otherwise configured. Threads themselves may also spawn their own sub-threads. Sub-threads usually do not have a tie to their originating thread, but they are inherently tied to the **state** that spawned their originating thread. This means that in the case of sub-threads, unless they are [[detached|Threads#Detachment]], the lifetime of the thread is still tied to the **state** that spawned it, <u>_implicitly terminating if the entity's state changes_</u>.

## Rules & Triggers

...