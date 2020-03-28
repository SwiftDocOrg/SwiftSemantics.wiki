# Variable

A declaration for a property or a top-level variable or constant.

``` swift
public struct Variable: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Nested Types

[`Variable.Accessor`](Variable_Accessor)

## Initializers

## init?(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init?(_ node: PatternBindingSyntax)
```

## init?(\_:)

``` swift
public init?(_ node: AccessorDeclSyntax)
```

## Properties

## description

``` swift
var description: String
```

## initializedValue

The initialized value for the declaration, if any.

``` swift
let initializedValue: String?
```

## typeAnnotation

The type annotation for the declaration, if any.

``` swift
let typeAnnotation: String?
```

## accessors

The variable or property accessors.

``` swift
let accessors: [Accessor]
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## name

The name of the property or top-level variable or constant.

``` swift
let name: String
```

## keyword

The declaration keyword (`"let"` or `"var"`).

``` swift
let keyword: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## Methods

## accessors(from:)

``` swift
public static func accessors(from node: AccessorBlockSyntax?) -> [Variable.Accessor]
```

## variables(from:)

Creates and returns variables from a variable declaration,
which may contain one or more pattern bindings,
such as `let x: Int = 1, y: Int = 2`.

``` swift
public static func variables(from node: VariableDeclSyntax) -> [Variable]
```
