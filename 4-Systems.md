Systems organize automata in forms of *components* and *connections*. As we always do, first let us introduce an example where a queue is used to coordinate between a set of senders and receivers.

We assume that senders and receivers are properly defined, but we are not going to present the details of them so that we can focus on the systems.

```
system <T:type> testbench() {
    components {
        s1, s2, s3 : sender<T>;
        s1, s2, s3 : receiver<T>;
    }
    internals M1, M2;
    connections {
        (s1.OUT, s2.OUT, s3.OUT) -> M1;
        Queue<T, 10>(M1, M2);
        M2 --(sync, unicast)-> (r1.IN, r2.IN, r3.IN);
    }
}
```

## grammar

```
<system>            ::= 'system' <template>? <name> '(' <interface> ')' '{'
                            (<componentSegment> | <internalSegment> | <connectionSegment>)*
                        '}'
<componentSegment>  ::= 'components' '{' (<componentDecl> ';')* '}'
<internalSegment>   ::= 'internals' <identifier> (',' <identifier>)* ';'
<connectionSegment> ::= 'connections' '{' (<connectionDecl> ';')* '}'
```

## template

Templates of systems essentially have the same form as in [functions](./2-functions) and [automata](./3-automata). But the parameter types it supports is again enhanced:

```
<parameter_type> ::= <type>
                     | <abstract_type>
                     | <function_type>
                     | <entity_type>
```

Entity types are supported, which means you can use an entity (an automaton or a system) as a parameter in the systems. For example,

```
system <COMP:entity (a:in int, b:out int)> test () {
  components {
    A: ...;
    B: ...;
  }
  connections {
    COMP(A.OUT, B.IN);
  }
}
```

## interface

Definition and semantics of interfaces in systems are exactly the same as in automata.

## components

Entities (automata or systems) can be declared as components in a system. Components run concurrently and communicates with other components through their ports. Usually we connect these ports through connections (which are also declared from entities).

When you declare a component you have to specify all the template parameters, like this:

```
automaton <T:type> comp () { ... }
system <T:type> sys () {
  components {
    c: comp<T>;
  }
}
```

## internals

## connections
Connections describe how ports of components are connected. As mentioned before, behavior of connections is also described by automata. For example, if we have defined an adder automaton, you can either use it as a component or a connection.

### custom connections
Let us consider the following example:

```
automaton adder(a,b:in int, c:out int) { ... }
automaton sync(a:in int, b:out int) { ... }

system adder3(a,b,c:in int, d:out int) {
  components {
    comp : adder;
  }
  connection {
    adder(a, b, comp.a);
    sync(c, comp.b);
    sync(comp.c, d);
  }
}
```

In this example we assume that `sync` is an automaton that performs synchronous read and write operation on its two ports. The architecture of this system is like:

```
------------------------------------------------------------------------------- 
| system adder3                                                               |
|                                                                             |
|      ------------------------------                                         |
>[a] --> [a]                        |   -------------------------------       |
|      |      connection adder  [c] >---> [a]                         |       |
>[b] --> [b]                        |   |                             |       |
|      ------------------------------   |       component adder   [c] >-->[d]->
|                                       |                             |       |
>[c] -----------------------------------> [b]                         |       |
|                                       -------------------------------       |
|                                                                             |
-------------------------------------------------------------------------------
```

### basic connections

For clarity on formal semantics, we require that a port can be only connected to at most one another ports, i.e. you cannot directly join outputs of multiple ports into a single ports. The only solution is to define another automaton and use it as a connection.

To make this easier in this case, we provide a set of basic connections:
```
<basic_connection> ::= <port_ids> '->' <port_ids>
                       | <port_ids> '--(' <options> ')->' <port_ids>
<port_ids>         ::= <port_id>
                       | '(' <port_id> (',' <port_id>)* ')'
<port_id>          ::= <ID> | <ID> '.' <ID>
<options>          ::= (<option> (',' <option>)*)?
<option>           ::= 'sync' | 'async' | 'capacity' | 'lossy' | 'broadcast' | 'unicast'
```

A basic connection is a connection with multiple input ports and multiple output ports. The behavior of it depends on the options we specified.

| option | semantics |
| ------ | --------- |
| `sync` | perform synchronous communication, i.e. read operations and write operations are supposed to fire simultaneously |
| `async` | use a queue buffer to store valued accepted, and then write them to the output ports |
| `capacity` | the capacity of the buffer, available only when `async` is specified |
| `lossy` | perform unreliable communication, i.e. accepted values may get lost |
| `broadcast` | broadcast each value accepted to the output ports |
| `unicast` | send each value accepted only to one output port |