# ConditionalCompilationBlock

A conditional compilation block declaration.

``` swift
public struct ConditionalCompilationBlock: Declaration, Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`, [`Declaration`](Declaration)

## Nested Types

[`ConditionalCompilationBlock.Branch`](ConditionalCompilationBlock_Branch)

## Initializers

## init(from:)

``` swift
public init(from decoder: Decoder) throws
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

## branches

The conditional compilation block branches.

``` swift
let branches: [Branch]
```

For example,
the following compilation block declaration has two branches:

``` swift
#if true
enum A {}
#else
enum B {}
#endif
```

The first branch has the keyword `#if` and condition `"true"`.
The second branch has the keyword `#else` and no condition.

## context

A dot-delimited (`.`) path describing the enclosing scope
of the conditional compilation block declaration,
or `nil` if the conditional compilation block isn't nested
(that is, declared at the top-level scope of a module).

``` swift
let context: String?
```

For example,
the following conditional compilation block declaration
has the context `"A.B"`:

``` swift
enum A {
   enum B {
       #if true
           enum C {}
       #endif
   }
}
```

## Methods

## encode(to:)

``` swift
public func encode(to encoder: Encoder) throws
```
