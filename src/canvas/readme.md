# About the Canvas Classes of the GFX Library

## Overview

Canvas classes provide framebuffer (in-memory buffer) functionality for the Arduino_GFX library. They enable fast graphics rendering by drawing to memory first, then transferring the complete image to the display in a single operation using the `flush()` method.

## How Canvas Works

### Data Flow

```
Drawing Operations → Framebuffer (RAM) → flush() → Display Hardware
```

1. **Drawing Phase**: All drawing operations (drawPixel, drawLine, fillRect, etc.) write to an in-memory framebuffer
2. **Transfer Phase**: Call `flush()` to transfer the entire framebuffer to the physical display in one bulk operation
3. **Display Update**: The physical display shows the complete frame without tearing or flicker

### Why Use Canvas?

**Advantages:**
- **Performance**: Much faster for complex scenes (single bulk transfer vs. many individual operations)
- **Quality**: Eliminates screen tearing and flicker
- **Flexibility**: Compose complex graphics off-screen before displaying
- **Animation**: Perfect for smooth animations and games

**Trade-offs:**
- **Memory**: Requires RAM for the entire framebuffer (width × height × bytes per pixel)
- **Manual Flush**: You must call `flush()` to see changes on the display

## Available Canvas Classes

### 1. Arduino_Canvas (16-bit RGB565)
- **Memory**: width × height × 2 bytes
- **Colors**: Full 16-bit color (65,536 colors)
- **Use case**: General purpose, full-color displays
- **Example**: 320×240 display = 150KB RAM

### 2. Arduino_Canvas_Indexed
- **Memory**: width × height + (palette size × 2 bytes)
- **Colors**: Up to 256 colors from a palette
- **Use case**: Reduced memory usage with acceptable color range
- **Example**: 320×240 display with 256-color palette = 75KB RAM

### 3. Arduino_Canvas_3bit
- **Memory**: width × height × 3/8 bytes (1/4 of 16-bit)
- **Colors**: 8 colors (RGB, 1 bit per channel)
- **Use case**: Significant memory savings with limited colors
- **Example**: 320×240 display = 37.5KB RAM

### 4. Arduino_Canvas_Mono
- **Memory**: width × height / 8 bytes (1/16 of 16-bit)
- **Colors**: 2 colors (monochrome)
- **Use case**: OLED displays (SSD1306, SH1106), minimal memory usage
- **Example**: 128×64 display = 1KB RAM

## Usage Example

```cpp
#include <Arduino_GFX_Library.h>

// Initialize the physical display
Arduino_DataBus *bus = new Arduino_HWSPI(16 /* DC */, 5 /* CS */);
Arduino_GFX *display = new Arduino_ILI9341(bus, 17 /* RST */);

// Create a canvas (framebuffer) that wraps the display
Arduino_Canvas *gfx = new Arduino_Canvas(320, 240, display);

void setup() {
  gfx->begin();
}

void loop() {
  // Draw to the framebuffer (fast, in memory)
  gfx->fillScreen(BLACK);
  gfx->fillCircle(160, 120, 50, RED);
  gfx->drawRect(110, 70, 100, 100, WHITE);
  
  // Transfer framebuffer to display (one bulk operation)
  gfx->flush();
  
  delay(1000);
}
```

## Canvas for Monochrome OLED Displays

Some display chips like the SSD1306 or SH1106 require a framebuffer architecture:
- They have internal memory organized as pages of bytes
- The display must receive the complete memory map
- Arduino_Canvas_Mono is designed for this purpose

The Canvas Mono class must be initialized with dimensions that match the display's internal memory organization, including:
- Width and height of the display
- Byte orientation (horizontal or vertical pages)

When rotating the canvas (90° or 270°), the logical width and height swap, but the memory organization remains the same to match the display controller's requirements.

## When NOT to Use Canvas

Canvas is not suitable when:
- **Limited RAM**: Device has insufficient memory for framebuffer (e.g., Arduino Uno with 2KB RAM)
- **Large Displays**: Display resolution is too large (e.g., 800×480 = 750KB for RGB565)
- **Simple Updates**: Only updating small portions of the screen occasionally
- **Memory-Constrained Devices**: Consider using direct rendering instead

For direct rendering (without framebuffer), simply use the display driver directly without a Canvas wrapper. Each drawing operation will immediately update the display.

## Additional Resources

For a comprehensive explanation of the framebuffer architecture and the difference between Canvas (buffered) and direct rendering, see:
- **[FRAMEBUFFER_ARCHITECTURE.md](../../FRAMEBUFFER_ARCHITECTURE.md)** - Complete guide to data flow from framebuffer to display

## See Also

- Main README: Canvas class descriptions
- Examples: PDQgraphicstest (demonstrates Canvas usage)
- Wiki: Canvas Class documentation

