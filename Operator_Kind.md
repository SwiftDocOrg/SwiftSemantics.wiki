# Operator.Kind

The kind of operator (prefix, infix, or postfix).

``` swift
public enum Kind
```

## Inheritance

`Codable`, `Hashable`, `String`

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: OperatorDeclSyntax)
```

## Properties

## name

The operator name.

``` swift
let name: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## kind

The kind of operator (prefix, infix, or postfix).

``` swift
var kind: Kind
```

## keyword

The declaration keyword (`"operator"`).

``` swift
let keyword: String
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```
