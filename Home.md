# How to detect memory leaks.

## Heap
In the case of heap memory, we can utilize the memory snapshot in Visual studio.<br>To begin using it, we need to first set up the code as shown below if we use the memory dump.

```
#if defined(DEBUG) | defined(_DEBUG)
    _CrtSetDbgFlag(_CRTDBG_ALLOC_MEM_DF | _CRTDBG_LEAK_CHECK_DF);
#endif
```

After then, we enter the program on debug mode.<br>We can view a memory dump in the output window if the program reaches the end.<br>Here is an example dump.
```
Detected memory leaks!
Dumping objects ->
{166} normal block at 0x00000199BBDC63F0, 40 bytes long.
 Data: <H               > 48 F9 AB D6 F7 7F 00 00 F0 87 DF BB 99 01 00 00 
{165} normal block at 0x00000199BBDF87F0, 32 bytes long.
 Data: <xP              > 78 50 AC D6 F7 7F 00 00 01 01 00 00 00 00 00 00 
{164} normal block at 0x00000199BBD9C640, 64 bytes long.
 Data: <H     z>v    ! >> 48 AF BC 9A F2 D7 7A 3E 76 83 0D F4 F5 21 94 3E 
{163} normal block at 0x00000199BBDC8370, 16 bytes long.
 Data: <p       @       > 70 FA AB D6 F7 7F 00 00 40 C6 D9 BB 99 01 00 00 
Object dump complete.
```

Now we use the memory snapshot. I recommend you verify Visual studio document.<br><https://learn.microsoft.com/en-us/visualstudio/profiling/memory-usage?view=vs-2022>

Selected the "Memory Usage" mode and made a memory snapshot of when we think it has trouble.<br>We are able to choose and detect the snapshot where it was called.<br>Additionally, in the heap contents, we can view the native heap. From the left, "Object type", "Count", and "Size(bytes)".<br>And it contrasts with the dump data that we verified.<br>There are several ways to check for memory leaks. However, in this case, we are comparing the memory size between the dump data and the native heap size.

![image](https://github.com/popoory67/DX12_Rendering/assets/14798802/b8acd030-f154-4f26-abba-5c2bff1b02af)

In the results, we know that four instances had a problem with the memory leak.
