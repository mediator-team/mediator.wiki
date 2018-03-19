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