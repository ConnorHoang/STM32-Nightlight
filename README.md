## Overview
This project utilizes an STM32 Nucleo F446RE development board to vary LED output using an external photoresistor. Testing through the use of an internal DAC is also implemented. As ambient light decreases, a red LED increases in brightness until it is fully saturated, covering the first third of the ADC range. Green and blue LEDs cover the second and third parts of the range, respectively. As an additional stipulation, the project is devoid of polling and other blocking calls; all interaction is event- and interrupt-driven.

![Breadboard Prototype](Media/Circuit.jpeg)

**Demo Video:** [Watch the Photoresistor Nightlight Demo](Media/Photoresistor_Demo.MOV)
https://github.com/user-attachments/assets/805b6508-3cda-4494-a3d7-0e7934c6b71a

## System Overview
![System Architecture Diagram](Media/system_Diagram.jpg)

| Peripheral | Register | Base Address | Offset | Relevant Bit(s) | Value | RM0390 Section | Explanation |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| ADC1 | `ADC_CCR` | `0x40012304` | `+0x04` | `ADCPRE[1:0]` (Bits 17:16) | `0b01` | Sec. 13.13.18 (p. 394) | Divides `PCLK2` (90 MHz) by 4 to run the ADC clock at 22.5 MHz. |
| ADC1 | `ADC1_CR1` | `0x40012004` | `+0x04` | `EOCIE` (Bit 5) | `1` | Sec. 13.13.2 (p. 383) | Enables interrupt generation when the End of Conversion (`EOC`) flag is set. |
| ADC1 | `ADC1_CR2` | `0x40012008` | `+0x08` | `EXTEN[1:0]` (Bits 29:28) | `0b01` | Sec. 13.13.3 (p. 384) | Enables hardware trigger detection on the rising edge of the timer trigger. |
| ADC1 | `ADC1_CR2` | `0x40012008` | `+0x08` | `EXTSEL[3:0]` (Bits 27:24) | `0b0110` | Sec. 13.13.3 (p. 384) | Selects `TIM2_TRGO` event to trigger regular channel conversions. |
| ADC1 | `ADC1_CR2` | `0x40012008` | `+0x08` | `EOCS` (Bit 10) | `1` | Sec. 13.13.3 (p. 385) | Sets `EOC` bit in `ADC1_SR` at the end of each individual regular conversion. |
| ADC1 | `ADC1_CR2` | `0x40012008` | `+0x08` | `CONT` (Bit 1) | `0` | Sec. 13.13.3 (p. 385) | Single conversion mode; ADC waits for each 100 Hz `TIM2_TRGO` pulse. |
| ADC1 | `ADC1_CR2` | `0x40012008` | `+0x08` | `ADON` (Bit 0) | `1` | Sec. 13.13.3 (p. 385) | Powers on and enables the ADC1 peripheral. |
| ADC1 | `ADC1_SMPR2` | `0x40012010` | `+0x10` | `SMP1[2:0]` (Bits 5:3) | `0b001` | Sec. 13.13.5 (p. 387) | Samples Channel 1 (`PA1`) for 15 ADCCLK cycles before conversion. |
| ADC1 | `ADC1_SQR1` | `0x4001202C` | `+0x2C` | `L[3:0]` (Bits 23:20) | `0b0000` | Sec. 13.13.9 (p. 389) | Defines a regular channel sequence length of 1 conversion. |
| ADC1 | `ADC1_SQR3` | `0x40012034` | `+0x34` | `SQ1[4:0]` (Bits 4:0) | `1` (`0b00001`) | Sec. 13.13.11 (p. 390) | Assigns `ADC1_IN1` (`PA1`) as the 1st conversion in the regular sequence. |
| ADC1 | `ADC1_DR` | `0x4001204C` | `+0x4C` | `DATA[15:0]` (Bits 15:0) | N/A | Sec. 13.13.14 (p. 391) | Read-only runtime register holding the 12-bit conversion result (0–4095); reading it clears `EOC` in `ADC1_SR`. |
| TIM2 | `TIM2_CR1` | `0x40000000` | `+0x00` | `DIR` (Bit 4), `CMS[1:0]` (Bits 6:5) | `DIR = 0`, `CMS = 0b00` | Sec. 17.4.1 (p. 547) | Edge-aligned upcounting mode from `0` to `ARR`. |
| TIM2 | `TIM2_CR1` | `0x40000000` | `+0x00` | `CEN` (Bit 0) | `1` | Sec. 17.4.1 (p. 548) | Enables the TIM2 counter. |
| TIM2 | `TIM2_CR2` | `0x40000004` | `+0x04` | `MMS[2:0]` (Bits 6:4) | `0b010` | Sec. 17.4.2 (p. 550) | Sends a `TRGO` trigger pulse to `ADC1` every time a TIM2 Update Event occurs. |
| TIM2 | `TIM2_PSC` | `0x40000028` | `+0x28` | `PSC[15:0]` (Bits 15:0) | `8999` | Sec. 17.4.11 (p. 564) | Divides the 90 MHz APB1 timer clock by `8999 + 1 = 9000` to yield a 10 kHz counter clock. |
| TIM2 | `TIM2_ARR` | `0x4000002C` | `+0x2C` | `ARR[31:0]` (Bits 31:0) | `99` | Sec. 17.4.12 (p. 564) | Rolls over every `99 + 1 = 100` ticks (`10 kHz / 100 = 100 Hz` ADC trigger rate). |
| TIM3 | `TIM3_CR1` | `0x40000400` | `+0x00` | `CEN` (Bit 0) | `1` | Sec. 17.4.1 (p. 548) | Enables the TIM3 counter. |
| TIM3 | `TIM3_PSC` | `0x40000428` | `+0x28` | `PSC[15:0]` (Bits 15:0) | `89` | Sec. 17.4.11 (p. 564) | Divides the 90 MHz APB1 timer clock by `89 + 1 = 90` to yield a 1 MHz counter clock. |
| TIM3 | `TIM3_ARR` | `0x4000042C` | `+0x2C` | `ARR[15:0]` (Bits 15:0) | `999` | Sec. 17.4.12 (p. 564) | Rolls over every `999 + 1 = 1000` ticks (`1 MHz / 1000 = 1 kHz` PWM frequency with 1000 steps). |
| TIM3 | `TIM3_CCMR1` | `0x40000418` | `+0x18` | `OC1M[2:0]` (Bits 6:4), `OC2M[2:0]` (Bits 14:12) | `0b110` | Sec. 17.4.7 (p. 557) | Sets Channels 1 and 2 to PWM Mode 1 (output HIGH while `CNT < CCRx`). |
| TIM3 | `TIM3_CCMR2` | `0x4000041C` | `+0x1C` | `OC3M[2:0]` (Bits 6:4) | `0b110` | Sec. 17.4.8 (p. 560) | Sets Channel 3 to PWM Mode 1 (output HIGH while `CNT < CCR3`). |
| TIM3 | `TIM3_CCER` | `0x40000420` | `+0x20` | `CC1E/2E/3E` (Bits 0, 4, 8), `CC1P/2P/3P` (Bits 1, 5, 9) | `CCxE = 1`, `CCxP = 0` | Sec. 17.4.9 (p. 561) | Enables PWM output on pins `PA6`, `PA7`, and `PB0` and sets active polarity HIGH. |
| TIM3 | `TIM3_CCR1` | `0x40000434` | `+0x34` | `CCR1[15:0]` (Bits 15:0) | `0`–`999` | Sec. 17.4.13 (p. 564) | Sets the active PWM duty cycle threshold for Channel 1 (Red LED on `PA6`). |
| TIM3 | `TIM3_CCR2` | `0x40000438` | `+0x38` | `CCR2[15:0]` (Bits 15:0) | `0`–`999` | Sec. 17.4.14 (p. 565) | Sets the active PWM duty cycle threshold for Channel 2 (Green LED on `PA7`). |
| TIM3 | `TIM3_CCR3` | `0x4000043C` | `+0x3C` | `CCR3[15:0]` (Bits 15:0) | `0`–`999` | Sec. 17.4.15 (p. 565) | Sets the active PWM duty cycle threshold for Channel 3 (Blue LED on `PB0`). |

