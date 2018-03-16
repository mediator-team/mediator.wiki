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

Templates of systems essentially have the same form as in [functions](./2-functions) and [automata](./3-automata).