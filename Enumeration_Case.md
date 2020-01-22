# Enumeration.Case

An enumeration case.

```swift
public struct Case: Declaration, Hashable, Codable
```


---

## Inheritance

[`Declaration`](Declaration), `Hashable`, `Codable`, `CustomStringConvertible`

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
@available(swift, introduced: 0.0.1, deprecated: 0.0.1, message: "Use Enumeration.Case.cases(from:) instead") public init(_ node: EnumCaseDeclSyntax)
```


## Properties

### context

A dot-delimited (`.`) path used to qualify the enumeration case name
within the module scope of the declaration,
or `nil` if the containing enumeration isn't nested
(that is, declared at the top-level scope of a module).

```swift
let context: String?
```

For example,
given the following declaration of case `C.c`
the `context` is `"A.B"`:

``` swift
enum A { enum B { enum C { case c } }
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

The declaration keyword (`"case"`).

```swift
let keyword: String
```


### name

The enumeration case name.

```swift
let name: String
```


### associatedValue

The associated values of the enumeration case, if any.

```swift
let associatedValue: [Function.Parameter]?
```


### rawValue

The raw value of the enumeration case, if any.

```swift
let rawValue: String?
```


### description

```swift
var description: String
```


## Methods

### cases(from:)

Creates and returns enumeration cases from an enumeration case declaration.

```swift
public static func cases(from node: EnumCaseDeclSyntax) -> [Enumeration.Case]
```

