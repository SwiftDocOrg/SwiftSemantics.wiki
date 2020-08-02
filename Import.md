# Import

An import declaration.

``` swift
public struct Import:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ ImportDeclSyntax)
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

The import keyword (`"import"`).

``` swift
let keyword:​ String
```

### `kind`

``` swift
let kind:​ String?
```

### `pathComponents`

``` swift
let pathComponents:​ [String]
```

### `description`

``` swift
var description:​ String
```
