## goto text / integer

The goto command is one of the most important commands for control. By giving a number, it will move to that line (*line ids can change during compile*).
By giving a text, it will go to a jump point by that name.
When given `+` followed by a number, it will move forward that amount of rows, if `-` is used instead it will go back to that amount of lines.

The first line is 1, attempting to go to line 0 will go to the first line.

### Examples

```php
foo = Hello;
goto 4;
foo = World!;
return $foo;
//Output: Hello
```

```php
foo = 10;
if(?, goto end);
foo = 0;
end:
return $foo;
//In this example if ‘?’ is true, it will return 10. When false, it will return 0.
```

A traditional for loop can be written like this:

```php
index = 0;
output = output:;
loop: if (GreaterOrEqual($index, 3), goto end);
    index++;
    output += _ + $index;
goto loop;
end: Msg($output);
//output message: output:_1_2_3
```

For advanced usage, a integer can be used as a goto target.
This script will go back 5 rows on the first iteration. when `goo` reaches `0`, the goto will go to line 1 and then go to the end jump point.
```php
if (Equals($goo, 0), goto end);
Msg($goo);
goo = -5;
foo = count:;
foo += 1;
foo += 2;
foo += 3;
foo += 4;
goo++;
goto $goo;
end:
Msg($foo);
//output message: count:1234234344
```
---
**Read more:**
* [if](https://github.com/millennIumAMbiguity/Learning-cards/wiki/If-statement)