# Enumeration.Case

An enumeration case.

``` swift
public struct Case: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: EnumDeclSyntax)
```

## init?(element:)

``` swift
private init?(element node: EnumCaseElementSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Enumeration.Case.cases(from:) instead") public init(_ node: EnumCaseDeclSyntax)
```

## Properties

## associatedValue

The associated values of the enumeration case, if any.

``` swift
let associatedValue: [Function.Parameter]?
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## name

The enumeration case name.

``` swift
let name: String
```

## description

``` swift
var description: String
```

## description

``` swift
var description: String
```

## keyword

The declaration keyword (`"case"`).

``` swift
let keyword: String
```

## rawValue

The raw value of the enumeration case, if any.

``` swift
let rawValue: String?
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## context

A dot-delimited (`.`) path used to qualify the enumeration case name
within the module scope of the declaration,
or `nil` if the containing enumeration isn't nested
(that is, declared at the top-level scope of a module).

``` swift
let context: String?
```

For example,
given the following declaration of case `C.c`
the `context` is `"A.B"`:

``` swift
enum A { enum B { enum C { case c } }
```

## Methods

## cases(from:)

Creates and returns enumeration cases from an enumeration case declaration.

``` swift
public static func cases(from node: EnumCaseDeclSyntax) -> [Enumeration.Case]
```
