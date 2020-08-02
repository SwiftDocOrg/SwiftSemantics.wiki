# AssociatedType

An associated type declaration.

``` swift
public struct AssociatedType:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ AssociatedtypeDeclSyntax)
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

The declaration keyword (`"associatedtype"`).

``` swift
let keyword:​ String
```

### `name`

The associated type name.

``` swift
let name:​ String
```

### `description`

``` swift
var description:​ String
```
