## Which functions or parts of the code is a priority for matching or reversing?
This is entirely up to what you are interested in matching. 

That said, the most helpful thing tends to be symbol recovery. This consists mostly of reverse engineering in Ghidra and looking at already matched code to figure out sizes and types of struct fields and what the fields are used for. Once there's enough information about usage of a field, it'll often be possible to come up with a good, semantic name for it. The same applies to function names.

The other is matching functions. There are a bunch of functions where most if not all symbols are recovered. Unmatched functions with names other than `func_[address]` or functions where enough symbols are recovered to be able to make up good names for the functions tends be to good candidates for matching.

However, all of this is a bit of a balancing act. Matching functions where symbols aren't mostly recovered can help aid reversing and symbol recovery through making the logic more clear. The same way, reversing and symbol recovery helps making matching easier since good, semantic names will make it easier to understand the purpose of functions.

As an example, the following function would generally be a bad candidate to match:
```c
void func_800939A0(void) {
    D_80059171 = FieldScriptVMGetArgument(1);
    D_800ADB64 = 0x4;
    D_800B00C0 = 1;
    D_8004F350++;
    g_FieldScriptVMCurActor->scriptInstructionPointer += 3;
}
```
The reason for this is that the function is very short and simple. All the globals used have no recovered names, which makes it very difficult to give the function a good, semantic name. Since the function is so simple in it's logic, it generally won't add much value to reversing and symbol recovery efforts since Ghidra already does a good job at decompiling the logic of simple functions like this. As such, it would generally be better to match functions which already has semantic names recovered.