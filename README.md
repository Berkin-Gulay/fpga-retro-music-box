# FPGA Retro Music Box

A battery-powered 8-bit music box built on a Sipeed Tang Nano 9K FPGA (Gowin GW1NR-9).

I built this as a personal hardware project before learning Verilog from scratch. I used AI to generate the initial Verilog code while focusing on understanding how the architecture works and handling the full physical build—soldering the circuit, wiring the power stage, and deploying the bitstream in Gowin EDA.

## Hardware
- **FPGA:** Sipeed Tang Nano 9K (Gowin GW1NR-9, 27 MHz clock)
- **Output & Control:** Passive piezo buzzer, slide switch
- **Power:** 3.7V Li-Po battery, TP4056 charging/protection module, 5V boost converter
- **Tools:** Gowin EDA

## How It Works
- **Tone generation:** Divides the 27 MHz onboard clock down to note frequencies with counters to drive the piezo buzzer using square waves.
- **Playback:** Steps through stored notes and durations from a lookup table using a tempo counter.
- **Power:** Runs standalone from a 3.7V Li-Po cell managed by a TP4056 module and stepped up to 5V, controlled by a physical slide switch.

## Files
- `src/` — Verilog files (`.v`) and pin constraints (`.cst`)
- `retro_music_box.gprj` — Gowin EDA project file
## Prototype / Bench Setup
![FPGA Music Box Prototype](fpgaprototype.jpeg)
