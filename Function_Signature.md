# Function.Signature

A function signature.

```swift
public struct Signature: Hashable, Codable
```


---

## Inheritance

`Hashable`, `Codable`, [`ExpressibleBySyntax`](ExpressibleBySyntax), `CustomStringConvertible`

---

## Initializers

### init(_:)

Creates an instance initialized with the given syntax node.

```swift
public init(_ node: FunctionSignatureSyntax)
```


## Properties

### input

The function inputs.

```swift
let input: [Parameter]
```


### output

The function output, if any.

```swift
let output: String?
```


### throwsOrRethrowsKeyword

The `throws` or `rethrows` keyword, if any.

```swift
let throwsOrRethrowsKeyword: String?
```


### description

```swift
var description: String
```

