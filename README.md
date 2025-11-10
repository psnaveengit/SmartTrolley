# SmartTrolley

An embedded system project for an intelligent shopping trolley with a graphical touchscreen interface, built on the STM32F407VGT6 microcontroller platform.

## 📋 Overview

SmartTrolley is a firmware application designed for smart shopping cart systems that provides an interactive touchscreen interface for enhanced shopping experiences. The project leverages the powerful STM32F4 ARM Cortex-M4 microcontroller combined with the LVGL (Light and Versatile Graphics Library) to deliver a responsive and modern user interface on an ILI9341-based TFT display with XPT2046 touch controller.

## ✨ Features

- **Touchscreen Interface**: Interactive GUI with touch input support via XPT2046 resistive touch controller
- **High-Performance Display**: 240x320 pixel ILI9341 TFT LCD with RGB565 color format
- **LVGL Integration**: Modern, lightweight graphics library for smooth UI rendering
- **Real-time Operation**: Efficient event handling with 30ms refresh rate
- **Modular Architecture**: Clean separation between hardware abstraction layer (HAL), board support package (BSP), and application logic
- **Flexible Display Orientation**: Configurable portrait/landscape modes with 90-degree rotation support
- **Example UI Components**: Pre-integrated LVGL examples including dropdowns, labels, sliders, and animations

## 🛠️ Hardware Requirements

### Microcontroller
- **MCU**: STM32F407VGT6 (LQFP100 package)
- **Core**: ARM Cortex-M4 with FPU
- **Clock**: 168 MHz (HSI with PLL configuration)
- **Flash**: 1024 KB
- **RAM**: 128 KB + 64 KB CCM RAM

### Display Module
- **LCD Controller**: ILI9341
- **Resolution**: 240x320 pixels
- **Color Depth**: 16-bit RGB565
- **Interface**: SPI

### Touch Controller
- **IC**: XPT2046
- **Type**: 4-wire resistive touchscreen
- **Interface**: SPI

### Peripherals Used
- SPI1 for display and touch communication
- GPIO for control signals and LEDs
- System timer for LVGL tick generation

## 📁 Project Structure

```
SmartTrolley/
├── Core/
│   ├── Inc/                      # Core header files
│   │   ├── main.h               # Main application header
│   │   ├── stm32f4xx_hal_conf.h # HAL configuration
│   │   └── stm32f4xx_it.h       # Interrupt handlers header
│   ├── Src/                      # Core source files
│   │   ├── main.c               # Main application logic
│   │   ├── stm32f4xx_hal_msp.c  # HAL MSP initialization
│   │   ├── stm32f4xx_it.c       # Interrupt handlers
│   │   └── system_stm32f4xx.c   # System initialization
│   └── Startup/
│       └── startup_stm32f407vgtx.s # Startup assembly code
├── Drivers/
│   ├── CMSIS/                    # ARM CMSIS library
│   └── STM32F4xx_HAL_Driver/    # STM32 HAL drivers
├── bsp_f4x/                      # Board Support Package
│   ├── lcd/                      # LCD driver implementation
│   │   ├── bsp_lcd.c/h          # LCD abstraction layer
│   │   └── ili9341_reg.h        # ILI9341 register definitions
│   ├── tsc/                      # Touchscreen driver
│   │   └── XPT2046.c/h          # XPT2046 touch controller driver
│   └── lvgl/                     # LVGL hardware interface
│       ├── tft.c/h              # TFT display driver for LVGL
│       └── touchpad.c/h         # Touchpad driver for LVGL
├── lvgl/                         # LVGL graphics library
├── lv_conf.h                     # LVGL configuration
├── F407x_LVGL_sample.ioc        # STM32CubeMX project file
├── STM32F407VGTX_FLASH.ld       # Linker script for Flash
└── STM32F407VGTX_RAM.ld         # Linker script for RAM
```

## 🚀 Getting Started

### Prerequisites

1. **Development Tools**:
   - STM32CubeIDE (recommended) or any ARM GCC toolchain
   - STM32CubeMX (for hardware configuration)
   - ST-Link debugger/programmer

2. **Software Dependencies**:
   - STM32F4 HAL Library (included in project)
   - LVGL v8.x (included in project)
   - ARM CMSIS (included in project)

### Installation & Build

1. **Clone the Repository**:
   ```bash
   git clone https://github.com/psnaveengit/SmartTrolley.git
   cd SmartTrolley
   ```

2. **Open in STM32CubeIDE**:
   - Launch STM32CubeIDE
   - File → Open Projects from File System
   - Select the SmartTrolley directory
   - Click Finish

3. **Build the Project**:
   - Right-click on the project in Project Explorer
   - Select "Build Project"
   - Or use the keyboard shortcut: `Ctrl+B`

4. **Flash to Hardware**:
   - Connect your STM32F407 board via ST-Link
   - Right-click on the project
   - Select "Run As → STM32 C/C++ Application"
   - The firmware will be flashed and executed

