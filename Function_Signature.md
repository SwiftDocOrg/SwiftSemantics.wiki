# Function.Signature

A function signature.

``` swift
public struct Signature: Hashable, Codable
```

## Inheritance

`Codable`, `Hashable`

## Nested Types

[`Function.Signature.Parameter`](Function_Signature_Parameter)

## Properties

## throwsOrRethrowsKeyword

The `throws` or `rethrows` keyword, if any.

``` swift
let throwsOrRethrowsKeyword: String?
```

## input

The function inputs.

``` swift
let input: [Parameter]
```

## output

The function output, if any.

``` swift
let output: String?
```
