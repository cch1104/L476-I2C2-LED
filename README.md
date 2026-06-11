# L476-I2C2-LED
# STM32L476RG + MCP23017 I2C LED Blink Demo

## Overview

This project demonstrates how to control an LED connected to an MCP23017 I/O expander using an STM32L476RG microcontroller over the I2C bus.

The firmware:

1. Initializes I2C1.
2. Configures GPA0 on the MCP23017 as an output.
3. Toggles GPA0 every second.
4. Blinks an LED connected to GPA0.

---

## Hardware Requirements

* STM32L476RG (Nucleo-L476RG or equivalent)
* MCP23017 I/O Expander
* LED
* 220 Ω resistor
* Breadboard and jumper wires

---

## MCP23017 Connections

| MCP23017 Pin | Connection     |
| ------------ | -------------- |
| VDD          | 3.3V           |
| VSS          | GND            |
| RESET        | 3.3V           |
| SDA          | STM32 I2C1 SDA |
| SCL          | STM32 I2C1 SCL |
| A0           | GND            |
| A1           | GND            |
| A2           | GND            |

Default I2C address:

```text
0x20 (7-bit)
```

STM32 HAL address:

```text
0x40 (0x20 << 1)
```

---

## LED Connection

### Active High Configuration

```text
MCP23017 GPA0 ---- 220Ω ---- LED ---- GND
```

Output state:

| GPA0 | LED |
| ---- | --- |
| 0    | OFF |
| 1    | ON  |

---

## Software Structure

### Register Definitions

```c
#define IODIRA     0x00
#define MCP_GPIOA  0x12

char I2C_ADDRESS = 0x40;
```

### Register Description

| Register | Address | Description               |
| -------- | ------- | ------------------------- |
| IODIRA   | 0x00    | Port A Direction Register |
| GPIOA    | 0x12    | Port A Data Register      |

---

## I2C Write Function

The helper function sends a register address followed by the desired data value.

```c
void SEND(char port, char data)
{
    uint8_t buff[2];

    buff[0] = port;
    buff[1] = data;

    HAL_I2C_Master_Transmit(
        &hi2c1,
        I2C_ADDRESS,
        buff,
        2,
        1000);
}
```

---

## Initialization

Configure GPA0 as an output.

```c
SEND(IODIRA, 0xFE);
```

Binary representation:

```text
11111110
```

Meaning:

| Pin       | Direction |
| --------- | --------- |
| GPA0      | Output    |
| GPA1-GPA7 | Input     |

---

## Main Loop

The firmware continuously toggles GPA0 every second.

```c
while (1)
{
    SEND(MCP_GPIOA, 0);
    HAL_Delay(1000);

    SEND(MCP_GPIOA, 1);
    HAL_Delay(1000);
}
```

Behavior:

```text
LED OFF → 1 second
LED ON  → 1 second
Repeat forever
```

---

## STM32CubeMX Configuration

### I2C1

* Mode: I2C
* Addressing Mode: 7-bit
* Timing:

```c
0x10909CEC
```

### GPIO

Enable GPIOB clock because I2C pins are located on GPIOB.

```c
__HAL_RCC_GPIOB_CLK_ENABLE();
```

---

## Build and Flash

1. Open the project in STM32CubeIDE.
2. Build the project.
3. Connect the STM32 board through USB.
4. Flash the firmware.
5. Observe the LED blinking every second.

---

### Verify I2C Communication

Use:

```c
HAL_I2C_IsDeviceReady(
    &hi2c1,
    I2C_ADDRESS,
    3,
    1000);
```

to confirm the MCP23017 is detected.

---

## Expected Output

After power-up:

1. MCP23017 is initialized.
2. GPA0 becomes an output.
3. LED connected to GPA0 blinks every second.

This confirms successful STM32-to-MCP23017 communication over I2C.

## showing result

https://www.youtube.com/watch?v=VIhbR6cbV8U&list=PLptwIzMi4Cx3JMHudER0pLiIN8LfO7dGp&index=14

