# PrecedenceGroup.Associativity.Relation

The relation of operators to operators in other precedence groups,
which determines the order in which
operators of different precedence groups are evaluated
in absence of parentheses.

``` swift
public enum Relation
```

Consider the expression `a ⧓ b ⧗ c`.
If the `⧓` operator has a *higher* precedence than `⧗`,
then the expression is interpreted as `(a ⧓ b) ⧗ c`.
If the `⧓` operator has a *lower* precedence than `⧗`,
then the expression is interpreted as `a ⧓ (b ⧗ c)`.

For example,
Swift mathematical operators have the same inherent precedence
as their corresponding arithmetic operations,
such that `1 + 2 * 3` evaluates to `7` (`1 + (2 * 3)`)
rather than `9` (`(1 + 2) * 3`).

## Inheritance

`Hashable`

## Nested Types

[`PrecedenceGroup.Associativity.Relation.PrecedenceGroup.Relation.PrecedenceGroup.Relation.CodingKeys`](PrecedenceGroup_Associativity_Relation_PrecedenceGroup_Relation_PrecedenceGroup_Relation_CodingKeys)

## Enumeration Cases

## lowerThan

The precedence group has *lower* precedence than
the associated group names.

``` swift
case lowerThan(: [String])
```

## higherThan

The precedence group has *higher* precedence than
the associated group names.

``` swift
case higherThan(: [String])
```

## Properties

## relations

The relation of operators to operators in other precedence groups.

``` swift
let relations: [Relation]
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

## name

The precedence group name.

``` swift
let name: String
```

## associativity

The associativity of operators in the precedence group.

``` swift
let associativity: Associativity?
```

## keyword

The declaration keyword (`"precedencegroup"`)

``` swift
let keyword: String
```

## Methods

## \<(lhs:rhs:)

``` swift
public static func <(lhs: PrecedenceGroup.Relation, rhs: PrecedenceGroup.Relation) -> Bool
```
