## Variables
Variable names must be single words containing on characters, numbers or underscores. They can be local or global. As Lua is type free, there is no need to specify a type before the variable name (as in C languages).
Lua supports the following variable types;
### Numbers
As Lua is type free, you do not need to worry about ints or floats etc. Lua will handle the precision as needed.  
For negatives, use the '-'(minus) character BEFORE the number.  
For decimals, use the '.'(dot) character at the decimal place, NOT the ','(comma) character.
### Strings
Strings, ("a string"). Using double or single quotes is fine, but end with the same one as started with.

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



| String Methods                                                                                   |   |
|--------------------------------------------------------------------------------------------------|---|
| string.upper(argument) | Returns a capitalized representation of the argument.                                                                        |
|                                             |   |
| string.lower(argument) | Returns a lower case representation of the argument.                                                                                |
|                                           |   |
| string.gsub(mainString,findString,replaceString)  | Returns a string by replacing occurrences of findString with replaceString.                                                   |
|                       |   |
| string.strfind(mainStr,findStr,StartInd,EndInd)  | Returns the start index and end index of the findString in the main string and nil if not found.                          |
|  |   |
| string.reverse(arg)  |  Returns a string by reversing the characters of the passed string.                                                                                  |
|                             |   |
| string.format(...) |  Returns a formatted string.                                                                                 |
|                                                                       |   |
| string.char(arg) and string.byte(arg) | Returns internal numeric and character respresentations of input argument.                                                                |
|                       |   |
| string.len(arg)  |  Returns a length of the passed string.                                                                                    |
|                                                           |   |
| string.rep(string, n)) |  Returns a string by repeating the same string n number times.                                                                                |
|                                  |   |
| ..   | Thus operator concatenates two strings.                                                                                                |
|                                                           |   |                       

### Boolean
Boolean, a true or false variable. The keywords are lower case "true" and "false".
### nil
Nil means nothing, and as such you will get it back whenever you call something that doesn't exist.  
nil can be used to destroy a variable as well, in the following manner;  
`killMe = nil`  
Lua garbage collector will free the memory up on its next pass.
## Operators / Conditionals
### Arithmetic
| Operator | Description        |
|----------|--------------------|
| +        | Addition           |
| -        | Subtraction        |
| *        | Multiplication     |
| /        | Division           |
| %        | Modulus Operator   |
| ^        | Exponent Operator  |
| -        | Unary - (negation) |
### Logical
| Operator | Description                   |
|----------|-------------------------------|
| and      | Logical AND operator. (C: &&) |
| or       | Logical OR Operator. (C: \|\|)  |
| not      | Logical NOT Operator. (C: ~) |
### Relational
| Operator | Description                                                                               |
|----------|-------------------------------------------------------------------------------------------|
| ==       | True if the value of two operands are the same.                                            |
| ~=       | True if the value of two operands are different.                                          |
| >        | True if the value of left operand is greater than the value of right operand.             |
| <        | True if the value of left operand is less than the value of right operand.                |
| >=       | True if the value of left operand is greater than or equal to the value of right operand. |
| <=       | True if the value of left operand is less than or equal to the value of right operand.    |

## If Statements
```lua
if a == 1 then       
  ...logic...       
elseif op == 2 then       
  ...logic...          
else              
  ...logic...             
end                
```

## Loops
**While**  
```lua
while(true)
do
   print('Galileo!')
end
```  
**For**  
```lua
for i=10,1,-1 
do 
   print(i) 
end
```  
**Repeat**  
```lua
math.randomseed(os.time()  
a = 0  
repeat  
   a = math.random(10)  
   print("value of a:", a)  
until( a > 5 )
```  

Loops can be nested, and using the 'break' keyword, you can exit them early.
## Functions
Lua function example  
```lua
--[[ function returning the sum of two numbers --]]  
function sum(num1, num2)  
   return num1+num2  
end
```    
A cool feature of Lua is the ability to assign functions to variables, and then pass them as arguments.    
```lua
function multiply(num1,num2,fun)  
   a =0  
   for i=num2,1,-1   
   do    
      a = a + fun(num1,num1)  
   end  
   return a
end
```  
And then calling,  
```lua
func = sum()
a = multiply(2,2,func)
```
## Tables (Lists, Dictionaries, Modules, Objects ...etc)
A table is a collection of objects (of any type). As such it can be used for something as simple as a array or list, to more advanced collections like a dictionary/hashmap. It is also the way OOP like coding is implemented in LUA.

Declaration syntax is   
```lua
name = {object1,object2}.
```   
Tables can also contain a mix of types, but not nil. For example;     
```lua
table1 = {100,"one hundred",false}
```    
alternatively, you can also name the index thus making it act like a dictionary/hashtable or object class (see OOP section for more info).   
```lua
table1 = {}  
table1[1]= "esp"
table1["two"] = "8266"  
print(table1[1],table1["two"] )
```


| Table Methods                                                                                 |   |
|-----------------------------------------------------------------------------------------------|---|
| table.concat (table [, sep [, i [, j]]])                                                      |   |
| Concatenates the strings in the tables based on the parameters given. See example for detail. |   |
| table.insert (table, [pos,] value)                                                            |   |
| Inserts a value into the table at specified position.                                         |   |
| table.maxn (table)                                                                            |   |
| Returns the largest numeric index.                                                            |   |
| table.remove (table [, pos])                                                                  |   |
| Removes the value from the table.                                                             |   |
| table.sort (table [, comp])                                                                   |   |
| Sorts the table based on optional comparator argument.                                        |   | 

##Modules
```lua
local speech =  {}
function speech.happy(a)
   print(a.."is the best, I love"..a)
end

function speech.sad(a)
   print(a.."Is the worst, just forget"..a)
end

return speech
```  
Then, you can use the table like a module


```lua
speech = require("speech")              
speech.happy("Chicken")                      
speech.sad("Beetroot")                     
```


**Note**  
- The module and the file that uses it need to be same directory.
- Module name and its file name should be the same.

##Object Orientated Programing 
 - todo


## Gotchas 