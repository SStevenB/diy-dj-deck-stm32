# DIY DJ Deck

A real-time audio system I built with my lab partner Lufei Wang for ECE 304 (Junior Design Project) at UMass Amherst, Spring 2026. Music goes in from a laptop, an STM32 samples it at 44.1 kHz, adds an echo in software, and sends it back out through a custom PCB with a low-pass filter you can tune with a knob.

![Full system](media/Full_System.jpg)

**Demo video:** [media/demo.mp4](media/demo.mp4)

## What it does

- Samples audio with the STM32's 12-bit ADC at 44.1 kHz and plays it back through the 12-bit DAC, all in bare-metal C on timer interrupts
- Adds a real-time echo (about 400 ms delay, 0.5 feedback) using a circular buffer in SRAM, toggled with the push button on the rotary encoder
- Tunes an analog 2-pole Sallen-Key low-pass filter across 16 cutoff steps from 100 Hz to 12 kHz, using two PWM signals that drive the LEDs inside a pair of optocouplers
- Mutes the output in software when the knife switch is off
- Prints every state change over UART so you can follow along in a serial monitor

## Signal path

```
Laptop → ground loop isolator → STM32 ADC → echo (circular buffer) → STM32 DAC
       → PWM-controlled Sallen-Key LPF (custom PCB) → Adafruit 2130 amp → speaker / line out
```

![Block diagram](media/Block_Diagram.png)

## How the firmware works

TIM6 fires at 44.1 kHz (period 1632 at a 72 MHz clock). Each interrupt reads one ADC sample, centers it around zero, mixes in the delayed sample if echo is on, clips it to 12 bits and writes it to the DAC. The echo is just

```
y[n] = x[n] + a * y[n - D]
```

with D = 17,640 samples (400 ms × 44.1 samples/ms) and a = 0.5, stored as 16384 in Q15 fixed point so there is no floating point in the ISR. Since the output gets written back into the buffer, the repeats keep decaying over a few echoes instead of just one.

The main loop handles the user interface. It polls the rotary encoder (CLK on PA10, DT on PB3) to step the cutoff up or down one detent at a time, the encoder button (PB5) to toggle echo, and the knife switch (PB4) for mute, with simple debouncing on each.

The interesting part of the code is in the `USER CODE` sections of [`firmware/Core/Src/main.c`](firmware/Core/Src/main.c).

## The low-pass filter

The filter is a 2-pole Sallen-Key built around a TLV2372 op-amp. The two resistors that set the cutoff are actually the light-dependent resistors inside two NSL-32SR2 optocouplers, so changing the PWM duty cycle on their LEDs changes the resistance and moves the cutoff. Rvar1 has to match Rvar2 for the response to stay correct, but every optocoupler is a little different, so we calibrated PWM1 and PWM2 separately and stored them as a 16-entry lookup table.

| Step | Cutoff (Hz) | PWM1 | PWM2 |
|---:|---:|---:|---:|
| 0 | 100 | 47 | 47 |
| 3 | 261 | 79 | 68 |
| 7 | 934 | 200 | 165 |
| 11 | 3,348 | 790 | 630 |
| 15 | 12,000 | 3,500 | 3,000 |

Full table is in `main.c` and in the [final report](docs/Final_Report.pdf).

<p>
  <img src="media/Circuit_Design.png" width="48%" alt="LPF schematic"/>
  <img src="media/PCB_Layout_LPF.png" width="48%" alt="PCB layout"/>
</p>
<p>
  <img src="media/Populated_PCB_Front.png" width="48%" alt="Populated PCB front"/>
  <img src="media/Populated_PCB_Back.png" width="48%" alt="Populated PCB back"/>
</p>

![Measured cutoff frequencies](media/Cutoff_Frequencies.png)

The PCB was designed in KiCad 9 and passes full DRC/ERC. The first version of the board is kept in [`hardware/v1`](hardware/v1).

## Debugging notes

- **Echo repeats at the wrong interval.** The buffer length didnt match the delay I wanted. At 44.1 kHz one millisecond is 44.1 samples, so I set `ECHO_LEN = 17640` explicitly for 400 ms and checked the 44.1 kHz interrupt rate by toggling a GPIO and looking at it on the oscilloscope. After that the echo landed exactly where it should.
- **Output was quieter than expected.** We probed the whole chain stage by stage with the scope (isolator, PCB input, LPF output, volume pot, amp, speaker) and confirmed every stage was passing signal. Rewiring added more noise than it fixed, so for the demo we just used a louder input. This one is only partly solved.

## Repo layout

```
firmware/   STM32CubeIDE project (Core/, .ioc, linker script, pinout)
hardware/   KiCad 9 schematic + PCB for the LPF board, plus the v1 board
docs/       Final report, project proposal, CubeMX pinout report
media/      Photos, PCB renders, measured cutoff plot, demo video
```

## Building it

1. Open `firmware/` as a project in STM32CubeIDE.
2. Open `DJDeck_ADC_DAC_Passthrough.ioc` and click **Generate Code**. This puts the ST HAL and CMSIS files back into `Drivers/` (I left them out of the repo since CubeMX regenerates them).
3. Build and flash to a Nucleo-F303RE.
4. Open a serial monitor on the ST-Link virtual COM port to see the cutoff step and echo/mute state.

## Hardware

- STM32 Nucleo-F303RE (72 MHz Cortex-M4)
- Custom LPF PCB: TLV2372 op-amp, 2× NSL-32SR2 optocouplers, 4.7 nF Sallen-Key caps, 10 kΩ log volume pot
- Adafruit 2130 (PAM8302A) amplifier and speaker
- BESIGN ground loop isolator
- Rotary encoder with push button, knife switch

## What I would do next

Add knobs for the echo delay and feedback instead of hardcoding them, put a small display on it to show the current cutoff, and clean up the wiring and shielding so the idle noise goes away.

## Team

Built by Steven Scaria Biji (Computer Engineering) and Lufei Wang (Electrical Engineering), with Prof. Baird Soules as our instructor.
