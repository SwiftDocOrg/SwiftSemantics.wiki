# Operator.Kind

The kind of operator (prefix, infix, or postfix).

``` swift
public enum Kind
```

## Inheritance

`Codable`, `Hashable`, `String`

## Enumeration Cases

### `prefix`

A unary operator that comes before its operand.

``` swift
case prefix
```

### `infix`

An binary operator that comes between its operands.

``` swift
case infix
```

### `postfix`

A unary operator that comes after its operand.

``` swift
case postfix
```
