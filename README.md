# Power Distribution Board

48 V power distribution board for the BevoBot humanoid. Designed in KiCad 10.

**Status:** the schematic is at rev C. PCB layout has not started yet.

## What it does

- **Input:** 13S Li-ion pack (54.6 V full) on M5 studs (BAT+ / BAT−), with an 80 A main fuse.
- **Hot-swap (LM5069):** inrush control, current limit, and under/overvoltage lockout. It switches two paralleled high-side N-MOSFETs. SW2 turns the board on and off.
- **Fused outputs:** six motor outputs and one Jetson output, each with its own MINI 58 V blade fuse.
- **5 V / 1 A buck (LM5164):** for logic and accessories.
- **Brake chopper (page 2):** clamps regen energy into an off-board brake resistor. It turns on above 56.3 V and off below 55.3 V, and a thermal switch on the resistor disables it.

## Layout

```
power_distribution_board/
  power_distribution_board.kicad_pro   KiCad project
  power_distribution_board.kicad_sch   root sheet
  brake_chopper.kicad_sch              brake chopper sub-sheet
  pdb_parts.kicad_sym / .pretty        project symbol and footprint library
  brake_chopper.kicad_sym / .pretty    brake chopper symbol and footprint library
  datasheets/                          part datasheets; README.md lists them by reference designator
```

The symbol and footprint libraries are project-local (see `sym-lib-table` and `fp-lib-table`), so the project opens without any extra library setup.
