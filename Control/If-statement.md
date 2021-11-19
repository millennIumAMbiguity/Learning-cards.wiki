## If( boolean, command, command *optional* )

The If statement is a function that executes a instruction based on a condition.

When passed **two** arguments,<br>
the first argument is the condition and the second is the instruction to be executed if the condition is true.

When passed **three** arguments,<br>
the first argument is the condition, the second is the instruction to be executed if the condition is true, and the third is the instruction to be executed if the condition is false.

The following example shows an if statement that checks if the value of the input `?` is true.
If it is, `my_var` will be set to `10`. If it is not, the `goto` command will jump over the `my_var = 10;` instruction making `my_var` remain assigned to `5`.

```
my_var = 5;
"If(?, goto 4);
my_var = 10;
return $my_var;
// outputs: 
//    ? == true:  5;
//    ? == false: 10;
```

---
**Read more:**
* [goto](https://github.com/millennIumAMbiguity/Learning-cards/wiki/goto).