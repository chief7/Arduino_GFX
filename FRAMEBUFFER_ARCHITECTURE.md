# Arduino_GFX Framebuffer Architecture

## Overview

This document explains how the Arduino_GFX library transfers data from memory (framebuffer) to the physical display, and the relationship between direct drawing methods and Canvas-based rendering with `flush()`.

## Two Rendering Approaches

The Arduino_GFX library supports two fundamentally different approaches for rendering graphics:

### 1. Direct Display Rendering (No Framebuffer)

Direct rendering writes graphics data immediately to the display hardware as each drawing operation is performed.

**How it works:**
- Drawing methods (e.g., `drawPixel()`, `drawLine()`, `fillRect()`) write directly to the display controller
- Each operation sends data through the data bus (SPI, Parallel, etc.) to the display immediately
- No intermediate memory buffer is used

**Example:**
```cpp
// Initialize display (e.g., ILI9341)
Arduino_DataBus *bus = new Arduino_HWSPI(DC_PIN, CS_PIN);
Arduino_GFX *gfx = new Arduino_ILI9341(bus, RST_PIN);

gfx->begin();
gfx->fillScreen(BLACK);
gfx->drawPixel(10, 10, RED);      // Immediately sent to display
gfx->fillRect(20, 20, 50, 30, BLUE); // Immediately sent to display
```

**Data flow:**
```
Application Code
    ↓
Drawing Methods (drawPixel, fillRect, etc.)
    ↓
writePixelPreclipped() / writeFillRectPreclipped()
    ↓
writeAddrWindow() - Set display memory address range
    ↓
Data Bus (write16, writeRepeat, etc.)
    ↓
Display Controller (ILI9341, ST7789, etc.)
    ↓
Physical Display
```

**Advantages:**
- Low memory usage - no framebuffer required
- Suitable for resource-constrained devices
- Immediate visual feedback

**Disadvantages:**
- Slower performance for complex scenes (multiple bus transactions)
- No ability to manipulate the entire screen before displaying
- Potential for screen tearing or flicker

### 2. Canvas-Based Rendering (Framebuffer)

Canvas rendering uses an in-memory framebuffer where all drawing operations are performed, then the entire buffer is transferred to the display at once using `flush()`.

**How it works:**
- A Canvas object allocates memory for a complete framebuffer (width × height × bytes per pixel)
- Drawing operations write to this in-memory buffer
- The `flush()` method transfers the entire framebuffer to the display in one or more bulk operations
- Canvas wraps an underlying display driver for the final output

**Example:**
```cpp
// Initialize display
Arduino_DataBus *bus = new Arduino_HWSPI(DC_PIN, CS_PIN);
Arduino_GFX *display = new Arduino_ILI9341(bus, RST_PIN);

// Create canvas (framebuffer)
Arduino_Canvas *gfx = new Arduino_Canvas(320, 240, display);

gfx->begin();
gfx->fillScreen(BLACK);           // Writes to framebuffer
gfx->drawPixel(10, 10, RED);      // Writes to framebuffer
gfx->fillRect(20, 20, 50, 30, BLUE); // Writes to framebuffer
gfx->flush();                     // Transfer entire framebuffer to display
```

**Data flow:**
```
Application Code
    ↓
Canvas Drawing Methods
    ↓
Framebuffer (in-memory uint16_t array)
    ↓
flush() method called
    ↓
draw16bitRGBBitmap() on output display
    ↓
writeAddrWindow() + bulk pixel transfer
    ↓
Data Bus
    ↓
Display Controller
    ↓
Physical Display
```

**Advantages:**
- Much faster for complex scenes (single bulk transfer)
- Eliminates screen tearing/flicker
- Allows off-screen manipulation before display
- Better for animations and games

**Disadvantages:**
- High memory usage (e.g., 320×240×2 = 150KB for 16-bit color)
- Not suitable for very large displays or memory-constrained devices
- Must call `flush()` to see changes

## Canvas Implementation Details

### Canvas Types

