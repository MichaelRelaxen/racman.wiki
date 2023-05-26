## Limitations
All reads and writes to the game performs network operations. Keep in mind how often you make network requests, because it can highly impact the performance of your automations. The game itself will normally not slow down no matter how many operations you make, but each network operation blocks your code until the operation is done and usually takes about 0.5ms to 2ms. In practice, this means there's a limit to how many memory operations you can make in 1 tick cycle (16ms). 
> If your `OnTick`-function takes more than 16ms to run, all subsequent calls to the tick-function will be skipped. However, the `ticks`-argument is always incremented by 1, even if the call to it is skipped.  

## Using Ratchetron to read and write memory
Ratchetron is the API we use to perform memory operations on the PS3 in RaCMAN. It's a C# class exposed to Lua and can be used in Lua without much fuss. 

### Reading memory
```lua
Ratchetron::ReadMemory(process_id, address, size)
```
You can get the process ID of the currently running game by using the globally exposed variable `GAME_PID`. For `address` and `size` you specify the address of where to read and the amount of bytes to read, respectively. 

### Writing memory
```lua
Ratchetron::WriteMemory(process_id, address, size, bytes)
```
Writing memory is similar to reading memory in the first 3 arguments. The last argument takes a C# byte array, you can turn a Lua `table` into a C# byte array by using the function `ba(lua_table)`.

### Making the data useful
C# byte arrays aren't super useful to work with in Lua so there are a couple of helpful conversion functions exposed to Lua you can use to convert byte arrays to useful data types.  
`bytestoint(bytes)` – Converts C# byte array to a number.  
`bytestofloat(bytes)` – Converts C# byte array to a floating point number.  
`inttobytes(number, size)` – Converts a number to a C# byte array with the given size.  
`floattobytes(number)` – Converts a floating point number to a 4-length C# byte array. 

## Endianness
The PS3 uses big-endian and that's what's returned with the Ratchetron APIs, but if you use the convenience conversion functions you shouldn't need to think about it.  

## Subscribing to memory
The `subscribe_memory` function allows you to register a callback function to be called whenever the value of a specified memory address changes.

The function takes in three arguments:

`address`: the memory address to monitor  
`size`: the number of bytes to monitor  
`callback`: a Lua function that will be called whenever the memory changes. The function will be passed a single argument, which is a byte array containing the new value of the memory.  
  
The function uses the SubMemory method of the Ratchetron class, passing it the process ID of the currently running game, the memory address to monitor, the number of bytes to monitor and the callback function. The callback function is passed the new value of the memory as a byte array, which is passed to the Lua function as a parameter.

To use this function in your Lua code, you can call it like this:

```lua
local sub_id = subscribe_memory(address, size, callback)
```
where address is the memory address to monitor, size is the number of bytes to monitor, and callback is the Lua function that should be called when the memory changes.

**Note: Remember to unsubscribe when you're done with it or in `OnUnload()` using `Ratchetron:ReleaseSubID(sub_id)`.**  
If you don't release the memory subscription, the user's PS3 is going to keep that in memory until their PS3 is restarted, leading to a memory leak. 