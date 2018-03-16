## primitive types

Supported primitive types are listed as follows.

name | syntax 
-----|--------
integer | `'int'`
bounded integer | `'int' <term> '..' <term>`
double | `'double'`
boolean | `'bool'`
character | `'char'`
enumeration | `'enum' '{' <ID> (',' <ID>)* '}'`

- **Integer** : Term of a integer type `int` could be any possible integer in mathematical sense. In other words, it does not have upper bound and lower bound, and is not limited by any hardware platform.
- **Bounded integer** : A subset of **integer**, decorated by an upper bound and a lower bound. We strongly suggest users to use bounded integers instead of the unlimited integers.
- **Double** : float numbers with (of course) precision limitation. (Still need more work)
- **Boolean** : similarly defined as boolean types in any other programming languages.
- **Character** : a single ascii character.
- **Enumeration** : a enumeration type contains at least one identifier. When referring to a enum value, we can directly writes the identifier. This requires that enumeration identifiers should not be same as any other variables or identifiers in any other enumerations.

## composite types

### tuple

A tuple type is composed by a non-empty pair of types, formally defined by `'(' <type> (',' <type>)* ')'`. For example, if we want to denote text-mode screen coordinations as pairs, their type should be
```
(int 0 .. 19, int 0 .. 79)
```


### union

Any two or more types can be forms a union. We call the original types the 'base types' of a union.

### type aliases
```
typedef (int 0 .. 19, int 0 .. 79) as screen_coordinate;
```

## parameter types

Parameter types are only used in template parameters. 

## subtyping