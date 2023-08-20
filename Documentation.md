# About this project
With DirectX 12 and multithreading, this project aims to be organized.

They are structured because of the following reasons.
<br><br>

## DirectX 12 and Multithreaded Rendering
Effective resource management and multithreading are possible with DirectX 12.

### 1. Fast and efficient processing
The memory bandwidth in CPU is relatively less than that in GPU, which processes enormous amounts of data each clock. Because of this, there may occasionally be a bottleneck between CPU and GPU. Workload distribution and the design of DirectX 12 could make it better. For instance, the DirectX 12 principle allows command lists to exist in several places and be managed by various threads.
 
### 2. Resource optimization
The developer is directly able to control resources. Resource states can be managed and recycled without unnecessary transition.
 
### 3. Scheduling
Command list and Command queue can be immediately accessed when the developer need to handle them.
<br><br>

## The advantage of Task graph
DirectX 12, on the other hand, has disadvantages as mentioned above.

* Synchronization issue<br>The concurrency problem can happen when a resource can be accessed concurrently by the CPU and GPU.<br>
* Code complexity<br>The developer has to comprehend the abstracted structure of DirectX 12. When the developer uses of the API, it could be challenging.<br>
* State management problem<br>The developer has to take control over a command because the state in which the GPU is executing it is not guaranteed.<br>
* Dependency<br>In a multithreaded context, the task processing encounters the dependency. Specifically, in the rendering pipeline, it is easily carried out.<br>
 
### 1. Dependency management
When the render pass is executed in the rendering pipeline, the dependency can happen between each pass.<br>(e.g : Post-Processing must be processed after the geometry pass has been completed).

Task graph is a great strategy for dependency management.
 
### 2. Concurrency problem improvement
The different stages of the render pass in the CPU and the rendering pipeline in the GPU can be accessed because the resource is shared. The task graph ensures that tasks are in the proper order to prevent the concurrency problem.
 
### 3. Legibility
Their role is ensured by the task. It reduces modification and it is more extended.
 
***

# How to detect memory leaks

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

Now we use the memory snapshot. I recommend you verify Visual studio document.
> <https://learn.microsoft.com/en-us/visualstudio/profiling/memory-usage?view=vs-2022>

Selected the "Memory Usage" mode and made a memory snapshot of when we think it has trouble.<br>We are able to choose and detect the snapshot where it was called.<br>Additionally, in the heap contents, we can view the native heap. From the left, "Object type", "Count", and "Size(bytes)".<br>And it contrasts with the dump data that we verified.<br>There are several ways to check for memory leaks. However, in this case, we are comparing the memory size between the dump data and the native heap size.

![image](https://github.com/popoory67/DX12_Rendering/assets/14798802/b8acd030-f154-4f26-abba-5c2bff1b02af)

In the results, we know that four instances had a problem with the memory leak.
