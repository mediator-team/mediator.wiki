This section introduces the type system in **Mediator**.

# types of terms

All the type definitions are referred as `<type>`. We start from the overall definition of `<type>` as follows:

```
<type>           ::= <primitive_type> | <composite_type>
<primitive_type> ::= 'int' (<term> '..' <term>)?
                     | 'double'
                     | 'bool'
                     | 'char'
                     | 'enum' '{' <ID> (',' <ID>)? '}'
<composite_type> ::= '(' <type> (',' <type>)? ')'
                     | <type> [(<term>)?]
                     | 'map' [<type>] <type>
                     | 'struct' '{' (<ID> ':' <type> ';')* '}'
                     | <type> 'init' <term>
                     | <ID>
```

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

- **Integer** : Term of an integer type `int` could be any possible integer in the mathematical sense. In other words, it does not have upper bound and lower bound and is not limited by any hardware platform.
- **Bounded integer** : A subset of **integer**, decorated by an upper bound and a lower bound. We strongly suggest users to use bounded integers instead of the unlimited integers.
- **Double** : float numbers with (of course) precision limitation. (Still need more work)
- **Boolean** : similarly defined as boolean types in any other programming languages.
- **Character** : a single ASCII character.
- **Enumeration** : a enumeration type contains at least one identifier. When referring to an enum value, we can directly writes the identifier. This requires that enumeration identifiers should not be same as any other variables or identifiers in any other enumerations.

## composite types

### tuple

A tuple type is composed by a non-empty pair of types, formally defined by `'(' <type> (',' <type>)* ')'`. For example, if we want to denote text-mode screen coordinations as pairs, their type should be
```
(int 0 .. 19, int 0 .. 79)
```


### union

A union is composed of at least two types. We call these types the 'base types' of a union. Value of a union can be in any of its base types. Unions are formally defined as `<type> (| <type>)+`.

### array and list

Arrays are bounded lists whose capacities are specified when their contexts are created. Lists are unbounded linear containers that are very similar to the lists in python. Arrays are defined by `<type> [<term>]` where `term` is a constant value. And lists are similarly defined by `<type> []`.

Some examples are listed as follows
```
int 0 .. 10 [20]
int []
char []
enum {err0, err1, err2} []
```

### structure

Like most programming languages, structures are supported here. A structure is formally defined as `'struct' '{' (<ID> ':' <type> ';')* '}'` that includes a set of fields. Each field is described by its identifier and its type.

For example, the screen coordinates can also be described as structures.
```
struct {
  x : int 0 .. 79;
  y : int 0 .. 19;
}
```

### initialized

We say a type is *initialized* if it is equipped with an initial value. The initialized type, denoted as `<type> 'init' <value>`, is used to specify an initial value for a given type.

For example, if we define a variable with type `int`, we will be told that the variable is not properly initialized. Instead, we should use `int init 0` if we want the variable to be initialized as zero.

### type alias
```
typedef (int 0 .. 19, int 0 .. 79) as screen_coordinate;
```
 
# types of other language elements

Parameter types are only used in template parameters. 

## subtyping