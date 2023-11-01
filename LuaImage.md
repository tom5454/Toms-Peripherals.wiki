# LuaImage

## getWidth()
Returns the image width

## getHeight()
Returns the image height

## getRGB(x, y)
Returns the color of the pixel at `x` and `y` coordinates

## saveImage()
Saves the image into a ByteBuffer.
Returns the [ByteBuffer](LuaByteBuffer)

## getAsBuffer()
Returns the image pixels as an unpacked ARGB numbers

```lua
local pixels = { image.getAsBuffer() }

--values are available with pixels[x + image.getWidth() * (y - 1)]
```

## setRGB(x, y, Color)
Set the color value of the pixel at `x` and `y`  
See: [Color arguments](GPUImpl#color)

## gpuDraw()
Returns a [GPU context](GPUImpl) where output is drawn onto this image.

## free()
Removes the image from the used VRAM amount and marks the image invalid.

## ref()
Returns a string reference to the image.  
The reference is only usable on the same peripheral.  

