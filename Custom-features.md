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

# String passing
_(Will be available from version 0.9)_

Immediate strings can now be assigned to variables or passed as parameters to scripts, and then be converted back to be used in statements which expect a string.

To assign a string to a variable use the `variable` operator:
```pascal
MyVar = variable "My immediate string"
```

To use a variable in a statement which expects a string use the `string` operator:
```pascal
say string MyVar
```