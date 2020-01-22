# Attribute.Argument

An attribute argument.

```swift
public struct Argument: Hashable, Codable
```

Certain attributes take one or more arguments,
each of which have a value and optional name.
For example,
the following attribute declaration has three arguments:

``` swift
@available(*, unavailable, message: "🚫")
```


---

## Inheritance

`Hashable`, `Codable`, `CustomStringConvertible`

---

## Properties

### name

The argument name, if any.

```swift
let name: String?
```


### value

The argument value.

```swift
let value: String
```


### description

```swift
var description: String
```

