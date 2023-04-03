# Components

## Summary

A **component** is a (reflected) data type used to attach a particular property, behavior, or other attribute to an entity. Components commonly have the `Component` suffix, which under default configuration of the engine may be omitted by using `lower_snake_case` syntax. e.g. uses of `NameComponent` can be replaced with `name`, `CollisionComponent` with `collision`, etc.

Components can range from simplistic [POD](https://en.wikipedia.org/wiki/Passive_data_structure)-like data structures to fully featured classes, but are commonly kept as simple as possible to allow for ease-of-use in **composition**.

Components utilize the same general-purpose [[object construction rules|Object Construction: Rules and Syntax]] used throughout the engine.

## Component Types

### NameComponent

### CollisionComponent