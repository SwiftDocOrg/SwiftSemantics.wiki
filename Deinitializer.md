# Deinitializer

A class deinitializer declaration.

``` swift
public struct Deinitializer:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ DeinitializerDeclSyntax)
```

## Properties

### `attributes`

The declaration attributes.

``` swift
let attributes:​ [Attribute]
```

### `modifiers`

The declaration modifiers.

``` swift
let modifiers:​ [Modifier]
```

### `keyword`

The declaration keyword (`"deinit"`).

``` swift
let keyword:​ String
```
