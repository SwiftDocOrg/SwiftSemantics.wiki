# Subscript

A subscript declaration.

```swift
public struct Subscript: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, `CustomStringConvertible`, [`ExpressibleBySyntax`](ExpressibleBySyntax)

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: SubscriptDeclSyntax)
```


## Properties

### context

A dot-delimited (`.`) path used to qualify the function name
within the module scope of the declaration,
or `nil` if the function isn't nested
(that is, declared at the top-level scope of a module).

```swift
let context: String?
```

For example,
given the following declaration of a subscript,
the `context` is `"A.B"`:

``` swift
enum A { struct B { subscript(index: Int) -> Int? { ... } } }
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

The declaration keyword (`"subscript"`).

```swift
let keyword: String
```


### indices

The subscript indices.

```swift
let indices: [Function.Parameter]
```


### genericParameters

The generic parameters for the declaration.

```swift
let genericParameters: [GenericParameter]
```

For example,
the following subscript declaration
has a single generic parameter
whose `name` is `"T"` and `type` is `"Equatable"`:

``` swift
subscript<T: Equatable>(value: T) {}
```


### genericRequirements

The generic parameter requirements for the declaration.

```swift
let genericRequirements: [GenericRequirement]
```

For example,
the following subscript declaration
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:

``` swift
subscript<T>(value: T) where T: Hashable {}
```


### returnType

The return type of the subscript.

```swift
let returnType: String
```


### accessors

The subscript getter and/or setter.

```swift
let accessors: [Variable.Accessor]
```


### description

```swift
var description: String
```

