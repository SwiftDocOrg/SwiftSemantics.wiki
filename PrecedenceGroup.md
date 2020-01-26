# PrecedenceGroup

An operator precedence group declaration.

``` swift
public struct PrecedenceGroup: Declaration, Hashable, Codable
```

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

## Nested Types

  - [PrecedenceGroup.Associativity](PrecedenceGroup_Associativity)
  - [PrecedenceGroup.Relation](PrecedenceGroup_Relation)

## Initializers

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: PrecedenceGroupDeclSyntax)
```

## Properties

## attributes

The declaration attributes.

``` swift
let attributes: [Attribute]
```

## modifiers

The declaration modifiers.

``` swift
let modifiers: [Modifier]
```

## keyword

The declaration keyword (`"precedencegroup"`)

``` swift
let keyword: String
```

## name

The precedence group name.

``` swift
let name: String
```

## assignment

Whether operators in the precedence group are folded into optional chains.

``` swift
let assignment: Bool?
```

For example,
if `assignment` is `true`,
the expression `entry?.count += 1`
has the effect of `entry?(.count += 1)`;
otherwise, the same expression is interpreted as `(entry?.count) += 1`
and fails to type-check.

## associativity

The associativity of operators in the precedence group.

``` swift
let associativity: Associativity?
```

## relations

The relation of operators to operators in other precedence groups.

``` swift
let relations: [Relation]
```
