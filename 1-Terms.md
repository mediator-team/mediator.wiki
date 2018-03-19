The term, or expression, is one of the basic concepts in **Mediator**. The formal grammar of mediator terms are defined as follows:

```
<term>       ::= '(' <term> (',' <term>)* ')'
                 | '[' <term> (',' <term>)* ']'
                 | '{' (<ID> '=' <term> (',' <ID> '=' <term>)*)? '}'
                 | <unary_opr> <term>
                 | <term> <binary_opr> <term>
                 | <term> '?' <term> ':' <term>
                 | <ID> '(' (<term> (',' <term>)*)? ')'
                 | <term> '[' <term> ']'
                 | <term> '.' <ID>
                 | <value>
<unary_opr>  ::= '!' | '-'
<binary_opr> ::= '%'
                 | '*' | '/'
                 | '+' | '-'
                 | '<' | '<=' | '>' | '>= | '==' | '!='
                 | '^^' | '&&'  | '||'

```