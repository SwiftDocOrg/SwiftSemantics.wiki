# Enumeration

An enumeration declaration.

``` swift
public struct Enumeration: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Nested Types

[`Enumeration.Case`](Enumeration_Case)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: EnumDeclSyntax)
```

## init?(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init?(_ node: EnumCaseElementSyntax)
```

## Properties

## name

The name of the enumeration.

``` swift
let name: String
```

## keyword

The enumeration declaration keyword (`enum`).

``` swift
let keyword: String
```

## modifiers

The enumeration declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## genericRequirements

The generic parameter requirements for the declaration.

``` swift
let genericRequirements: [GenericRequirement]
```

For example,
the following declaration of enumeration `E`
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:

``` swift
enum E<T> where T: Hashable {}
```

## description

``` swift
var description: String
```

## genericParameters

The generic parameters for the declaration.

``` swift
let genericParameters: [GenericParameter]
```

For example,
the following declaration of enumeration `E`
has a single generic parameter
whose `name` is `"T"` and `type` is `"Equatable"`:

``` swift
enum E<T: Equatable> {}
```

## attributes

The enumeration declaration attributes.

``` swift
let attributes: [Attribute]
```

## inheritance

A list of inherited type names.

``` swift
let inheritance: [String]
```

If the enumeration is raw representable,
the first element is the raw value type.
Any other elements are names of protocols.

For example,
given the following declarations,
the `inheritance` of enumeration `E` is `["Int", "P"]`:

``` swift
protocol P {}
enum E: Int, P {}
```

## description

``` swift
var description: String
```

## Methods

## cases(from:)

Creates and returns enumeration cases from an enumeration case declaration.

``` swift
public static func cases(from node: EnumCaseDeclSyntax) -> [Enumeration.Case]
```
