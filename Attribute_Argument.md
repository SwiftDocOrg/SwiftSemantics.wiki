# Attribute.Argument

An attribute argument.

``` swift
public struct Argument:​ Hashable, Codable
```

Certain attributes take one or more arguments,
each of which have a value and optional name.
For example,
the following attribute declaration has three arguments:​

``` swift
@available(*, unavailable, message:​ "🚫")
```

  - The first argument is unnamed and has the value `"*"`

  - The second argument is unnamed and has the value `"unavailable"`

  - The third argument has the name "`renamed`" and the value `"🚫"`

## Inheritance

`Codable`, `CustomStringConvertible`, `Hashable`

## Properties

### `name`

The argument name, if any.

``` swift
let name:​ String?
```

### `value`

The argument value.

``` swift
let value:​ String
```

### `description`

``` swift
var description:​ String
```
