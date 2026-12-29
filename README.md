# FPGA Mixed-Signal Oscilloscope

We made an 8-channel logic analyzer and an oscilloscope running on one FPGA. I designed the logic analyzer, and my partner Khalil Chaghouri designed the oscilloscope which we combined into the product you see below.

<p align="center">
  <img src="docs/scope-screen.jpg" width="43%" alt="Logic analyzer and oscilloscope traces on the VGA monitor">
  <img src="docs/scope-setup.jpg" width="53%" alt="STM32 dev board wired to the DE1-SoC">
</p>

*Right: Used my [custom STM32 dev board](https://github.com/jeffersonchen7/Custom-STM32G431-Devboard) to feed digital signals into the FPGA.*

## Specs

| | Logic analyzer (me) | Oscilloscope (Khalil) |
| --- | --- | --- |
| Channels | 8 digital, 3.3 V | 1 analog, 0–4 V |
| Sample rate | 50 or 10 MSPS | 400 kSPS, 12-bit (LTC2308 ADC over SPI) |
| Memory | 8192 samples per channel (164 µs at 50 MSPS) | 2048 samples, split into two buffers |
| Trigger | Rising edge on channel 0 | Adjustable level, rising or falling |
| Display | 1x to 8x zoom, pan, cursor, time axis | Voltage and time axes |

## How the logic analyzer works

1. **Synchronize:** each input goes through two flip-flops to prevent metastability.
2. **Trigger:** compares each sample to the last one to catch a rising edge on channel 0. I also built a pattern trigger, which works in simulation but isn't wired to the board's switches as of yet.
3. **Capture:** a 4-state FSM waits for the trigger, then fills an 8K × 8 dual-port RAM.
4. **Draw:** the VGA side reads that RAM and draws all 8 channels. It also draws a time axis that changes depending on pan/zoom, and cursor that displays the 8 channels in hex on the DE1-SoC.

VGA was the hardest part for me, especially getting zoom and pan to work alongside the time axis. Zooming changes how much time fits between grid lines, and panning changes where the axis starts, so the labels have to stay in sync with the waveform.

## Files

- **Logic analyzer:** [`logic_analyzer.v`](Project/logic_analyzer/logic_analyzer.v), [`vga_display.v`](Project/logic_analyzer/vga_display.v) and the [testbenches](Project/logic_analyzer/sim/)
- **Oscilloscope:** [`scope_final.v`](Project/scope_final.v), [`adc_ltc2308.v`](Project/adc_ltc2308.v) and [`trig_capture.v`](Project/trig_capture.v)
- **Combined design:** [`analyzer.v`](Project/analyzer.v)
