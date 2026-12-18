# ECE 528/L - Robotics and Embedded Systems with Lab
**CSU Northridge**

**Department of Electrical and Computer Engineering**

# Lab 6: Image Processing

## Overview
This lab uses the Serial Peripheral Interface (SPI) to drive a 1.8" color TFT LCD (ST7735R) from the TI MSP432P401R LaunchPad, and introduces basic image processing on a microcontroller. The EUSCI_A3 module is configured as an SPI master that sends commands and pixel data to the LCD. Two color images are stored in flash memory as arrays of 16-bit pixels, and the Sobel edge detection algorithm is applied to them on the MSP432.

When the program starts, it runs three LCD tests (characters, graphics, and shapes) for about 3 seconds each. It then displays the cat image and waits for button presses:

| Button | Action | LCD Label | LED1 |
| --- | --- | --- | --- |
| S1 (P1.1) | Display the next original image (Cat → Pikachu → Cat → ...) | Current: Original | OFF |
| S2 (P1.4) | Display the edge-detected version of the current image | Current: Edges | ON |
| S2 (P1.4), second press | Display name and favorite color | None | ON |

Further S2 presses alternate between the last two screens. After S1 is pressed, the next S2 press always displays the edge-detected image.

The following was added to the provided template, all in [main.c](ece528L_image_processing/Image_Processing/main.c):

* **Task 6.1, Cycling Through Multiple Images:** S1 steps through an array of image pointers, and S2 runs the Sobel filter on the selected image.
* **Task 6.2, Displaying Your Name and Favorite Color:** The `Display_Name_And_Color` function draws a name on the upper half of the LCD and a color on the lower half.

## Components Used

### Hardware

