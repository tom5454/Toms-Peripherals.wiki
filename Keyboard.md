# Keyboard

## setFireNativeEvents(value)
The value is computer specific, and it is false by default.  
If it is false: all events are prefixed with `tm_keyboard_` and the first parameter is the peripheral name.
If it is true: it matches the default terminal events, works with the builtin `monitor` program.

## Events
If it is false: all events are prefixed with `tm_keyboard_` and the first parameter is the peripheral name.
Example: `{"tm_keyboard_key", "tm_keyboard_1", 28, false}`, `{"key", 28, false}`.

### portable_connect
Params: connection unique id.  
Fired when a portable keyboard is connected (screen is open and the player can type)

### portable_disconnect
Params: connection unique id.  
Fired when a player closes the portable keyboard screen.  
The unique id matches between the two.

### paste
Matches the default `paste` event
Params: content

### key
Matches the default `key` event
Params: key id, is repeating

### key_up
Matches the default `key_up` event
Params: key id

### char
Matches the default `char` event
Params: typed character

### terminate
Matches the default `terminate` event
Terminates the currently running program if fireNativeEvents is true.

### shutdown
Triggered on the shutdown key combination, special handling is required.

### reboot
Triggered on the reboot key combination, special handling is required.

## Monitor Events
On CC: Tweaked Advanced Monitors it can trigger a `montor_touch` event by left clicking on a monitor while the keyboard screen is open.  
On Bitmap Monitors: Triggers matching mouse events with one pixel accuracy.  
These events are not effected by the fireNativeEvents settings, and are fired from the monitor itself, not from the keyboard peripheral.

## Bitmap monitor events
[GPU](https://github.com/tom5454/Toms-Peripherals/wiki/GPUExt)

### tm_monitor_mouse_click
Params: x, y, button  
X, Y values in pixels
Button: Mouse button id (1: left, 2: right, etc)  
Mouse clicked

### tm_monitor_mouse_up
Params: x, y, button  
Mouse button released

### tm_monitor_mouse_scroll
Params: x, y, direction  
Mouse wheel scrolling

### tm_monitor_mouse_move
Params: x, y  
Mouse pointer moved to a different pixel

### tm_monitor_mouse_drag
Params: x, y  
Mouse pointer moved to a different pixel while holding a button

### tm_monitor_mouse_enter
Params: x, y  
Mouse entered the screen space (player looking at the monitor)

### tm_monitor_mouse_exit
Params: x, y  
Mouse left the screen space (player closed the keyboard screen, or looked away)
X, Y: last valid mouse position
