## Objectives
- Shorten training period for new developers or reviewers
- To make a consistent sight of the code
- Reduce time for debugging, code reviewing
- Prevent careless mistakes

Details and sources are presented in the last chapter.

## Nitrokey's Coding Styles

#### Code safety

To achieve safety and speed in implementation, please follow these rules:
- Avoid variable length arrays (VLAs)
- Avoid str* family functions (use mem* family instead)
- Check memory bounds for memcpy/memmove functions 
- Avoid undefined behavior (eg. value overflow, underflow - be specific)
- Do not initialize variable in case statement
- Always initialize variables with a known value
- Use `sizeof()` where possible
- Fix all compilation warnings, set highest warning level possible

#### Brackets
Use brackets also when it is clear with no brackets for the compiler, it raises the readability:
- Not ok `if(old_time <= new_time_minutes || old_time == 0xffffffff)`
- Ok `if ((old_time <= new_time_minutes) || (old_time == 0xffffffff))`

#### Pointer arithmetic
Avoid pointer arithmetic:
- Not OK `*((u8 *)(report + DATA))`
- OK `report[DATA]`

#### Comments
Make comments:
- Put a standard header at the beginning of each function.
- At `IF, ELSE, CASE` points when it is not clear what happens, think that reviewers could be very blind or stupid.
- For defines (describe their need and range)
- For #endif, put a comment to which `#ifdef` it corresponds to

#### Symbols' names
Give informative names (functions, variables, defines, ..) for:
- Variables `StickConfiguration_st.NewSDCardFound_u8`
- Function `WriteAESStorageKeyToUserPage`
- Not for counting variables like `i` `(for (i=0;i<MaxCount_u32;i++))`
- Prefix with `out_` all outgoing variables, which are meant to be read after the successful execution
- Avoid abbreviations
- Use the same names, as written in the specification you are implementing to, e.g. `user_presence` instead of `up`

Use defines for a constant, give it an informative name
- OK `#define PWS_LOGINNAME_LENGTH   20`

#### Source code format
Agree on used white space format and indentation program. Use it before committing/merging each contribution.

##### Indentation
Indentation rules:
- Indent every code body. This includes: `If, else, for, while, do, struct` and `function` bodies.
- For indentation use 4 space characters. Most editors can configure the `<TAB>` key to insert an amount of spaces. Avoid using "raw" <TAB> because it is interpreted differently by different editors.

##### Spacing
Spacing rules:
- Use space to separate operators from operands (yields more readable code).
    * Not OK: `slot_no=slot_no&0x0F;`
    * OK: `slot_no = slot_no & 0x0F;`
- Use space after comma to separate function arguments
    * Not OK: `flashc_memcpy ((void*)WritePointer_pu8,p,PWS_SLOT_LENGTH,TRUE);`
    * OK: `flashc_memcpy ( (void*)WritePointer_pu8, p, PWS_SLOT_LENGTH, TRUE );`
- In general use space whenever you feel that it will help with readability. Separating elements visually instead of stacking them altogether is very helpful.
For example: 
- `test_byte    =  12345;`
- `test_word_1  =   1234;`



#### Further reading
- Further C hints: <http://users.ece.cmu.edu/~eno/coding/CCodingStandard.html>
- Kernel safe rules: https://developers.slashdot.org/story/18/09/01/2311248/how-linuxs-kernel-developers-make-c-less-dangerous
- Git handling: https://github.com/Nitrokey/nitrokey-app/blob/master/CONTRIBUTING.md

#### Anti-patterns
- https://github.com/Droogans/unmaintainable-code