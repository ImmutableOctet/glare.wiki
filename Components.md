# Components

## Summary

A **component** is a [data structure](https://en.wikipedia.org/wiki/Data_structure) used to attach a particular property, behavior, or other attribute to an entity. Components commonly have the `Component` suffix.

Under default configuration of the engine, many contexts allow for omission of the `Component` suffix by using `lower_snake_case` syntax. e.g. uses of `NameComponent` can be replaced with `name`, `CollisionComponent` with `collision`, etc.

Components can range from simplistic [POD](https://en.wikipedia.org/wiki/Passive_data_structure)-like data structures to fully featured classes, but are commonly kept as simple as possible for ease-of-use in **composition**.

## Component Types

### NameComponent

### CollisionComponent