### Configuration

#### Display Configuration
Edit `bsp_f4x/lcd/bsp_lcd.h` to customize display settings:
```c
#define BSP_LCD_WIDTH       240
#define BSP_LCD_HEIGHT      320
#define BSP_LCD_PIXEL_FMT   BSP_LCD_PIXEL_FMT_RGB565
#define BSP_LCD_ORIENTATION PORTRAIT  // or LANDSCAPE
```

#### LVGL Configuration
Modify `lv_conf.h` for LVGL settings:
```c
#define LV_COLOR_DEPTH     16          // 16-bit color
#define LV_DISP_DEF_REFR_PERIOD 30    // 30ms refresh rate
#define LV_INDEV_DEF_READ_PERIOD 30   // 30ms input polling
```

#### Hardware Pin Configuration
Use STM32CubeMX to modify hardware configuration:
- Open `F407x_LVGL_sample.ioc` in STM32CubeMX
- Adjust pin assignments, clock configuration, or peripherals
- Generate code (preserves user code sections)

## 💻 Usage

### Basic Operation

The firmware initializes the display and touch interface automatically on startup. The main loop continuously handles LVGL timer events for UI updates and touch input processing.

### Customizing the UI

The main application code in `Core/Src/main.c` includes several LVGL example functions:

```c
// In main() function, USER CODE BEGIN 2 section:
lv_init();                    // Initialize LVGL
tft_init();                   // Initialize TFT display
lv_disp_set_rotation(lv_disp_get_default(), LV_DISP_ROT_90);
touchpad_init();              // Initialize touchpad

// Enable desired UI examples:
lv_example_dropdown_1();      // Dropdown menu example
// lv_example_label_1();      // Label example (commented)
// lv_example_slider_1();     // Slider example (commented)
// lv_example_anim_2();       // Animation example (commented)
```

Uncomment or add your own LVGL UI code to create custom interfaces for the smart trolley application.

### Adding Custom Screens

To create custom UI screens for your smart trolley:

1. Create your UI functions using LVGL widgets
2. Call them in the `main()` function after initialization
3. Handle events and user interactions through LVGL callbacks

Example:
```c
void create_shopping_cart_ui(void) {
    lv_obj_t * screen = lv_obj_create(NULL);
    lv_obj_t * label = lv_label_create(screen);
    lv_label_set_text(label, "Smart Trolley");
    lv_scr_load(screen);
}
```

## 🔧 Technical Details

### Memory Configuration
- **Flash Memory**: 0x08000000 - 0x080FFFFF (1024 KB)
- **SRAM**: 0x20000000 - 0x2001FFFF (128 KB)
- **CCM RAM**: 0x10000000 - 0x1000FFFF (64 KB)

### Clock Configuration
- **System Clock**: 168 MHz
- **AHB Clock**: 168 MHz
- **APB1 Clock**: 42 MHz
- **APB2 Clock**: 84 MHz

### SPI Configuration
- **SPI1**: Used for LCD and touchscreen communication
- **Clock Polarity**: Configurable based on device requirements
- **Data Size**: 8-bit

### Display Specifications
- **Refresh Rate**: 30 Hz (33.3ms per frame)
- **Touch Polling Rate**: 30 Hz
- **Color Format**: RGB565 (16-bit, 65K colors)
- **Horizontal Timing**: HSW=10, HBP=20, HFP=10
- **Vertical Timing**: VSW=2, VBP=2, VFP=4

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

Please ensure your code follows the existing style and includes appropriate comments.

## 📝 License

This project uses components with different licenses:

- **STM32 HAL Library**: Copyright © STMicroelectronics, provided AS-IS
- **CMSIS**: Apache License 2.0
- **LVGL**: MIT License
- **Application Code**: Please specify your license

See the LICENSE files in respective driver directories for more details.

## 🙏 Acknowledgments

- **STMicroelectronics** for the STM32 HAL library and development tools
- **LVGL Team** for the excellent graphics library
- **ARM** for CMSIS libraries
- Original author: **nieki** (as noted in BSP files)

## 📧 Contact

For questions, issues, or suggestions:
- **GitHub**: [@psnaveengit](https://github.com/psnaveengit)
- **Repository**: [SmartTrolley](https://github.com/psnaveengit/SmartTrolley)

## 🔮 Future Enhancements

Potential improvements for the SmartTrolley project:

- [ ] Barcode/QR code scanner integration
- [ ] Weight sensor interface for automatic item detection
- [ ] Wireless connectivity (WiFi/Bluetooth) for inventory management
- [ ] Database integration for product information
- [ ] Shopping list management features
- [ ] Payment system integration
- [ ] Multi-language support
- [ ] Power management optimization
- [ ] Data logging and analytics

---

**Note**: This project is designed for the STM32F407VGT6 microcontroller. Porting to other STM32 variants may require modifications to clock configuration, peripheral assignments, and memory layout.
