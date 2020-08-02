# Extension

An extension declaration.

``` swift
public struct Extension:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ ExtensionDeclSyntax)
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

The declaration keyword (`"extension"`).

``` swift
let keyword:​ String
```

### `extendedType`

The name of the type extended by the extension.

``` swift
let extendedType:​ String
```

### `inheritance`

A list of protocol names inherited by the extended type.

``` swift
let inheritance:​ [String]
```

For example,
the following extension on structure `S`
has an `inheritance` of `["P", "Q"]`:​

``` swift
struct S {}
protocol P {}
protocol Q {}
extension S:​ P, Q {}
```

### `genericRequirements`

The generic parameter requirements for the declaration.

``` swift
let genericRequirements:​ [GenericRequirement]
```

For example,
the following conditional extension on structure S
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:​

``` swift
struct S<T> {}
extension S where T:​ Hashable {}
```

### `description`

``` swift
var description:​ String
```
