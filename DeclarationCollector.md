# DeclarationCollector

A Swift syntax visitor that collects declarations.

``` swift
open class DeclarationCollector:​ SyntaxVisitor
```

Create an instance of `DeclarationCollector`
and pass it by reference when walking an AST created by `SyntaxParser`
to collect any visited declarations:​

``` swift
import SwiftSyntax
import SwiftSemantics

let source = #"enum E {}"#

var collector = DeclarationCollector()
let tree = try SyntaxParser.parse(source:​ source)
tree.walk(&collector)

collector.enumerations.first?.name // "E"
```

## Inheritance

`SyntaxVisitor`

## Initializers

### `init()`

Creates a new declaration collector.

``` swift
public override init()
```

## Properties

### `associatedTypes`

The collected associated type declarations.

``` swift
var associatedTypes:​ [AssociatedType] = []
```

### `classes`

The collected class declarations.

``` swift
var classes:​ [Class] = []
```

### `conditionalCompilationBlocks`

The collected conditional compilation block declarations.

``` swift
var conditionalCompilationBlocks:​ [ConditionalCompilationBlock] = []
```

### `deinitializers`

The collected deinitializer declarations.

``` swift
var deinitializers:​ [Deinitializer] = []
```

### `enumerations`

The collected enumeration declarations.

``` swift
var enumerations:​ [Enumeration] = []
```

### `enumerationCases`

The collected enumeration case declarations.

``` swift
var enumerationCases:​ [Enumeration.Case] = []
```

### `extensions`

The collected extension declarations.

``` swift
var extensions:​ [Extension] = []
```

### `functions`

The collected function declarations.

``` swift
var functions:​ [Function] = []
```

### `imports`

The collected import declarations.

``` swift
var imports:​ [Import] = []
```

### `initializers`

The collected initializer declarations.

``` swift
var initializers:​ [Initializer] = []
```

### `operators`

The collected operator declarations.

``` swift
var operators:​ [Operator] = []
```

### `precedenceGroups`

The collected precedence group declarations.

``` swift
var precedenceGroups:​ [PrecedenceGroup] = []
```

### `protocols`

The collected protocol declarations.

``` swift
var protocols:​ [Protocol] = []
```

### `structures`

The collected structure declarations.

``` swift
var structures:​ [Structure] = []
```

### `subscripts`

The collected subscript declarations.

``` swift
var subscripts:​ [Subscript] = []
```

### `typealiases`

The collected type alias declarations.

``` swift
var typealiases:​ [Typealias] = []
```

### `variables`

The collected variable declarations.

``` swift
var variables:​ [Variable] = []
```

## Methods

### `visit(_:​)`

Called when visiting an `AssociatedtypeDeclSyntax` node

``` swift
public override func visit(_ node:​ AssociatedtypeDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `ClassDeclSyntax` node

``` swift
public override func visit(_ node:​ ClassDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `DeinitializerDeclSyntax` node

``` swift
public override func visit(_ node:​ DeinitializerDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `EnumDeclSyntax` node

``` swift
public override func visit(_ node:​ EnumDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `EnumCaseDeclSyntax` node

``` swift
public override func visit(_ node:​ EnumCaseDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `ExtensionDeclSyntax` node

``` swift
public override func visit(_ node:​ ExtensionDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `FunctionDeclSyntax` node

``` swift
public override func visit(_ node:​ FunctionDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `IfConfigDeclSyntax` node

``` swift
public override func visit(_ node:​ IfConfigDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `ImportDeclSyntax` node

``` swift
public override func visit(_ node:​ ImportDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `InitializerDeclSyntax` node

``` swift
public override func visit(_ node:​ InitializerDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting an `OperatorDeclSyntax` node

``` swift
public override func visit(_ node:​ OperatorDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `PrecedenceGroupDeclSyntax` node

``` swift
public override func visit(_ node:​ PrecedenceGroupDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `ProtocolDeclSyntax` node

``` swift
public override func visit(_ node:​ ProtocolDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `SubscriptDeclSyntax` node

``` swift
public override func visit(_ node:​ SubscriptDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `StructDeclSyntax` node

``` swift
public override func visit(_ node:​ StructDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `TypealiasDeclSyntax` node

``` swift
public override func visit(_ node:​ TypealiasDeclSyntax) -> SyntaxVisitorContinueKind
```

### `visit(_:​)`

Called when visiting a `VariableDeclSyntax` node

``` swift
public override func visit(_ node:​ VariableDeclSyntax) -> SyntaxVisitorContinueKind
```
