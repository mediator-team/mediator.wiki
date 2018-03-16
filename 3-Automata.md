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

    <variableSegment>   ::= 'variables' '{' (<variableDefinition> ';')* '}'
    <transitionSegment> ::= 'transitions' <transitionGroup>
    <transition>        ::= <transitionSingle> | <transitionGroup>
    <transitions>       ::= '{' (<transition> ';')* '}'
    <transitionSingle>  ::= <term> '->' <statements>
    <transitionGroup>   ::= 'ordered' <transitions> | 'choice' <transitions>


## template

A template includes a set of parameters for the automaton. The formal definition of templates is basically the same as templates in [functions](./2-functions).

## name

The identifier of the automaton.

## interface

Interfaces describe how an automaton (systems as well) interacts with its environment. 