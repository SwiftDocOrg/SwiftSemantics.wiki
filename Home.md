# Types

  - [DeclarationCollector](./DeclarationCollector):​
    A Swift syntax visitor that collects declarations.
  - [AssociatedType](./AssociatedType):​
    An associated type declaration.
  - [Class](./Class):​
    A class declaration.
  - [ConditionalCompilationBlock](./ConditionalCompilationBlock):​
    A conditional compilation block declaration.
  - [ConditionalCompilationBlock.Branch](./ConditionalCompilationBlock_Branch):​
    A conditional compilation block branch.
  - [Deinitializer](./Deinitializer):​
    A class deinitializer declaration.
  - [Enumeration](./Enumeration):​
    An enumeration declaration.
  - [Enumeration.Case](./Enumeration_Case):​
    An enumeration case.
  - [Extension](./Extension):​
    An extension declaration.
  - [Function](./Function):​
    A function declaration.
  - [Function.Signature](./Function_Signature):​
    A function signature.
  - [Function.Parameter](./Function_Parameter):​
    A function parameter.
  - [Import](./Import):​
    An import declaration.
  - [Initializer](./Initializer):​
    An initializer declaration.
  - [Operator](./Operator):​
    An operator declaration.
  - [Operator.Kind](./Operator_Kind):​
    The kind of operator (prefix, infix, or postfix).
  - [PrecedenceGroup](./PrecedenceGroup):​
    An operator precedence group declaration.
  - [PrecedenceGroup.Associativity](./PrecedenceGroup_Associativity):​
    The associativity of an operator,
    which determines how operators of the same precedence
    are grouped in the absence of parentheses.
  - [PrecedenceGroup.Relation](./PrecedenceGroup_Relation):​
    The relation of operators to operators in other precedence groups,
    which determines the order in which
    operators of different precedence groups are evaluated
    in absence of parentheses.
  - [Protocol](./Protocol):​
    A protocol declaration.
  - [Structure](./Structure):​
    A structure declaration.
  - [Subscript](./Subscript):​
    A subscript declaration.
  - [Typealias](./Typealias):​
    A type alias declaration.
  - [Variable](./Variable):​
    A declaration for a property or a top-level variable or constant.
  - [Variable.Accessor](./Variable_Accessor):​
    A computed variable or computed property accessor.
  - [Variable.Accessor.Kind](./Variable_Accessor_Kind):​
    The kind of accessor (`get` or `set`).
  - [Attribute](./Attribute):​
    A declaration attribute.
  - [Attribute.Argument](./Attribute_Argument):​
    An attribute argument.
  - [GenericParameter](./GenericParameter):​
    A generic parameter.
  - [GenericRequirement](./GenericRequirement):​
    A generic requirement.
  - [GenericRequirement.Relation](./GenericRequirement_Relation):​
    A relation between the two types identified
    in the generic requirement.
  - [Modifier](./Modifier):​
    A declaration modifier.

# Protocols

  - [Declaration](./Declaration):​
    A Swift declaration.
  - [ExpressibleBySyntax](./ExpressibleBySyntax):​
    A type that can be initialized with a Swift syntax node.
