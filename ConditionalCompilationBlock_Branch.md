# ConditionalCompilationBlock.Branch

A conditional compilation block branch.

``` swift
public enum Branch
```

## Inheritance

`Codable`, [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ IfConfigClauseSyntax)
```

### `init(from:​)`

``` swift
public init(from decoder:​ Decoder) throws
```

## Enumeration Cases

### `` `if` ``

An `#if` branch.

``` swift
case `if`(:​ String)
```

### `` `elseif` ``

An `#elseif` branch.

``` swift
case `elseif`(:​ String)
```

### `` `else` ``

An `#else` branch.

``` swift
case `else`
```

## Properties

### `keyword`

The branch keyword, either `"#if"`, `"#elseif"`, or `"#else"`.

``` swift
var keyword:​ String
```

### `condition`

The branch condition, if any.

``` swift
var condition:​ String?
```

This value is present when `keyword` is equal to `"#if"` or `#elseif`
and `nil` when `keyword` is  equal to `"#else"`.

## Methods

### `encode(to:​)`

``` swift
public func encode(to encoder:​ Encoder) throws
```