## Circuit Design
![Circuit Schematic](Media/Circuit_diagram)

The first step was circuit design. The goal of the circuit is to take the brightness information from the photoresistor and maximize resolution across the ADC's input range. This was achieved using the experimentally derived photoresistor measurements described in **Sensor Characterization**, which showed a minimum resistance of 0 Ohms and a maximum of 13.21 MOhms. Knowing the STM32 outputs 3.3 V and the ADC measures up to 3.3 V relative to ground, I used a voltage divider with $R_1 = 5\text{ k}\Omega$ and $R_2$ as the photoresistor. Choosing $R_1$ in the kilo-ohm range provides better voltage sensitivity where $R_1$ and $R_2$ are comparable, giving higher resolution across typical room and brighter light levels.

For the LEDs, I reviewed each datasheet to find the forward voltage and operating current, then used Ohm's law to calculate baseline current-limiting resistances. From there, I adjusted the values to visually balance brightness across all three colors, ultimately choosing 300 Ohms, 300 Ohms, and 1150 Ohms for the red, green, and blue LEDs, respectively (rounded to resistor values available on hand).

## Sensor Characterization
Because the photoresistor on hand did not have a datasheet, I characterized its behavior using two methods in the absence of a dedicated lux meter. First, I used a phone flashlight and measured 8 resistance values at 2-inch increments. From 14 inches down to 0 inches, the corresponding resistance values were: 3.7 kOhms, 2.9 kOhms, 2.2 kOhms, 1.6 kOhms, 1.1 kOhms, 700 Ohms, 400 Ohms, and 0 Ohms. Second, I took 6 qualitative ambient-light measurements between full daylight and pitch black by varying how far the room blinds were closed: 13.21 MOhms (full dark), 1.30 MOhms (fully closed blinds), 32.27 kOhms (mostly closed blinds), 18.0 kOhms (cloudy, partially closed blinds), 11.78 kOhms (partially closed blinds), and 60 Ohms (full daylight).

