[**<<<**](../README.md)
# Reference

---
### Shortcuts
* [**File structure**](file structure.md)
* [**Structure**](#Structure)
* [**Data**](#Data)
* [**Control**](#Control)

## Structure

---
instruction | short description | description
:---:|----------------------|---
[?](Structure/get-argument.md) | get argument         | On execution, will be replaced by the argument.
  $  | get variable         | Informs the code that the following name is of type variable.
  =  | assign variable      | Assigns a value to a variable or set target to new object of with name or index.
 +=  | append to variable   | Appends a value to a variable or joins a string.
 -=  | remove from variable | Removes a value from a variable.
  ,  | separator            | Separates parameters in function calls.
 //  | comment              | Explanatory notes embedded within the code.
 .   | dot                  | Provides access to an object's methods and data.
 []  | array access         | The array access operator is used to specify a location within an array.
  ;  | semicolon            | Separates instructions.
 NaN | default value        | Used when nothing is used as parameter or when nothing is returned.

## Data

---
instruction | short description | description
:---:|----------------------|---
**Primitive**               |
 var | variable             | A variable is a named location in memory, can be ether text or a number.
**Composite**               |
players | array             | Array containing all player classes.
layout  | array             | Array containing all the created UI elements.

## Control

---
instruction | short description | description
:---:|----------------------|---
**Conditionals**            |
 if  | if statement         | Allows the program to make a decision about which code to execute.