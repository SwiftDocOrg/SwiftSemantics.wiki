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

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Variable.Accessor.accessors(from:) instead") public init(_ node: AccessorDeclSyntax)
```

## init?(accessor:)

``` swift
private init?(accessor node: AccessorDeclSyntax)
```

## init?(binding:)

``` swift
private init?(binding node: PatternBindingSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Variable.variables(from:) instead") public init(_ node: VariableDeclSyntax)
```

## Properties

## accessors

The variable or property accessors.

``` swift
let accessors: [Accessor]
```

## keyword

The declaration keyword (`"let"` or `"var"`).

``` swift
let keyword: String
```

## initializedValue

The initialized value for the declaration, if any.

``` swift
let initializedValue: String?
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## name

The name of the property or top-level variable or constant.

``` swift
let name: String
```

## description

``` swift
var description: String
```

## typeAnnotation

The type annotation for the declaration, if any.

``` swift
let typeAnnotation: String?
```

## context

``` swift
let context: String?
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## Methods

## accessors(from:)

``` swift
public static func accessors(from node: AccessorBlockSyntax?) -> [Variable.Accessor]
```

## variables(from:)

``` swift
public static func variables(from node: VariableDeclSyntax) -> [Variable]
```
