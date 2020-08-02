# GenericParameter

A generic parameter.

``` swift
public struct GenericParameter:​ Hashable, Codable
```

A generic type or function declaration includes a generic parameter clause,
consisting of one or more generic parameters enclosed by angle brackets (`<>`).
Each generic parameter has a name,
and may also specify a type constraint.
For example,
the following structure declaration has two generic parameters:​

``` swift
struct S<T, U:​ Equatable>
```

  - The first generic parameter is named `"T"`
    and has no type constraint.

  - The second generic parameter is named `"U"`
    and a type constraint on `"Equatable"`.

## Inheritance

`Codable`, `CustomStringConvertible`, [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ GenericParameterSyntax)
```

## Properties

### `attributes`

The generic parameter attributes.

``` swift
let attributes:​ [Attribute]
```

### `name`

The generic parameter name.

``` swift
let name:​ String
```

### `type`

The generic parameter type, if any.

``` swift
let type:​ String?
```

### `description`

``` swift
var description:​ String
```
