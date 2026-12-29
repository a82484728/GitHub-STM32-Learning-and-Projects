# STM32 UART Communication Using Interrupt Mode

## 1. Objective
Practice UART communication using interrupt mode with the STM32 HAL library.

## 2. Hardware
- STM32 Nucleo Board: NUCLEO-F072RB
- USB-to-UART communication
- Three LEDs (Red, Yellow, and Green)
<img width="4096" height="3072" alt="setup_picture" src="https://github.com/user-attachments/assets/e9ad7768-5d7b-47c5-8011-5907b414a0fa" />


## 3. Functions
- Receive UART data using interrupt mode.
- Identify received characters in the UART receive callback.
- Control LEDs according to received commands.

## 4. Experimental Results
| Received Characters | Action |
|---|---|
| R0 | Turn off the red LED |
| R1 | Turn on the red LED |
| Y0 | Turn off the yellow LED |
| Y1 | Turn on the yellow LED |
| G0 | Turn off the green LED |
| G1 | Turn on the green LED |



## 5. What I Learned
- UART communication.
- Using `HAL_UART_Receive_IT()` for interrupt-based data reception.
- Using `HAL_UART_Transmit()` to transmit UART data.
- Processing received data in `HAL_UART_RxCpltCallback()`.
- GPIO control using STM32 HAL functions.
