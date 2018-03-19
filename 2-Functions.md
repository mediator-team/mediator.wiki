Functions in **Mediator** are divided into two classes,

- Custom functions that are defined by users, including local variables and statements, and
- Native functions that are implemented by built-in features or plugins.

The formal grammar of function definitions are shown as follows.
```
<function>             ::= <native_function> | <custom_ function>
<native_function>      ::= 'native' 'function' <template>? <ID> '(' <arguments> ')' ':' <type> ';'
<custom_function>      ::= 'function' <template>? <ID> '(' <arguments> ')' ':' <type> '{'
                               ('variables' '{' (<variable_declaration> ';')* '}')?
                               'statements' '{' (<statement> ';')* '}'
                           '}'
<variable_declaration> ::= <ID> (',' <ID>)* ':' <type>
<statement>            ::= (<term> '=')? <term>
                           | 'if' <term> '{' (<statement> ';')* '}' ('else' '{' (<statement> ';')* '}')?
                           | 'assert' <term>
                           | 'return' <term>

```

### native functions

Native functions are functions that have only declarations but no implementations. To declare a native function you need to put a prefix `native` before the definition and simply ignore the body of the functions, e.g.

```
native function digitalWrite(int pinId, int value);
```

Semantics of native functions are provided by java classes (TBD: this part is still under development). 

### custom functions

A custom function is composed of a template, a list of arguments, a return type and the function body. The body of a function includes a variable segment (optional) and a statement segment. For example, to implement a basic function `add`, we write
```
function add(int a, int b) : int {
  statements {
    return a + b;
  }
}
```

And a more complex function with local variables:

```
function bigger(int a, int b) : bool {
  variables {
    flag : bool;
  }
  statements {
    flag = b - 1;
    if (flag > 0) {
      return 1;
    } else if (flag < 0) {
      return -1;
    }
    return 0;
  }
}
```

### template

Definition of templates in functions are presented as follows.

```
<template>       ::= '<' <ID> ':' <parameter_type> (',' <ID> ':' <parameter_type>)* '>'
<parameter_type> ::= <type>
                     | <abstract_type>
```

Templates include parameters that make the function definition more generic. They can be regarded as micros (but only used in the function where they are defined). As a result, a parameter in the template can be referred anywhere after its definition (even in the types of other parameters!)

For example, if we want to define a function that operates on lists of various types and lengths, we can code like this:

```
function <T:type, len:int> f(v: T[len]) : int { ... }
```

Parameters of a function can be terms and types. A term parameter must be declared together with its type (e.g. len) and a type parameter must be declared as an abstract type (e.g. `T:type`).

### arguments

A function accepts zero or more arguments whose types are specified in its declaration.

### return type
### variables
### statements