# ConditionalCompilationBlock

A conditional compilation block declaration.

``` swift
public struct ConditionalCompilationBlock:​ Declaration, Hashable, Codable
```

## Inheritance

`Codable`, [`Declaration`](./Declaration), [`ExpressibleBySyntax`](./ExpressibleBySyntax), `Hashable`

## Initializers

### `init(_:​)`

Creates an instance initialized with the given syntax node.

``` swift
public init(_ node:​ IfConfigDeclSyntax)
```

## Properties

### `branches`

The conditional compilation block branches.

``` swift
let branches:​ [Branch]
```

For example,
the following compilation block declaration has two branches:​

``` swift
#if true
enum A {}
#else
enum B {}
#endif
```

The first branch has the keyword `#if` and condition `"true"`.
The second branch has the keyword `#else` and no condition.