The library provides several Canvas variants optimized for different memory requirements:

1. **Arduino_Canvas** - Full 16-bit color (RGB565)
   - 2 bytes per pixel
   - Full color fidelity
   - Memory: width × height × 2 bytes

2. **Arduino_Canvas_Indexed** - Indexed color with palette
   - 1 byte per pixel + palette
   - Half the memory of full color
   - Up to 256 colors

3. **Arduino_Canvas_3bit** - 3-bit color
   - 1/4 the memory of 16-bit
   - Limited color palette

4. **Arduino_Canvas_Mono** - Monochrome
   - 1 bit per pixel
   - 1/16 the memory of 16-bit
   - Perfect for OLED displays like SSD1306

### The flush() Method

The `flush()` method in Canvas classes is responsible for transferring the framebuffer content to the physical display.

**Arduino_Canvas::flush() implementation:**
```cpp
void Arduino_Canvas::flush(bool force_flush)
{
  if (_output)
  {
    _output->draw16bitRGBBitmap(_output_x, _output_y, _framebuffer, WIDTH, HEIGHT);
  }
}
```

**What happens during flush():**
1. The entire framebuffer is treated as a bitmap
2. `draw16bitRGBBitmap()` is called on the output display driver
3. The display driver sets the address window for the entire canvas area
4. Pixels are bulk-transferred through the data bus
5. The display updates to show the new content

### Bitmap Drawing Methods

The library provides various bitmap drawing methods that can work with or without a Canvas:

**With Direct Display:**
- Bitmap methods (`draw16bitRGBBitmap()`, `draw24bitRGBBitmap()`, etc.) immediately transfer bitmap data to display
- Each bitmap draw is a separate bus transaction

**With Canvas:**
- Bitmap methods write to the framebuffer
- Multiple bitmaps can be composited before `flush()`
- Single bulk transfer to display when `flush()` is called

### When flush() is NOT needed

The `flush()` method is **only** relevant for Canvas-based rendering. For direct display rendering:
- The base `Arduino_GFX::flush()` is an empty function (does nothing)
- Display drivers like `Arduino_ILI9341` inherit this empty implementation
- Drawing operations already update the display immediately

## Performance Considerations

### Direct Display Performance

**Typical operation time:**
- Single pixel: ~50-200µs (depends on SPI speed and bus type)
- Fill rectangle: Time proportional to area (each pixel sent individually or using hardware fill)
- Full screen fill: 10-100ms typical

**Optimization:**
- Use `writeFillRect()` instead of individual pixels when possible
- Use hardware acceleration features when available
- Increase SPI/bus speed

### Canvas Performance

**Typical operation time:**
- Drawing to framebuffer: Very fast (direct memory write, < 1µs per pixel)
- Full flush: 10-50ms typical (depends on resolution and bus speed)

**Optimization:**
- Only call `flush()` when frame is complete
- Use `flushQuad()` for half-resolution output (faster but lower quality)
- Consider partial updates if supported by your workflow

## Memory Requirements

### Display Memory (Direct Rendering)
- Display driver memory only (no additional RAM)
- ~0 bytes for framebuffer

### Canvas Memory (Framebuffer)

Common display sizes:
- 128×64 monochrome: 1KB (Arduino_Canvas_Mono)
- 128×128 RGB565: 32KB (Arduino_Canvas)
- 240×240 RGB565: 112.5KB (Arduino_Canvas)
- 320×240 RGB565: 150KB (Arduino_Canvas)
- 480×320 RGB565: 300KB (Arduino_Canvas)

**ESP32 typically supports:**
- Up to 320KB of usable RAM for framebuffer
- Larger displays require external PSRAM

**Arduino Uno/Nano:**
- Only 2KB RAM total
- Canvas not practical for most displays
- Use direct rendering

## Use Case Recommendations

### Use Direct Display Rendering When:
- Memory is very limited (< 32KB RAM)
- Display is very large (> 480×320)
- Simple UI with few updates
- Immediate visual feedback is critical
- Static content or slow-changing graphics

