Automaton is the basic behavioral unit in Mediator. Let us start with a very simple case, a **Queue** which is defined as follows:

    automaton <T:type,size:int> Queue(A:in T, B:out T) {
        variables {
            buf : T [size] init t;
            phead : int 0 .. (size - 1) init 0;
            ptail : int 0 .. (size - 1) init 0;
        }
        transitions ordered {
            // internal transitions
            !A.reqRead && (buf[phead] == null) -> A.reqRead = true;
            A.reqRead && (buf[phead] != null) -> A.reqRead = false;
    
            !B.reqWrite && (buf[ptail] != null) -> B.reqWrite = true;
            B.reqWrite && (buf[ptail] == null) -> B.reqWrite = false;
    
            choice {
                // enqueue operation (as an external transition)
                (A.reqRead && A.reqWrite) -> {
                    sync A; // read data from input portDeclaration A
                    buf[phead] = A.value;
                    phead = (phead + 1) % size;
                }
                // dequeue operation (as an external transition)
                (B.reqRead && B.reqWrite) -> {
                    B.value = buf[ptail];
                    ptail = (ptail + 1) % size;
                    sync B; // write data to output portDeclaration B
                }
            }
        }
    }

Informally, this automaton is a queue where the data type is `T` and buffer size is `size`. It has two ports, an input port `A` and an output `B`. When the buffer isn't full and the input port is ready for reading, the automaton reads a value from `A` and stores it in the buffer. Meanwhile, when the buffer is not empty and `B` is ready for writing, the automaton writes 

## grammar

    <automaton>         ::= 'automaton' <template>? <name> '(' <interface> ')' '{'
                                (<variableSegment> | <transitionSegment>)*
                            '}'
    <variableSegment>   ::= 'variables' '{' (<variable_declaration> ';')* '}'
    <transitionSegment> ::= 'transitions' <transitionGroup>
    <transition>        ::= <transitionSingle> | <transitionGroup>
    <transitions>       ::= '{' (<transition> ';')* '}'
    <transitionSingle>  ::= <term> '->' <statements>
    <transitionGroup>   ::= 'ordered' <transitions> | 'choice' <transitions>


## template

A template includes a set of parameters for the automaton. The formal definition of templates is basically the same as templates in [functions](./2-functions). But in automata we support more parameter types:

```
<parameter_type> ::= <type>
                     | <abstract_type>
                     | <function_type>
                     | <entity_type>
```

i.e. functions and entities can be used in templates, for example:

```
automaton <f:func (int): int> mapper (inp: in int, outp: out int) { ... }
```

can be used to model a set of mapper channels that accept different mapping functions.

## name

The identifier of the automaton.

## interface

Interfaces describe how an automaton (systems as well) interacts with its environment. An interface is composed of a set of port declarations, which are defined as follows.

```
<interface>        ::= (<port_declaration> (',' <port_declaration>)*)?
<port_declaration> ::= <ID> (',' <ID>)* ':' ('in' | 'out') <type>
```

A port declaration includes a (set of) identifier(s), the direction and the type of the port(s). We put multiple port identifiers in the same port declaration mainly for clarity reasons. For example, the following interfaces are equivalent:

```
automaton A (p1, p2, p3: in int) { ... }
automaton B (p1: in int, p2: in int, p3: in int) { ... }
automaton C (p1, p2: in int, p3: in int) { ... }
```

Each port is defined by its identifier, a direction label `in` or `out` and the type `<type>` of the port.

Status and value of a port is referred by its *adjoint variables*. For example, it `p` is a port, we have three variables:

- `p.reqRead` : whether there are any entities that are prepared to read from `p` 
- `p.reqWrite` : whether there are any entities that are prepared to write to `p`
- `p.value` : the current value of `p`

If `p` is an input port, then `p.reqRead` is writable and the other two variables are read-only. On the other hand, if `p` is an output port then `p.reqWrite` and `p.value` are writable and `p.reqRead` is read-only.

## local variables

Definition of local variables are essentially the same as in functions. But automata supports multiple variable segments, e.g.

```
automaton A() {
  variables {
    a: int;
  }
  transitions { ... }
  variables {
    b: int;
  }
}
```

## transitions

Automata's behavior is described by transitions and transition groups.
### single transition

A single transition, described with its guard and its statements, has the following form:
```
a == true -> {
  a = 1;
  b = 2;
  if (c = 3) { ... }
}
```

When 
### transition group

Apparently an automaton may includes more than one transitions. In this case we provide transition groups as an encapsulation. We have two transition groups: `ordered` and `choice`.

An ordered group is a sequence of transitions whose priority level depends on the order. For example:

```
ordered {
  a == 1 -> { ... }
  a >= 1 -> { ... }
}
```

In this group, the first transition will be fired if `a == 1`, and the second one will be fired iff. `a > 1`.

A choice group, on the other hand, is a set of transitions that have no priority levels. If more than one transitions in the choice group is activated, one of them will be chosen (non-deterministically) to fire. For example:

```
choice {
  a == 1 -> { ... }
  a >= 1 -> { ... }
}
```

In this case if `a == 1` both transitions may be fired.

Transition groups can be nested, i.e. a group may contains multiple other groups. 