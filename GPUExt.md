# GPU Peripheral
See: [GPUImpl](GPUImpl) for all of the available functions
GPU peripheral specific functions:
 
## refreshSize()
Detects and reloads all of the connected screens. Recommended to call at the start of the program

## setSize(resolution)
Sets the resolution for all of the individual screen blocks

## getSize()
Returns the screen size, in pixels, in blocks and the resolution multiplier

### sync()
Update all of the screens from the internal buffer.

## Events

### tm_monitor_touch
Params: x, y, sneaking  
Player clicked on the monitor