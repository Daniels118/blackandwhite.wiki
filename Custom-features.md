# Annotations

Annotations are used to alter the compiler behaviour, for example to produce code which is smaller or faster than it would be with the original compiler.  
They must be placed on the line before the one which you want to alter, and must be introduced by `//@`, so they appears as comments to compilers which doesn't support annotation. This means that your code would still be compatible with other compilers, but it won't be optimized.

## `@noyeld`

This annotation prevents the compiler from coding instructions that would suspend the execution of the task to allow other tasks to run (context switch), resulting in code which runs faster than normal. This must be used with extreme care with loops, because preventing task suspension within long running loops would freeze the game.

This annotation can be used right before instructions `start` and `while`.

Example:
```pascal
i = 0
//@noyeld
while i < 10
    // do something
    i++
end while
```

## `@intmath(on|off)`
_Available since version 0.10 b_

Despite the LHVM is capable of doing both floating point and integer operations, the original CHL language only supported floating point arithmetics.
This annotation allows to enable or disable the usage of integer arithmetics in a whole script, or in a section of code.
The reason why int maths isn't just enabled everywhere is that the original scripts abused the lack of int maths to economize the use of a few parentheses (enabling int maths would change operator precedence in some cases).

You can turn on int maths at script level by coding `@intmath(on)` on the line before `begin script`, or you can turn on at any point in the script after the `start` statement. If for some reason you want to disable int maths, just code a `@intmath(off)`.

Int maths is always disabled at the end of a script, even if you don't explicitly set it to `off`.

Example:
```pascal
create with angle 0.0 and scale 1.0 SCRIPT_OBJECT_TYPE_FEATURE FEATURE_INFO_OLD_4 + 2 at [1925,2495]
```

## Loosely typed variables

In the following example an integer expression is assigned to the variable *MyVar*. Please note that the `int` keyword only tells the compiler to treat the variable as integer, no conversion instruction is coded in the compiled program like it would happen using `constant` and `variable` statements.
The same variable is then used to store a float value.
```pascal
//@intmath(on)
begin script Test
    MyVar = 0
start
    int MyVar = FEATURE_INFO_OLD_4 + 2
    create with angle 0.0 and scale 1.0 SCRIPT_OBJECT_TYPE_FEATURE int MyVar at [1925,2495]
    MyVar = 0.5
    wait until MyVar seconds
end script Test
```

## Strongly typed variables
_Available since version 0.10 b_

In the following example the variable *ObjType* is declared as integer, so all operations involving that variable are carried on as integer arithmetics, without having to specify the `int` keyword anymore. The variable cannot be used to store other datatypes.
```pascal
//@intmath(on)
begin script Test
    int ObjType = 0
start
    ObjType = FEATURE_INFO_OLD_4 + 3
    create with angle 0.0 and scale 1.0 SCRIPT_OBJECT_TYPE_FEATURE ObjType at [1925,2495]
end script Test
```

# String passing
_Available since version 0.9_

Immediate strings can now be assigned to variables or passed as parameters to scripts, and then be converted back to be used in statements which expect a string.

To assign a string to a variable use the `variable` operator:
```pascal
MyVar = variable "My immediate string"
```

To use a variable in a statement which expects a string use the `string` operator:
```pascal
say string MyVar
```

# Variadic functions
_Available since version 0.10 b_

The LHVM uses a stack to pass parameters to called scripts. By default, the caller must *push* as many values as the number of parameters found in the called script declaration, and the called script will *pop* the same amount of values in the local parameters.

By altering the compiler behaviour, we can leave an arbitrary number of values on the stack, and *pop* them during script execution.

A variadic function must be declared as follow:
```pascal
begin script MyScript(fixedArg0, fixedArgN, int argc, int...argv)
```
There can be any number of fixed parameters before `argc`. `argv` can be declared using any datatype.

The variable `argv` is just a placeholder, it must never be used. The script must use the expression `va_arg` to retrieve the next value from the stack.  
`va_arg` should be called at most `argc` times. If you try to get more values than actually are on the stack, it will result as zero.

## Char sequences

Coming soon...

## Packed strings

Coming soon...
