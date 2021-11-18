The Terminal is a tool that can help you to interact with the system and try out commands.<br>
It can be opened from the main menu. To use the Terminal, just type in the command you want to execute and press enter.<br>
For available commands, see [Reference](https://github.com/millennIumAMbiguity/Learning-cards/wiki/Reference).

Written commands are marked by a `>` symbol in the beginning of the line.<br>
returns begins with <code>Output: </code>.

![image](https://cdn.discordapp.com/attachments/339937717343223809/910706596160602173/t2lgyVx.png)

The console accepts a few arguments specific to the terminal. to separate arguments use  the `|` symbol and for sub-arguments use `:`.

Available arguments:

Argument | Description | required sub-arguments | alternative argument names
--- | --- | --- | ---
file | Specifies the input to be a path | 0 | path
argument | Specifies the script execution argument | 1 | arg, args, arguments
show compile | Returns the compiled code. | 0 | showcompile, compile


## Examples

```
>arg: Hello | return ? + _World!;
Output: Hello_World!
```

```
>compile | arg: test | return ? + 3 * 4;
return Add(?, Multiply(3, 4))
```

Worth to mention is that variables can be created and written to from the terminal.

```
>my_var = hello;
>return $my_var;
Output: hello
```