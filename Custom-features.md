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

Coming soon...

# Char sequences

Coming soon...

# Packed strings

Coming soon...
