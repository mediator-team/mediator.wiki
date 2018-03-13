Systems organize automata in forms of *components* and *connections*.

## grammar

    <system> ::=            'system' <template>? <name> '(' <interface> ')' '{'
                                (<componentSegment> | <internalSegment> | <connectionSegment>)*
                            '}'
    <componentSegment>  ::= 
    <internalSegment>   ::= 'internals' <identifier> (',' <identifier>)* ';'
    <connectionSegment> ::= 'connections' '{' '}'