# Variable.Accessor.Kind

The kind of accessor (`get` or `set`).

``` swift
public enum Kind
```

## Inheritance

`Codable`, `Hashable`, `String`

## Enumeration Cases

## get

A getter that returns a value.

``` swift
case get
```

## set

A setter that sets a value.

``` swift
case set
```

## Initializers

## init?(accessor:)

``` swift
private init?(accessor node: AccessorDeclSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Variable.variables(from:) instead") public init(_ node: VariableDeclSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Variable.Accessor.accessors(from:) instead") public init(_ node: AccessorDeclSyntax)
```

## init?(binding:)

``` swift
private init?(binding node: PatternBindingSyntax)
```

## Properties

## description

``` swift
var description: String
```

## attributes

The accessor attributes.

``` swift
let attributes: [Attribute]
```

## kind

The kind of accessor.

``` swift
let kind: Kind?
```

## modifier

The accessor modifiers.

``` swift
let modifier: Modifier?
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
