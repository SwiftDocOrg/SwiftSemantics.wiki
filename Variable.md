# Variable

A declaration for a property or a top-level variable or constant.

``` swift
public struct Variable:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init?(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init?(_ node:​ PatternBindingSyntax)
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

The declaration keyword (`"let"` or `"var"`).

``` swift
let keyword:​ String
```

### `name`

The name of the property or top-level variable or constant.

``` swift
let name:​ String
```

### `typeAnnotation`

The type annotation for the declaration, if any.

``` swift
let typeAnnotation:​ String?
```

### `initializedValue`

The initialized value for the declaration, if any.

``` swift
let initializedValue:​ String?
```

### `accessors`

The variable or property accessors.

``` swift
let accessors:​ [Accessor]
```

### `description`

``` swift
var description:​ String
```

## Methods

### `variables(from:​)`

Creates and returns variables from a variable declaration,
which may contain one or more pattern bindings,
such as `let x:​ Int = 1, y:​ Int = 2`.

``` swift
public static func variables(from node:​ VariableDeclSyntax) -> [Variable]
```
