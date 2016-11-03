[->>> Threaded Rendering in Official Website <<<-](https://docs.unrealengine.com/latest/INT/Programming/Rendering/ThreadedRendering/index.html)
## <font color="red">Game Thread and Rendering Thread </font> 
   * The entire renderer operates in its own thread that is a frame or two behind the game thread 
   * So, when reading and writing every memory, we should be carefully avoid __race conditions__ 

## Inter-thread Communication 
### Asynchronous 
   * Game Thread -> Rendering Thread 

        ENQUEUE_UNIQUE_RENDER_COMMAND_XXXPARAMETER

   * Rendering Thread -> Game Thread 

        FRenderCommandFence::BeginFence();
        FRenderCommandFence::Wait(bool); 
        GetNumPendingFences();

### Blocking 
   * Game Thread 

        FlushRenderingCommands(); 

### Rendering resources 
   * Rendering Thread 

        FRenderResource::InitResource(); 
        FRenderResource::ReleaseResource();

   * Game Thread 

        BeginInitResource(); 

