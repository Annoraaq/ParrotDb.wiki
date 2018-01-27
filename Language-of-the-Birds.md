# Language of the Birds
Lanuge of the Birds (LotB) is the query language of parrotDb.

## Syntax

### Backus-Naur-Form (BNF):
```
program = "get", [number], class-name, [":", attribute-constraints], [order-operator, attr-list], [ ";" ];
class-name = (letter | underscore), [{(letter | underscore | number)}];
attr-name = class-name;
letter = "A" | "B" | "C" | "D" | "E" | "F" | "G" | "H" | "I" | "J" | "K" | "L" | "M" | "N"
       | "O" | "P" | "Q" | "R" | "S" | "T" | "U" | "V" | "W" | "X" | "Y" | "Z"
       | "a" | "b" | "c" | "d" | "e" | "f" | "g" | "h" | "i" | "j" | "k" | "l" 
       | "m" | "n" | "o" | "p" | "q" | "r" | "s" | "t" | "u" | "v" | "w" | "x" | "y" | "z";
number = "0" | "1" | "2" | "3" | "4" | "5" | "6" | "7" | "8" | "9" ;
underscore = "_";
attribute-constraints = attribute-constraint | ("(", (attribute-constraint), [{("," | "or"), attribute-constraint}], ")");
attribute-constraint = ((attr-name, attr-operator, attr-value) | relation-constraint) | ("not", "(", attribute-constraint, ")");
order-operator = (">>" | "<<");
attr-operator = ("=" | "<" | ">" | "<=" | ">=");
relation-constraint = attr-name, "contains", [number], class-name, [":", attribute-constraints];

attr-list = (attr-name | ("(", attr-name, {",", attr-name}, ")"));
```

### Extended Backus-Naur-Form (EBNF):

```
program              ::= 'get' (number)? class-name (constraint)? (order-operator order-operands)? 
number               ::= [0-9]
order-operator       ::= ('>>' | '<<')
order-operands       ::= attr-name | ('(' (attr-name)+ ')')
attr-name            ::= ((underscore | letter) (underscore | letter | number)*) - 'get'
underscore           ::= '_'
letter               ::= [a-z] | [A-Z]
class-name           ::= (letter (letter | number)*) - 'get'
constraint           ::= attribute-constraint | not-constraint | and-constraint | or-constraint | relation-constraint |
                         ('(' attribute-constraint ')') | ('(' not-constraint ')') | ('(' and-constraint ')') |
                         ('(' or-constraint ')') | ('(' relation-constraint ')')
attribute-constraint ::= attr-name, attr-operator, attr-value
attr-operator        ::= '=' | '<' | '>' | '<=' | '>='
attr-value           ::= ((number - '0') (number)*) | ('"' [*] '"')
not-constraint       ::= 'not' constraint
and-constraint       ::= constraint ',' constraint (',' constraint)*
or-constraint        ::= constraint 'or' constraint ('or' constraint)*
relation-constraint  ::= attr-name 'contains' (attr-operator number)? '{' class-name constraint '}'
```