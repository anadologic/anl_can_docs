# Nexys A7-100T validation record

**4 of 4 runs with a PEAK adapter and 6 of 6 runs of the supplied examples passed.** Both cores exchanged frames with a PEAK PCAN-USB adapter on a CAN bus at 500 kbit/s and at 1 Mbit/s. The PC checked **10,046 answers in each run**. Every answer was correct, and the FPGA counted no bus error.

The adapter runs took place on 31 December 2026 with version 1.0.0. The [example runs](#supplied-examples) followed on 2 January 2027 with version 1.0.1. Both versions have the same RTL.

[Adapter runs (CSV)](nexys_a7_20261231.csv) · [Example runs (CSV)](examples_20270102.csv) · [Reproduction](reproduction.md) · [Timing](timing.md) · [Utilization](utilization.md) · [Simulation](verification.md)

## Hardware setup

The bus has two nodes. One is the core in the FPGA, the other is a CAN adapter from another vendor on a PC.

![Test bench with a Nexys A7-100T, a small transceiver board, three bus wires and a PEAK PCAN-USB adapter. Numbered labels name each part.](../docs/images/bench_overview.jpg)

| Part | Configuration |
| --- | --- |
| FPGA board | Digilent Nexys A7-100T with `xc7a100tcsg324-1`, one CAN node |
| Transceiver | Adafruit CAN Pal with a TJA1051T/3, on Pmod JA |
| Other node | PEAK PCAN-USB adapter, IPEH-002021, with the vendor driver on a Windows PC |
| Bus | Short jumper wires, two nodes, one 120 Ω termination on the transceiver board |
| FPGA bit timing | 24 MHz CAN clock, 12 quanta per bit, segments 8 and 3, jump width 2, sample point at 75% |
| Adapter bit timing | Set to a sample point of 87.5% at 500 kbit/s and 75% at 1 Mbit/s |

The FPGA board is switched off in the photographs. Their background was replaced, and the serial number of the adapter is covered. They show the wiring and do not record the position of the termination switch during the runs.

### FPGA board to transceiver

![Pmod JA with gray, red, black and brown wires, and the pin header of the transceiver board with the pins Vcc, GND, RX, TX and SLNT.](../docs/images/bench_header.jpg)

| Pmod JA | Wire | Transceiver | Purpose |
| --- | --- | --- | --- |
| JA1, FPGA pin C17 | Gray | TX | Transmit data from the core |
| JA2, FPGA pin D18 | Red | RX | Receive data to the core |
| JA5, GND | Black | GND | Common ground |
| JA6, 3V3 | Brown | Vcc | 3.3 V supply, which also keeps RX at 3.3 V logic |
| JA11, GND | Black | SLNT | Low selects normal mode. In silent mode the transceiver cannot send. |

TX goes to TX and RX goes to RX. These names describe the CAN controller side, so the two wires are not crossed as in a serial link.

### Transceiver to adapter

![Screw terminals of the transceiver board with CANL, ground and CANH, and the 9-pin D-sub connector of the adapter with wires on pins 2, 3 and 7.](../docs/images/bench_bus.jpg)

| Transceiver terminal | Wire | Adapter D-sub | Signal |
| --- | --- | --- | --- |
| H | Orange, then black | Pin 7 | CANH |
| Middle | White | Pin 3 | Ground |
| L | Purple | Pin 2 | CANL |

Set the termination switch of the transceiver board to ON. It puts 120 Ω between CANH and CANL. The adapter has no termination by default. A longer bus needs 120 Ω at both ends.

### Prepare the bench

1. Switch the FPGA board off and connect the wires of both tables.
2. Set the termination switch to ON.
3. Connect both USB cables to the PC and switch the board on. Close other programs that use the adapter.
4. Set SW1. Down selects 500 kbit/s and up selects 1 Mbit/s.
5. Load the test image over USB. After a later change of SW1, press **CPU RESET**, because the switch is read when reset ends.
6. Check the LEDs. LD0 is on when the design runs, LD1 is on at 1 Mbit/s and LD7 is on in the AXI4-Lite design.
7. Start the PC program with the same bit rate.

## Results with the adapter

| Core | Nominal rate | Correct answers | Bus errors | Lost arbitrations |
| --- | --- | ---: | ---: | ---: |
| `anl_can` | 500 kbit/s | 10,046 / 10,046 | 0 | 2,441 |
| `anl_can_axil` | 500 kbit/s | 10,046 / 10,046 | 0 | 2,488 |
| `anl_can` | 1 Mbit/s | 10,046 / 10,046 | 0 | 0 |
| `anl_can_axil` | 1 Mbit/s | 10,046 / 10,046 | 0 | 0 |

A lost arbitration is normal on a CAN bus. Both sides start together, the lower identifier wins and the other frame is sent again. The AXI4-Lite design counts interrupt events, so two losses close together can count once.

## What each adapter run checks

Each run had these steps. The program stops at the first difference.

1. Send 46 requests one at a time. They cover standard and extended data and remote frames with every length from 0 to 8, the limits of the identifier range and four fixed data patterns.
2. Send four frames with an identifier that the node must ignore. No answer may arrive.
3. Send 10,000 random requests with up to 16 waiting, so that requests and answers share the bus. Compare the identifier, format, remote flag, length and data of each answer in order.
4. Read the counters of the FPGA. The number of requests must match, the error count and the transmit error counter must be zero, and the node must be error active.

## Images

The test designs of the adapter runs answer each request with the same format, remote flag and length, the lowest identifier bit set and every data byte inverted. The AXI4-Lite design has a 100 MHz bus clock, a 64-frame RX FIFO, a 16-frame TX FIFO and four filters. It uses the interrupt, sends the answers through the TX FIFO and reports its counters through the priority buffer.

The images were loaded into volatile FPGA memory. Both test designs met timing after routing. They are lab fixtures and not part of the package.

| Test image | Bitstream SHA-256 |
| --- | --- |
| Native | `486d1879bee573383100c3a686be5446f3b4c2c82ebae9f6af194b508e646600` |
| AXI4-Lite | `ced0361e8806aac1794422e742d227cedc2226e33cfa39c964a69dc331db9480` |

## Supplied examples

The three board examples of this package ran on the Nexys A7-100T at both rates. Only the USB cable was connected. SW0 was down, so both CAN nodes shared a bus inside the FPGA. The host script loaded each image, read the result line and compared the number of frames and their CRC-32 with its own calculation.

| Design | Rate | Result line | Frames | Bus errors |
| --- | --- | --- | ---: | ---: |
| Native | 500 kbit/s | `CAN N I 05 00 0058 0000 95452BC8` | 88 / 88 | 0 |
| AXI4-Lite | 500 kbit/s | `CAN A I 05 00 0058 0000 95452BC8` | 88 / 88 | 0 |
| MicroBlaze | 500 kbit/s | `CAN M I 05 00 0058 0000 95452BC8` | 88 / 88 | 0 |
| Native | 1 Mbit/s | `CAN N I 10 00 0058 0000 95452BC8` | 88 / 88 | 0 |
| AXI4-Lite | 1 Mbit/s | `CAN A I 10 00 0058 0000 95452BC8` | 88 / 88 | 0 |
| MicroBlaze | 1 Mbit/s | `CAN M I 10 00 0058 0000 95452BC8` | 88 / 88 | 0 |

The MicroBlaze firmware also checked an acceptance filter on each node in loopback before it sent the frames.

| Example image | Bitstream SHA-256 |
| --- | --- |
| Native | `7b8f290f70f7fdeeb43e3b4f70fdcbba3b869a41baf06d48c166f84ce7c6551a` |
| AXI4-Lite | `012311e445660fa5fcf44d03ce56bee000e691c7aa6270858009c3147cbef568` |
| MicroBlaze | `3dfc02a8b83de4203feb39d4f85ff9d7fb8b16e9a7467170f26d3e26518356f7` |

## Scope

These runs do not show the following.

- **Arbitration at 1 Mbit/s on a cable.** No request and answer started together at this rate. The supplied examples tested arbitration at 1 Mbit/s on the board, but with the bus inside the FPGA.
- **Error handling.** Disturbed frames, a missing acknowledgment, bus-off recovery and sleep were tested in [simulation](verification.md) only.
- **Difficult buses.** Long cables, two terminations, more than two nodes, noise and other bit rates were not tested. The [clock offset test](verification.md#clock-tolerance) was also a simulation.
- **The supplied examples on a cable.** They ran with the bus inside the FPGA. Their external mode needs two transceivers and was tested in simulation only.
- **ISO 11898-1 conformance.** No conformance test was run, and the core is not certified.

Test your own system with its final cable, termination, transceivers and nodes.
