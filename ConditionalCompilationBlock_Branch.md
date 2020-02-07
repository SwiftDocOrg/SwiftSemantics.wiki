# ConditionalCompilationBlock.Branch

A conditional compilation block branch.

``` swift
public enum Branch
```

## Inheritance

`Hashable`

## Enumeration Cases

## else

An `#else` branch.

``` swift
case else
```

## elseif

An `#elseif` branch.

``` swift
case elseif(: String)
```

## if

An `#if` branch.

``` swift
case if(: String)
```

## Initializers

## init(from:)

``` swift
public init(from decoder: Decoder) throws
```

## init?(keyword:condition:)

``` swift
init?(keyword: String, condition: String?)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: IfConfigDeclSyntax)
```

## init(\_:)

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node: IfConfigClauseSyntax)
```

## Properties

## condition

The branch condition, if any.

``` swift
var condition: String?
```

This value is present when `keyword` is equal to `"#if"` or `#elseif`
and `nil` when `keyword` is  equal to `"#else"`.

## keyword

The branch keyword, either `"#if"`, `"#elseif"`, or `"#else"`.

``` swift
var keyword: String
```

## Methods

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```