### Use Canvas Rendering When:
- Sufficient RAM available
- Smooth animations required
- Complex scenes with many elements
- Game development
- Eliminating screen tearing is important
- Rapid partial screen updates

## Code Examples

### Example 1: Direct Display (Immediate Mode)

```cpp
#include <Arduino_GFX_Library.h>

Arduino_DataBus *bus = new Arduino_HWSPI(16 /* DC */, 5 /* CS */);
Arduino_GFX *gfx = new Arduino_ILI9341(bus, 17 /* RST */);

void setup() {
  gfx->begin();
  gfx->fillScreen(BLACK);
}

void loop() {
  // Each operation immediately updates the display
  gfx->fillCircle(120, 160, 30, RED);
  delay(1000);
  gfx->fillCircle(120, 160, 30, BLUE);
  delay(1000);
}
```

### Example 2: Canvas Rendering (Buffered Mode)

```cpp
#include <Arduino_GFX_Library.h>

Arduino_DataBus *bus = new Arduino_HWSPI(16 /* DC */, 5 /* CS */);
Arduino_GFX *display = new Arduino_ILI9341(bus, 17 /* RST */);
Arduino_Canvas *gfx = new Arduino_Canvas(320, 240, display);

void setup() {
  gfx->begin();
}

void loop() {
  // All operations write to framebuffer (very fast)
  gfx->fillScreen(BLACK);
  gfx->fillCircle(120, 160, 30, RED);
  gfx->drawRect(100, 140, 40, 40, WHITE);
  
  // Single bulk transfer to display
  gfx->flush();
  delay(1000);
  
  // Next frame
  gfx->fillScreen(BLACK);
  gfx->fillCircle(120, 160, 30, BLUE);
  gfx->drawRect(100, 140, 40, 40, WHITE);
  gfx->flush();
  delay(1000);
}
```

### Example 3: Sprite Animation with Canvas

```cpp
#include <Arduino_GFX_Library.h>

Arduino_DataBus *bus = new Arduino_HWSPI(16 /* DC */, 5 /* CS */);
Arduino_GFX *display = new Arduino_ILI9341(bus, 17 /* RST */);
Arduino_Canvas *gfx = new Arduino_Canvas(320, 240, display);

int x = 0;

void setup() {
  gfx->begin();
}

void loop() {
  // Clear framebuffer
  gfx->fillScreen(BLACK);
  
  // Draw animated sprite at new position
  gfx->fillCircle(x, 120, 20, RED);
  gfx->drawCircle(x, 120, 25, WHITE);
  
  // Update display once per frame
  gfx->flush();
  
  // Move sprite
  x = (x + 5) % 320;
  delay(16); // ~60 FPS
}
```

## RGB Panel Displays (Special Case)

RGB panel displays (like ESP32-RGB) use a special architecture:
- Display has its own hardware framebuffer in the display panel
- RGB interface continuously refreshes from this buffer
- Can optionally use `auto_flush` mode for automatic updates
- Or manual control with `flush()` for frame-synchronized updates

```cpp
Arduino_ESP32RGBPanel *rgbpanel = new Arduino_ESP32RGBPanel(/* pins */);
Arduino_RGB_Display *gfx = new Arduino_RGB_Display(
  480, 480, rgbpanel, 0 /* rotation */, true /* auto_flush */);
  
// With auto_flush=true, flush() is called automatically after each draw
// With auto_flush=false, manual flush() required
```

## Summary

- **Direct Display**: Drawing operations immediately update the physical display. No `flush()` needed or used.
- **Canvas**: Drawing operations update an in-memory framebuffer. Call `flush()` to transfer to physical display.
- **Bitmap Methods**: Work with both approaches - immediately display (direct) or composite in framebuffer (canvas).
- **Choose based on**: Available memory, performance requirements, and visual quality needs.

The architecture is designed to be flexible, allowing developers to choose the best approach for their specific hardware and application requirements.
