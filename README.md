![Packet processor chip: checks every packet in hardware, then forwards, rewrites or drops it](img/header.png)

# Packet processor chip (PP-1)

A network packet processor in silicon, designed from RTL to final layout in TSMC 180 nm. Packets arrive one byte per clock. The chip has to verify the checksum, match the destination against its rules, and forward, rewrite or drop the packet, with no software involved. A rewritten packet leaves with a new, valid checksum.

**[Interactive walkthrough](https://kkaziruk.github.io/packet-processor-chip/)**: follow one packet through the chip, then watch the layout come together. Use the arrow keys or Space.

Designed by Kevin Vuong, Solbee Kang and Kaza-Zack Kazirukanyo (team "Delays or Dilly-Dallys") for Digital Integrated Circuits, CSE 30342, University of Notre Dame, Fall 2026. Project M27036.

**Status:** design complete, tapeout planned for January 6, 2027. The chip has not been manufactured yet, so every number below comes from the design tools.

## What it does

```
        ┌───────────┐   ┌──────────┐   ┌────────────┐   ┌──────────────────┐
byte ──►│  length   │──►│  CRC-8   │──►│ rule table │──►│ forward          │
in      │  matches? │   │  valid?  │   │ match/mask │   │ rewrite + new CRC│──► byte out
        └─────┬─────┘   └────┬─────┘   └─────┬──────┘   └──────────────────┘
              └───── fail ───┴──── no match ─┴──► drop
```

- Packets are 4 to 36 bytes: source, destination, type and length, up to 32 bytes of payload, then the CRC.
- The CRC-8 uses polynomial `0x07` and processes a full byte per clock.
- Each rule compares the masked destination with a value. The first match decides what happens.
- A rewrite changes the destination, then goes back through the CRC states so the packet leaves with a valid checksum.
- One ten-state machine controls all of it.

## Results

| | |
|---|---|
| Process and die | TSMC 180 nm, 900 × 900 µm, 32 pads |
| Clock | 100 ns, worst slack +90.6 ns after signoff |
| Power | 2.59 mW |
| Supply drop | 3.2 mV static, 1.7 mV dynamic, on 1.8 V |
| Functional coverage | 99.86% block, 100% state machine, from 5 directed tests |
| Manufacturing test | 9 scan chains, 273 patterns, 99.41% fault coverage |
| Equivalence checks | 2 of 2 passed (generic to mapped, mapped to optimized) |

The logic fills 14% of the core. The pads set the size of the die, not the design. Antenna checks are clean. The remaining design-rule results come mostly from the foundry's pads and seal ring, and were waived with a written reason for each.

## Design flow

RTL and simulation, synthesis and scan insertion (Genus), equivalence checking, test patterns, place and route (Innovus), then seal ring, fill and design-rule checks (Virtuoso, PVS).

## This repository

The walkthrough website, built by Kaza-Zack Kazirukanyo with Three.js. The chip itself is the work of the whole team. This repository does not contain the RTL or the layout database.

```bash
python3 -m http.server    # then open http://localhost:8000
```
