# Operator.Kind

The kind of operator (prefix, infix, or postfix).

``` swift
public enum Kind
```

## Inheritance

`Codable`, `Hashable`, `String`

## Enumeration Cases

## postfix

A unary operator that comes after its operand.

``` swift
case postfix
```

## prefix

A unary operator that comes before its operand.

``` swift
case prefix
```

## infix

An binary operator that comes between its operands.

``` swift
case infix
```

## Initializers

## init?(\_:)

``` swift
init?(_ modifiers: [Modifier])
```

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

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## context

``` swift
let context: String?
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## keyword

The declaration keyword (`"operator"`).

``` swift
let keyword: String
```

## kind

The kind of operator (prefix, infix, or postfix).

``` swift
var kind: Kind
```

## Methods

## isValidIdentifier(\_:)

``` swift
static func isValidIdentifier(_ string: String) -> Bool
```
