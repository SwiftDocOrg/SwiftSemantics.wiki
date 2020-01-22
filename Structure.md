# Structure

A structure declaration.

```swift
public struct Structure: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, `CustomStringConvertible`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: StructDeclSyntax)
```


## Properties

### context

```swift
let context: String?
```


### attributes

The declaration attributes.

```swift
let attributes: [Attribute]
```


### modifiers

The declaration modifiers.

```swift
let modifiers: [Modifier]
```


### keyword

The declaration keyword (`"struct"`).

```swift
let keyword: String
```


### name

The structure name.

```swift
let name: String
```


### inheritance

A list of adopted protocols.

```swift
let inheritance: [String]
```

For example,
given the following declarations,
the `inheritance` of structure `S` is `["P", "Q"]`:

``` swift
protocol P {}
protocol Q {}
struct S {}
```


### genericParameters

The generic parameters for the declaration.

```swift
let genericParameters: [GenericParameter]
```

For example,
the following declaration of structure `S`
has a single generic parameter
whose `name` is `"T"` and `type` is `"Equatable"`:

``` swift
struct S<T: Equatable> {}
```


### genericRequirements

The generic parameter requirements for the declaration.

```swift
let genericRequirements: [GenericRequirement]
```

For example,
the following declaration of structure `S`
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:

``` swift
struct S<T> where T: Hashable {}
```


### description

```swift
var description: String
```

