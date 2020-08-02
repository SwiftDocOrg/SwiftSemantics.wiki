# Class

A class declaration.

``` swift
public struct Class:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `CustomStringConvertible`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ ClassDeclSyntax)
```

## Properties

### `attributes`

The declaration attributes.

``` swift
let attributes:​ [Attribute]
```

### `modifiers`

The declaration modifiers.

``` swift
let modifiers:​ [Modifier]
```

### `keyword`

The declaration keyword (`"class"`).

``` swift
let keyword:​ String
```

### `name`

The class name.

``` swift
let name:​ String
```

### `inheritance`

A list of inherited type names.

``` swift
let inheritance:​ [String]
```

If the class is a subclass,
the first element is the superclass.
Any other elements are names of protocols.

For example,
given the following declarations,
the `inheritance` of class `C` is `["B", "P"]`:​

``` swift
protocol P {}
class A {}
class B:​ A {}
class C:​ B, P {}
```

### `genericParameters`

The generic parameters for the declaration.

``` swift
let genericParameters:​ [GenericParameter]
```

For example,
the following declaration of class `C`
has a single generic parameter
whose `name` is `"T"` and `type` is `"Equatable"`:​

``` swift
class C<T:​ Equatable> {}
```

### `genericRequirements`

The generic parameter requirements for the declaration.

``` swift
let genericRequirements:​ [GenericRequirement]
```

For example,
the following declaration of class `C`
has a single requirement
that its generic parameter identified as `"T"`
conforms to the type identified as `"Hahable"`:​

``` swift
class C<T> where T:​ Hashable {}
```

### `description`

``` swift
var description:​ String
```
