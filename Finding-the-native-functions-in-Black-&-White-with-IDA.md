# Finding the native functions in Black & White with IDA

## 1. Preface

Native functions are stored in an array of struct. Each item contains the following fields:
1. the pointer to the function implementation
1. the number of input parameters (removed from the stack)
1. the number of output parameters (added to the stack)
1. an unknown value (0 or 1)
1. the name of the function as a null terminated string in a 128 byte buffer

This array is located in the data section of the main executable.
The few first items are already initialized in the compiled program, the rest is initialized
at runtime. To get the complete list, we have to extract it after it is initialized.


## 2. High level procedure

We have to find the point in the code where the array has been completely initialized. To do
this, we will find one of the known function names in the data section, and will set an hardware
breakpoint at its address, so that when the program will read the name to copy it into the array,
it will block at some point of the initialization code. We will then let the initialization code
run till the end, so the whole array will be initialized. From the initialization code we will
get the address of one item in the array, and will go back until the first item. Then we will
format the raw data as an array of struct to export it in a readable form.


## 3. Detailed steps

1. Open IDA and load runblack.exe

1. menu View/Open subtypes/Local types

   2.1) right click, "Insert...", insert the following and confirm:

    ```c
    struct NATIVE_FUNCTION {
        DWORD pointer;
        DWORD stackIn;
        DWORD stackOut;
        DWORD unknown;
        char  name[128];
    };
    ```

1. open View/Open subtypes/Structures

   3.1) right click, "Add structure type..."

   3.2) select NATIVE_FUNCTION, press Ok

   3.3) expand the structure just added

   3.4) right click the "name" field, select "String", press Ok

4. goto "IDA View-A"

   4.1) menu Search/Sequence of bytes...

   4.2) enter the name of a known native function (i.e. GET_POSITION) within double quotes;  
	 select UTF-8 and click Ok;  
	 you must be sure that the found string is just a standalone string, i.e. it is followed by a null and another string (no long sequence of nulls), otherwise search for another function

   4.3) set an hardware breakpoint

1. menu Debugger/Start process

   5.1) wait for the hardware breakpoint

   5.2) press F5 to convert to pseudocode

   5.3) set a breakpoint on the last statement (return) of the current function

   5.4) press F9 to continue the execution until the breakpoint

   5.5) scroll up to the first instruction that writes to MEMORY

   5.6) double click the target memory address

   5.7) scroll up until you find the sequence of bytes "NONE" (which is the first native function)

   5.8) you have to select the line at 16 bytes before the function name (it should have some label)

   5.9) menu Edit/Structs/Struct var...

   5.10) select NATVE_FUNCTION and press Ok

   5.11) right click, select "Array..."

   5.12) enter a proper array size. It must be at least the number of native functions you expect.  
	  For BW1 is 464; press Ok.  
	  Now the raw data is displayed as an array of the above struct, which is easy to read.

   5.13) menu Edit/Export data

   5.14) select initialized C variable, select an output file and press Export

   5.15) menu Debugger/Terminate process

The result will look like:

```c
NATIVE_FUNCTION stru_C0DB98[464] =
{
  { 0u, 0u, 0u, 0u, "NONE" },
  { 7260400u, 3u, 0u, 0u, "SET_CAMERA_POSITION" },
  { 7260576u, 3u, 0u, 0u, "SET_CAMERA_FOCUS" },
  ...
}
```

This can be embedded in a naive C program to format the array as a csv table.
