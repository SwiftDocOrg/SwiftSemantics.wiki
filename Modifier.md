# Modifier

A declaration modifier.

```swift
public struct Modifier: Hashable, Codable
```

A declaration may have one or more modifiers to
specify access control (`private` / `public` / etc.),
declare a type member (`class` / `static`),
or designate its mutability (`nonmutating`).
A declaration modifier may specify an additional detail
within enclosing parentheses (`()`)
following its name.

For example,
the following property declaration has two modifiers:

``` swift
public private(set) var title: String
```


---

## Inheritance

`Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax), `CustomStringConvertible`

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: DeclModifierSyntax)
```


## Properties

### name

The declaration modifier name.

```swift
let name: String
```


### detail

The modifier detail, if any.

```swift
let detail: String?
```


### description

```swift
var description: String
```

