# Archetypes

## Table of Contents

* [import](#import)

## Summary

Archetypes provide a means of describing an entity's structural blueprint through [composition](https://en.wikipedia.org/wiki/Composition_over_inheritance).

That is,
* what components the entity has,
* what states it can enter,
* what children it has,
* what logic runs concurrently with that entity,
* etc.

### import
Imports allow the user to specify the name of another **archetype** to be merged in-place into the current entity, allowing for straight-forward composition.

```
"import": "some_archetype_name"
```