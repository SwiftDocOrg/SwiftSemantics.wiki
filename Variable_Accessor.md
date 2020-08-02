# Variable.Accessor

A computed variable or computed property accessor.

``` swift
public struct Accessor:​ Hashable, Codable
```

## Inheritance

`Codable`, [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init?(_:​)`

``` swift
public init?(_ node:​ AccessorDeclSyntax)
```

## Properties

### `attributes`

The accessor attributes.

``` swift
let attributes:​ [Attribute]
```

### `modifier`

The accessor modifiers.

``` swift
let modifier:​ Modifier?
```

### `kind`

The kind of accessor.

``` swift
let kind:​ Kind?
```

## Methods

### `accessors(from:​)`

``` swift
public static func accessors(from node:​ AccessorBlockSyntax?) -> [Variable.Accessor]
```
