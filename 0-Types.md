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
We can use `typedef` statements to give a name for certain types. For example:
```
typedef (int 0 .. 19, int 0 .. 79) as screen_coordinate;
```
 
# types of other language elements

## type of functions
Unlike functional programming languages, functions in **Mediator** are not a term. But they do have their types so that we can put them in template parameters. Types of functions are denoted by:

```
<function_type> ::= 'func' '(' (<type> (',' <type>)*)? ')' ':' <type>
```

where the types in the brackets denote the types of its arguments (correspondingly) and the last type (outside the brackets) is the type of its return value.

For example, a function that accepts two integers and returns a new integer has the type
```
func (int, int) : int
```
and the following function add is one of the implementations that has such a type:
```
function add(a:int, b:int) :int {
  return a + b;
}
```

## type of entities

Types of automata and systems are denoted by `<entity_type>`. Entity types include the ports of the entity instance (can be an automaton or a system). Formally, they are in forms of:

```
<entity_type> ::= 'entity' '(' (<ID> ':' <direction> <type> (',' <ID> ':' <direction> <type>)*)? ')'
<direction>   ::= 'in' | 'out'
```

Entity types are mainly used in systems as types of components.

## abstract types

```
<abstract_type> ::= 'type'
```

We use the simply keyword `type` to represent an abstract type, i.e. the general name of all the types. It is used to decorate type parameters in templates where the parameters could also be other terms or entities.

For example, in C++ and Java we can define classes with templates like:
```
public class CLASS<T> {
  ...
}
```
In these languages all the template parameters are types, so you don't need extra types to decorate them. However, in Mediator they could be terms, types and even entities. So if we want to define a similar object here, we need to write:
```
automaton <T:type> AUTOMATON () { ... }
```