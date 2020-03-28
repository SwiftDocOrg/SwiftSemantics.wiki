# Enumeration.Case

An enumeration case.

``` swift
public struct Case: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init?(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init?(_ node: EnumCaseElementSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: EnumDeclSyntax)
```

## Properties

## description

``` swift
var description: String
```

## description

``` swift
var description: String
```

## rawValue

The raw value of the enumeration case, if any.

``` swift
let rawValue: String?
```

## associatedValue

The associated values of the enumeration case, if any.

``` swift
let associatedValue: [Function.Parameter]?
```

## name

The enumeration case name.

``` swift
let name: String
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## keyword

The declaration keyword (`"case"`).

``` swift
let keyword: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## Methods

## cases(from:)

Creates and returns enumeration cases from an enumeration case declaration.

``` swift
public static func cases(from node: EnumCaseDeclSyntax) -> [Enumeration.Case]
```
