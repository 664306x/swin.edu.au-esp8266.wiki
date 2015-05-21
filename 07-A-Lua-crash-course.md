**Table of Contents**  
[Variables](#variables)    
[Numbers](#numbers)    
[Strings](#string)      
[Boolens](#bool)  
[Operators](#operators)  
[If](#if)  
[Loop](#loop)  
[Switch](#switch)  
[Iterators](#iterators)   
[Function](#function)  
[Table](#table)  
[Modules](#modules)  
[Math](#math)  

<a name="variables"/>
## Variables
Variable names must be single words containing only characters, numbers or underscores. They can be local or global. As Lua is type free, there is no need to specify a type before the variable name (as in C languages).
Lua supports the following variable types;

<a name="numbers"/>
### Numbers
As Lua is type free, you do not need to worry about ints or floats etc. Lua will handle the precision as needed.  
For negatives, use the '-'(minus) character BEFORE the number.  
For decimals, use the '.'(dot) character at the decimal place, NOT the ','(comma) character.

<a name="strings"/>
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
        
<a name="bool"/>
### Boolean
Boolean, a true or false variable. The keywords are lower case "true" and "false".
### nil
Nil means nothing, and as such you will get it back whenever you call something that doesn't exist.  
nil can be used to destroy a variable as well, in the following manner;  
`killMe = nil`  
Lua garbage collector will free the memory up on its next pass.

<a name="operators"/>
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

<a name="if"/>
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

<a name="loops"/>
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

<a name="switch"/>
##Switch  
There is no native "switch" in Lua, but the same functionality can be achieved by using many if / elseif statements. A more elegant solution however would be to use tables.  
```lua
    case = {
      [1] = function (x) print('fail with exit code: '..x) end,
      [0] = function (x) print('success with exit code: '..x) end,
      ["three"] = function (x) print('error message: '..x) end,
    }
```
Our 'switch' can be used as below   
```lua
    case[1]("no ip address")
```  
The output would be: "fail with exit code: no ip address"

<a name="iterators"/>
## Iterators
**For**    
Lua has a for iterator, which will simply iterate. It takes 3 numbers.  
1)The starting place, written as i = ~.  
2)The end place inclusive, given as a number.  
3)The amount i changes AFTER each iterator.  
```lua
for i=10,0,-1.5 do print(i) end
```    
the output from the above would be,  
10  
8.5  
7  
5.5  
4  
2.5  
1  
**Pairs**  
You may also iterate both sides of a table by using the in build iterator with the name 'pairs'. If you have a table like below,  
```lua
tbl = {
  Snes = { 'Super Nintendo', '16', 'chrono trigger' }
  Nes = { 'Nintendo Entertainment System', '8', 'Mario' }
  N64 = { 'Nintendo 64', '32 (x2)', 'Goldeneye' }
}
```  
You can iterate it by key and value, and index each element in the values.
```lua
for k, v in pairs(tbl) do
  print(k, v[1], v[2], v[3])
end
```  
 
<a name="functions"/>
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

<a name="tables"/>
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

<a name="modules"/>
##Modules
To create a library like set of functions and variables with lua, enclose your code in  
```lua
local module =  {}
...
return module
```  
For variables and functions that you want to be accessible, define them as 'module.~' . What we have actually created is just a table, but it functions like a library class.    
An example below shows this in action.

```lua
local module =  {}
function module.happy(a)
   print(a.."is the best, I love"..a)
end

function module.sad(a)
   print(a.."Is the worst, just forget"..a)
end

return module
```  
Then, you can use the table like a module. The speech.lua file needs to be in the same folder as where you call it from. On the ESP8266 uploading the code is sufficient for this.

```lua
speech =require("speech")              
speech.happy("Chicken")                      
speech.sad("Beetroot")                     
```


**Note**  
- The module and the file that uses it need to be same directory.
- Module name and its file name should be the same.

<a name="math"/>
## Math


Put tabs between columns
Compact mode
Result (click "Generate" to refresh)
Copy to clipboard

| math.abs (x)            | Returns the absolute value of x.                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| math.acos (x)           | Returns the arc cosine of x (in radians).                                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| math.asin (x)           | Returns the arc sine of x (in radians).                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| math.atan (x)           | Returns the arc tangent of x (in radians).                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| math.atan2 (y, x)       | Returns the arc tangent of y/x (in radians), but uses the signs of both parameters to find the quadrant of the result. (It also handles correctly the case of x being zero.)                                                                                                                                                                                                                                                                                                                             |
| math.ceil (x)           | Returns the smallest integer larger than or equal to x.                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| math.exp (x)            | Returns the value ex.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| math.log10 (x)          | Returns the base-10 logarithm of x.                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| math.random ([m [, n]]) | This function is an interface to the simple pseudo-random generator function rand provided by ANSI C. (No guarantees can be given for its statistical properties.). When called without arguments, returns a uniform pseudo-random real number in the range [0,1). When called with an integer number m, math.random returns a uniform pseudo-random integer in the range [1, m]. When called with two integer numbers m and n, math.random returns a uniform pseudo-random integer in the range [m, n]. |
| math.sqrt (x)           | Returns the square root of x. (You can also use the expression x^0.5 to compute this value.)                                                                                                                                                                                                                                                                                                                                                                                                             |
| math.tan (x)            | Returns the tangent of x (assumed to be in radians).                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| math.tanh (x)           | Returns the hyperbolic tangent of x.                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |

you do not need to "include" it, just simply call any math function

`i=math.random()`
