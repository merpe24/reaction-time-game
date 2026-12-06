# Interactive Reaction Time Game

A reaction timer built entirely from discrete logic ICs, with no microcontroller. Press **START**, wait for the green LED, then press **STOP** as fast as you can. Your reaction time appears in milliseconds on three 7-segment displays.

Final project for 2147210 Fundamentals of Digital Circuits, International School of Engineering, Chulalongkorn University.

<p align="center">
  <img src="media/circuit.jpg" height="480" alt="The full reaction timer circuit on five breadboards">
  &nbsp;
  <img src="media/schematic.jpg" height="480" alt="Hand-drawn schematic of the full circuit">
</p>

**Demo video:** [media/demo.mp4](media/demo.mp4) · **Full report:** [docs/Reaction_Time_Game_Report.pdf](docs/Reaction_Time_Game_Report.pdf)

## How it works

1. **START** triggers a 555 timer in monostable mode, which waits 1–5 s (set by a resistor), then sets a D flip-flop that turns on the green LED.
2. While the green LED is on, a 555 timer in astable mode (about 1 kHz, so 1 tick = 1 ms) clocks three cascaded 74HC390 decade counters: units, tens and hundreds, for a range of 0–999 ms.
3. 74LS47 BCD-to-7-segment decoders drive three common-anode displays, so the count is shown live.
4. **STOP** sets a second flip-flop, which resets the green LED flip-flop through XOR logic. The clock is cut off, and the display freezes on your reaction time.
5. **False start:** pressing STOP during the delay sets a third flip-flop, which lights the yellow LED and sounds a buzzer. The counter never starts.
6. **RESET** clears the counters and all flip-flops for the next trial.

## Parts

| Function | Components |
|---|---|
| Clock and start delay | NE555 timers (astable and monostable) |
| Counting | 74HC390 decade counters |
| Display | 74LS47 BCD-to-7-segment decoders, 3 common-anode 7-segment displays |
| Control logic | D flip-flops, inverter, AND and OR gate ICs |
| Inputs and outputs | START, STOP and RESET push buttons; green and yellow LEDs; piezo buzzer |

## Team

- Pannavit Hurattanapirom
- Siraphop Kamhangkhumphol
