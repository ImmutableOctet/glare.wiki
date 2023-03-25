# Hashing and Identifiers

Hashing of strings and identifiers is currently performed using EnTT's `entt::hashed_string` type, and is represented as a 32-bit integer value. Limitations and possible conflicts are considered manageable within localized usage, but may produce conflicts between domains.

i.e. Types generally won't conflict due to a limited set of inputs, but there's no guarantee a type ID and a member ID won't overlap.

Type identifiers are meant to be globally queryable, with the [underlying 'meta context'](https://github.com/skypjack/entt/blob/master/docs/md/meta.md#meta-context) being automatically synchronized between loaded modules at runtime.