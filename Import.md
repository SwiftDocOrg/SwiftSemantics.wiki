# Import

An import declaration.

``` swift
public struct Import: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: ImportDeclSyntax)
```

## Properties

## pathComponents

``` swift
let pathComponents: [String]
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## keyword

The import keyword (`"import"`).

``` swift
let keyword: String
```

## description

``` swift
var description: String
```

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## kind

``` swift
let kind: String?
```
