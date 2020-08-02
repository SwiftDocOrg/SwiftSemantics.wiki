# Typealias

A type alias declaration.

``` swift
public struct Typealias:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ TypealiasDeclSyntax)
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

The declaration keyword (`"typealias"`).

``` swift
let keyword:​ String
```

### `name`

The type alias name.

``` swift
let name:​ String
```

### `initializedType`

The initialized type, if any.

``` swift
let initializedType:​ String?
```

### `genericParameters`

The generic parameters for the declaration.

``` swift
let genericParameters:​ [GenericParameter]
```

For example,
the following typealias declaration
has a single generic parameter
whose `name` is `"T"` and `type` is `"Comparable"`:​

``` swift
typealias SortableArray<T:​ Comparable> = Array<T>
```

### `genericRequirements`

The generic parameter requirements for the declaration.

``` swift
let genericRequirements:​ [GenericRequirement]
```

For example,
the following typealias declaration
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Numeric"`:​

``` swift
typealias ArrayOfNumbers<T> = Array<T> where T:​ Numeric
```

### `description`

``` swift
var description:​ String
```