Both quantitative and qualitative results show a continuous negative relationship between light intensity and resistance. On a log-log scale, the quantitative measurements follow a linear power-law fit, indicating a nonlinear (power-law) response across the photoresistor's operating range. Note that the X-axis on the quantitative graph accounts for the inverse-square law ($1/d^2$) rather than raw distance. This characterization data was used directly to select the 5 kOhm voltage divider resistor in **Circuit Design**.

![LDR Quantitative Characterization](Media/ldr_characterization.png)
![Ambient Light Characterization](Media/ambient_characterization.png)

## LED Design
To smoothly vary the brightness of each LED, this project uses PWM via `TIM3`, with each LED assigned a dedicated timer channel. Three LEDs divide the operating range into bright, medium, and dark stages, lighting up in red, green, then blue order as the room gets darker to match the standard RGB ordering.

A 1000 Hz PWM frequency was chosen to eliminate visible flicker. Because `TIM3` resides on `APB1`, its timer clock is 90 MHz. Setting `ARR = 999` provides 1000 discrete duty-cycle steps (`0`–`999`) between 0% and 100%, which visual inspection confirmed was smooth enough. Solving the timer frequency equation for 1000 Hz with `ARR = 999` yields a prescaler of `PSC = 89`.

To make the brightness ramp appear perceptually even to the human eye rather than just increasing duty cycle linearly, the firmware applies a quadratic gamma correction (`x * x`) to the normalized brightness value within each LED's stage (`PWM_duty_correction`). The red, green, and blue LEDs use 300 Ohms, 300 Ohms, and 1150 Ohms resistors, respectively, to achieve roughly even peak brightness at 3.3 V.

