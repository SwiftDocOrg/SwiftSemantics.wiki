# GenericRequirement.Relation

A relation between the two types identified
in the generic requirement.

``` swift
public enum Relation
```

For example,
the declaration `struct S<T: Equatable>`
has a single generic requirement
that the type identified by `"T"`
conforms to the type identified by `"Equatable"`.

## Inheritance

`Codable`, `Hashable`, `String`

## Properties

## leftTypeIdentifier

The identifier for the left-hand side type.

``` swift
let leftTypeIdentifier: String
```

## relation

The relation between the two identified types.

``` swift
let relation: Relation
```

## description

``` swift
var description: String
```

## rightTypeIdentifier

The identifier for the right-hand side type.

``` swift
let rightTypeIdentifier: String
```

## Methods

## genericRequirements(from:)

Creates and returns generic requirements initialized from a
generic requirement list syntax node.

``` swift
public static func genericRequirements(from node: GenericRequirementListSyntax?) -> [GenericRequirement]
```

### Parameters

  - from: The generic requirement list syntax node, or `nil`.

### Returns

An array of generic requirements, or `nil` if the node is `nil`.
