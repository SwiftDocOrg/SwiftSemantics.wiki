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

## init?(element:)

``` swift
private init?(element node: EnumCaseElementSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: EnumDeclSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Enumeration.Case.cases(from:) instead") public init(_ node: EnumCaseDeclSyntax)
```

## Properties

## keyword

The enumeration declaration keyword (`enum`).

``` swift
let keyword: String
```

## context

A dot-delimited (`.`) path used to qualify the enumeration name
within the module scope of the declaration,
or `nil` if the enumeration isn't nested
(that is, declared at the top-level scope of a module).

``` swift
let context: String?
```

For example,
given the following declaration of an enumeration `C`,
the `context` is `"A.B"`:

``` swift
enum A { enum B { enum C {} }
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

## modifiers

The enumeration declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## description

``` swift
var description: String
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

## name

The name of the enumeration.

``` swift
let name: String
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

## Methods

## cases(from:)

Creates and returns enumeration cases from an enumeration case declaration.

``` swift
public static func cases(from node: EnumCaseDeclSyntax) -> [Enumeration.Case]
```