## ADC Notes
To avoid blocking calls, `ADC1` operates in interrupt mode triggered by `TIM2_TRGO` at 100 Hz. The End of Conversion (`EOC`) interrupt is enabled via `EOCIE` so an interrupt fires whenever a regular conversion finishes. Because the ADC is used purely as a single-channel passive sampler, no injected channels are needed. The ADC is initialized into interrupt mode with `HAL_ADC_Start_IT(&hadc1)`. According to the STM32F446RE datasheet, the total unadjusted error (TUE) at a 30 MHz ADC clock is typically ±2 LSB (max ±5 LSB); running at 22.5 MHz, this error is well within acceptable bounds for a nightlight and does not require software calibration.

## DAC Notes
Reviewing the datasheet shows a `DAC_OUT` minimum of 0.2 V and a maximum of $V_{DDA} - 0.2\text{ V}$. Thus, the DAC is not suitable for testing within 0.2 V of either rail, so all self-test values stay inside the safe operating range. When `TESTING` is enabled (`1`), the ADC callback increments `dac_val` by 10 on each conversion to sweep the DAC output upward, simulating the photoresistor being exposed to a progressively darker environment, and loops `dac_val` back to `ADC_MIN` once it reaches `ADC_MAX`.

**DAC Self-Test Video:** [Watch the DAC Testing Demo](Media/DAC_Testing.MOV)
https://github.com/user-attachments/assets/0d9fd029-b053-4f7b-983f-8cb23e08d241

https://github.com/user-attachments/assets/ce0661de-96ee-4c2b-bc3b-6377593d38f6



## ADC Callback
`HAL_ADC_ConvCpltCallback` reads the 12-bit conversion result from `ADC1_DR` and maps it directly to the three LED stages. Rather than inverting the photoresistor's power-law curve in software, the firmware splits the raw ADC range (`[ADC_MIN, ADC_MAX]`) into three equal linear thirds (`STAGE_SPAN`), one for each LED:
* **First third (Red):** Red ramps from 0% to 100% while Green and Blue remain off.
* **Middle third (Green):** Red stays at 100%, Green ramps from 0% to 100%, and Blue remains off.
* **Final third (Blue):** Red and Green stay at 100%, and Blue ramps from 0% to 100%.

Within the active stage, the raw ADC value is normalized to `[0.0, 1.0]` and squared (`x * x`) in `PWM_duty_correction()` to apply gamma correction for perceptual LED brightness before updating the `TIM3` compare registers (`CCRx`).

## Challenge
One major obstacle during development was selecting the fixed resistor ($R_1$) to pair with the photoresistor in the voltage divider. While I initially assumed I could pick an arbitrary resistor and scale the values in software, choosing a resistor matched to the photoresistor's active range made the ADC readings far more usable. Using an $R_1$ that is too large collapses the voltage swing across the divider into tiny increments, drowning out resistance changes in the photoresistor.

## Datasheets
* Red LED: https://www.digikey.com/en/products/detail/kingbright/WP7113ID/754-1264-ND/1747663
* Green LED: https://www.digikey.com/en/products/detail/kingbright/WP7113LGD/754-1265-ND/1747664
* Blue LED: https://www.digikey.com/en/products/detail/w-rth-elektronik/151051BS04000/732-5015-ND/4490009

## Generative AI
AI was used in the synthesis (not content) of the table in the System Overview section, as well as for photoresistor data visualizations involving Matplotlib. It was also used in code review to help diagnose unfamiliar compiler/syntax errors and suggest proper syntax, and sporadically to identify which reference document to consult without providing the final answer directly.
