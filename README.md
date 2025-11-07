# keypad_memRegister
This project connects physical memory to a Texas instrument microcontroller's virtual memory space for reading keypad input to read on a serial monitoring system. 

# Keypad and LED Display Project

## Overview
This project implements a keypad interface using a TM4C123GH6PM microcontroller, allowing users to input numbers and display them on a 7-segment LED display. The system reads input from a 4x4 keypad and lights up the corresponding segments of the LED display based on the pressed key.

## Author
**Richard A Bruce**

## Components
- **Microcontroller:** TM4C123GH6PM
- **7-Segment LED Display:** Common cathode or anode configuration
- **Keypad:** 4x4 matrix keypad
- **Programming Language:** C

## Features
- Input numbers using a 4x4 keypad.
- Display the entered numbers on a 7-segment LED display.
- Simple user interface with immediate feedback on key presses.
- Supports up to 16 different inputs.

## Code Structure
The code is organized into several key functions:

### Port Initialization Functions
- **PortAD_Init()**: Initializes PORTA for keypad columns and PORTD for keypad rows.
- **PortBEF_Init()**: Initializes PORTB for LED segments, PORT E for digit selection, and PORT F for button inputs.

### Keypad Functions
- **getKey()**: Scans the keypad to detect which key has been pressed.

### Display Functions
- **Display(int number)**: Lights up the corresponding segments on the LED display based on the input number.

### Delay Function
- **Delay()**: Creates a delay for debouncing key presses and controlling display timing.

### Main Function
- The `main()` function initializes the ports and enters a loop to continuously check for key presses and update the display accordingly.

## Setup Instructions
1. **Hardware Setup:**
   - Connect the 4x4 keypad to the microcontroller (PORTA for columns, PORTD for rows).
   - Connect the 7-segment LED display to PORTB for segment control and PORT E for digit selection.
   - Ensure proper power supply and grounding for all components.

2. **Software Setup:**
   - Ensure you have the appropriate development environment set up for programming the TM4C123GH6PM (e.g., Keil, Code Composer Studio).
   - Copy the provided code into your development environment.

3. **Compiling and Uploading:**
   - Compile the code and upload it to the microcontroller using the appropriate programmer.

## Usage Instructions
1. Power on the system.
2. Press any key on the 4x4 keypad.
3. The corresponding number will be displayed on the 7-segment LED display.
4. The display will update immediately upon each key press.

## Keypad Layout
The keypad is mapped as follows:

|    |    |    |    |
|----|----|----|----|
|  1 |  2 |  3 |  A |
|  4 |  5 |  6 |  B |
|  7 |  8 |  9 |  C |
|  * |  0 |  # |  D |

- Each number corresponds to a specific LED segment configuration defined in the `numbers` array.

## Error Handling
- The system includes a basic check to ensure that no invalid key press is processed. If no key is pressed, the display will remain unchanged.

## Conclusion
This keypad and LED display project serves as an excellent introduction to interfacing input devices and output displays using embedded systems. It demonstrates how to read user input and provide immediate visual feedback.

## License
This project is licensed under the MIT License. See the LICENSE file for details.
