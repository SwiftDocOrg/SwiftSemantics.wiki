# Variable.Accessor.Kind

The kind of accessor (`get` or `set`).

``` swift
public enum Kind
```

## Inheritance

`Codable`, `Hashable`, `String`

## Initializers

## init?(\_:)

``` swift
public init?(_ node: AccessorDeclSyntax)
```

## init?(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init?(_ node: PatternBindingSyntax)
```

## Properties

## kind

The kind of accessor.

``` swift
let kind: Kind?
```

## attributes

The accessor attributes.

``` swift
let attributes: [Attribute]
```

## modifier

The accessor modifiers.

``` swift
let modifier: Modifier?
```

## description

``` swift
var description: String
```

## Methods

## variables(from:)

Creates and returns variables from a variable declaration,
which may contain one or more pattern bindings,
such as `let x: Int = 1, y: Int = 2`.

``` swift
public static func variables(from node: VariableDeclSyntax) -> [Variable]
```

## accessors(from:)

``` swift
public static func accessors(from node: AccessorBlockSyntax?) -> [Variable.Accessor]
```
