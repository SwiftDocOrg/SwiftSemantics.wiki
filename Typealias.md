# Typealias

A type alias declaration.

``` swift
public struct Typealias: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: TypealiasDeclSyntax)
```

## Properties

## genericParameters

The generic parameters for the declaration.

``` swift
let genericParameters: [GenericParameter]
```

For example,
the following typealias declaration
has a single generic parameter
whose `name` is `"T"` and `type` is `"Comparable"`:

``` swift
typealias SortableArray<T: Comparable> = Array<T>
```

## genericRequirements

The generic parameter requirements for the declaration.

``` swift
let genericRequirements: [GenericRequirement]
```

For example,
the following typealias declaration
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Numeric"`:

``` swift
typealias ArrayOfNumbers<T> = Array<T> where T: Numeric
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## initializedType

The initialized type, if any.

``` swift
let initializedType: String?
```

## description

``` swift
var description: String
```

## name

The type alias name.

``` swift
let name: String
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## context

``` swift
let context: String?
```

## keyword

The declaration keyword (`"typealias"`).

``` swift
let keyword: String
```