| Description | Quantity | Manufacturer |
| --- | --- | --- |
| MSP432P401R LaunchPad (including user buttons S1 and S2, and LED1) | 1 | Texas Instruments |
| [1.8" Color TFT LCD Display with microSD Card Breakout (ST7735R)](https://www.adafruit.com/product/358) | 1 | Adafruit |
| USB-A to Micro-USB Cable | 1 | N/A |
| Breadboard | 1 | N/A |
| Jumper Wires | 8 | N/A |

### Wiring

| LCD Pin | Name | MSP432 LaunchPad Pin | Description |
| --- | --- | --- | --- |
| 1 | GND | GND | Ground |
| 2 | VCC | 3.3V | Power supply |
| 3 | RESET | P9.3 (GPIO) | Hardware reset (active low) |
| 4 | D/C | P9.6 (GPIO) | Data / Command select |
| 5 | CARD_CS | Not connected | microSD card chip select |
| 6 | TFT_CS | P9.4 (GPIO) | LCD chip select (active low) |
| 7 | MOSI | P9.7 (UCA3SIMO) | SPI data from the MSP432 |
| 8 | SCK | P9.5 (UCA3CLK) | SPI clock |
| 9 | MISO | Not connected | SPI data to the MSP432 (microSD card only) |
| 10 | LITE | 3.3V | Backlight |

### Software
* Code Composer Studio with the TI ARM compiler v20.2.7.LTS
* `tools/image_to_st7735.py` (Python and Pillow), which converts an image into a C array for the LCD

## Analysis and Results

<!-- TODO: Add photos of the LCD and a screenshot of the serial terminal from the hardware demonstration. -->

> **Note:** The LCD images and terminal output in this section are from a simulation, not photos of the hardware. The project's `main.c`, `ST7735.c`, and `Edge_Detection.c` were compiled on a PC, with the SPI bytes sent to a simulated 128 x 160 LCD and the button presses scripted.

### SPI Configuration
The ST7735 driver initializes EUSCI_A3 with the following settings:

| Setting | Value |
| --- | --- |
| Mode | SPI Mode 0 (UCCKPH = 1, UCCKPL = 0), master |
| Data format | 8 bits, MSB first |
| Chip select | Active low, controlled manually on P9.4 |
| Clock | SMCLK (12 MHz) divided by 3 = 4 MHz |

The LCD is write-only in this lab, so P9.6 (normally MISO) is reused as the Data/Command signal.

### LCD Tests
![Simulated output of the character, graphics, and shapes tests](img/lcd_tests_simulated.png)

### Image Viewer (Tasks 6.1 and 6.2)
![Simulated output of the image viewer for both images](img/lcd_viewer_simulated.png)

The messages printed for the button sequence S2, S2, S2, S1, S2, S2, S1 were:

```
ST7735 LCD Demo
Character test
Graphics test
Shapes test
Displaying original image 0 (S1: next image, S2: edges / name and color)
Applying Sobel edge detection to image 0
Displaying edge-detected image
Displaying name and favorite color
Applying Sobel edge detection to image 0
Displaying edge-detected image
Displaying original image 1
Applying Sobel edge detection to image 1
Displaying edge-detected image
Displaying name and favorite color
Displaying original image 0
```

This matches the required behavior: S2 alternates between the two screens, S1 wraps back to the first image, and the first S2 press after S1 shows the edges of the new image. The last S1 press was held down, and the LCD was not redrawn again while it was held.

This works because the main loop compares each button reading with the previous one, and only acts on buttons that were not already pressed:

```c
uint8_t pressed = (~Get_Buttons_Status()) & (S1_MASK | S2_MASK);
uint8_t newly_pressed = pressed & ~previous_pressed;
previous_pressed = pressed;
```

### Sobel Edge Detection
Each pixel is converted to grayscale, and two 3x3 kernels estimate the horizontal and vertical gradients:

```
     Gx                Gy
-1   0  +1        -1  -2  -1
-2   0  +2         0   0   0
-1   0  +1        +1  +2  +1
```

The edge strength is `|Gx| + |Gy|`, limited to 255. This approximation avoids computing a square root. Border pixels do not have all eight neighbors, so they are set to black.

| Image | Black or nearly black pixels | Pixels at maximum brightness | Average gray level (0 to 255) |
| --- | --- | --- | --- |
| Cat edges | 1.4% | 6.5% | 88.6 |
| Pikachu edges | 76.5% | 9.1% | 36.6 |

*Border pixels are excluded.*

The Pikachu drawing has flat colors and a plain background, so its edge image is a clean outline. The cat photo has wood grain and fur, which produce weak edges almost everywhere, although the outline of the cat is still clear.

### Memory Usage
These values are from the linker map file of the Code Composer Studio build:

| Memory | Used | Available | Percentage |
| --- | --- | --- | --- |
| Flash (MAIN) | 99,730 bytes | 262,144 bytes | 38.0% |
| SRAM | 38,936 bytes | 65,536 bytes | 59.4% |

Each image takes 128 x 142 x 2 = 36,352 bytes. Both original images fit in flash, but two edge-detected images would need 72,704 bytes, which is more than the entire SRAM. For this reason, the program keeps a single `edge_image` buffer and recomputes it whenever the edges are displayed.

### Redraw Time
At 4 MHz, each byte takes at least 2 µs to send. The number of bytes sent per screen was counted in the simulation:

| Screen | Bytes sent | Minimum transfer time |
| --- | --- | --- |
| Original image | 87,942 | 176 ms |
| Edge-detected image | 86,070 | 172 ms |
| Name and favorite color | 50,102 | 100 ms |

These are calculated lower limits, not measurements. The actual times are longer because the driver waits for each byte to finish before sending the next one, and the edge-detected image also needs time to run the Sobel filter. Almost half of the bytes for an image screen come from clearing the LCD to black before the image is drawn.

## Known Issues or Limitations

<!-- TODO: Add any problems encountered with the hardware, wiring, or Code Composer Studio. -->

* **Missed button presses:** The buttons are polled, and drawing a screen blocks the main loop. A button that is pressed and released during a redraw is ignored.
* **Simultaneous presses:** If S1 and S2 are first detected in the same loop iteration, only S1 takes effect.
* **No dedicated debouncing:** The only protection against switch bounce is the 10 ms delay in the main loop and the time spent redrawing the LCD.
* **Delay when displaying edges:** The edges are recomputed every time they are displayed, even if the image has not changed.
* **Fixed image size:** All images must be 128 x 142 pixels. Converting `img/pikachu.png` (888 x 828) with the script's 128 x 142 limit produces a 128 x 119 image. The provided `pikachu.c` was made from a 128 x 142 version of the picture, which is not in this repository.
* **Noisy edges in photos:** The Sobel filter is applied without smoothing or a threshold, so textures such as the wood grain also appear as edges.
* **Clipped text in the character test:** "charTEST" is wider than the 128-pixel screen in sizes 3 and 4, so the last characters are cut off.
* **Display variations:** The program uses the `INITR_REDTAB` option. Some ST7735R displays need `INITR_BLACKTAB` or `INITR_GREENTAB` to show the correct colors and edges.

## Author Contribution

<!-- TODO: Confirm this section. Add any lab partners, and who did the wiring, testing, and report. -->

**Jamal Bhola**
* Implemented image cycling and edge detection of the selected image (Task 6.1)
* Implemented the name and favorite color screen (Task 6.2)
* Updated the code documentation in `main.c`

The project template, including the LCD, SPI, and edge detection drivers, was provided by Aaron Nanas.

## References
1. Aaron Nanas, *ECE 528/L Lab 6: Image Processing*, CSU Northridge, Fall 2026
2. [Image Processing lab template repository](https://github.com/csun-ece-528-fall26/ECE_528L_Image_Processing)
3. [MSP432P401R SimpleLink Microcontroller LaunchPad Development Kit User's Guide](https://docs.rs-online.com/3934/A700000006811369.pdf)
4. [MSP432P401R Datasheet](https://www.ti.com/lit/ds/slas826e/slas826e.pdf)
5. [MSP432P4xx SimpleLink Microcontrollers Technical Reference Manual (SLAU356I)](https://web.archive.org/web/20200402132841/http:/www.ti.com/lit/ug/slau356i/slau356i.pdf)
6. [Robot Systems Learning Kit (TI-RSLK) User Guide](https://www.ti.com/lit/pdf/sekp166)
7. [ST7735R Datasheet](https://cdn-shop.adafruit.com/datasheets/ST7735R_V0.2.pdf)
8. [Adafruit 1.8" TFT Display Guide](https://learn.adafruit.com/1-8-tft-display)
9. Jonathan Valvano and Daniel Valvano, ST7735 driver and `ST7735TestMain.c` demos for the TM4C123, based on the Adafruit ST7735 library by Limor Fried (ported to the MSP432 in `ST7735.c`)
