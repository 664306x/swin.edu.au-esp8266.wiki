## Variables
Variable names must be single words containing on characters, numbers or underscores. They can be local or global. As Lua is type free, there is no need to specify a type before the variable name (as in C languages).
Lua supports the following variable types;
### Numbers
as Lua is type free, you do not need to worry about ints or floats etc. Lua will handle the precision as needed.  
For negatives, use the '-'(minus) character BEFORE the number.  
For decimals, use the '.'(dot) character at the decimal place, NOT the ','(comma) character.
### Strings
strings, ("a string"). Using double or single quotes is fine, but end with the same one as started with.

| Escape Sequence | Use                  |
|-----------------|----------------------|
| \a              | Bell                 |
| \b              | Backspace            |
| \f              | Formfeed             |
| \n              | New line             |
| \r              | Carriage return      |
| \t              | Tab                  |
| \v              | Vertical tab         |
| \\              | Backslash            |
| \"              | Double quoutes       |
| \'              | Single quotes        |
| \[              | Left square bracket  |
| \]              | Right square bracket |

### Boolean
Boolean, a true or false variable. The keywords are lower case "true" and "false".
### nil
nil means nothing, and as such you will get it back whenever you call something that doesn't exist.  
nil can be used to destroy a variable as well, in the following manner;
`killMe = nil`
## Conditional statements

## Loops

## Functions

## Tables
table, which is a list of objects (of any type). Declaration synthax is 
`name = {object1,object2}.`
Tables can also contain a mix of types. For example; 
`table1 = {100,"one hundred",false}`
## Gotchas 