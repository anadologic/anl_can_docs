# CAN timing and clock crossings

**Both cores and the three board designs met timing.** Vivado 2023.2 placed and routed them. Slack is in nanoseconds.

## Cores alone

Each core was routed out of context for `xc7a100tfgg484-2`. The AXI4-Lite version has four-frame FIFOs and four acceptance filters.

| Check | `anl_can` | `anl_can_axil` |
| --- | ---: | ---: |
| Clocks | 24 MHz | 100 MHz bus, 24 MHz CAN |
| Setup slack | +30.365 | +2.150 |
| Hold slack | +0.145 | +0.034 |
| Pulse width slack | +20.333 | +3.870 |
| Routing errors | 0 | 0 |
| Latches and combinational loops | 0 | 0 |
| Unconstrained internal endpoints | 0 | 0 |

In the AXI4-Lite version the worst setup path is in the 100 MHz bus clock and the worst hold path in the 24 MHz CAN clock. Paths through the ports are not covered, because their delays depend on the surrounding design. Repeat the timing analysis in the complete system.

### Native maximum clock

The native core was routed again with tighter clock constraints on the same part.

| Clock | Setup slack | Hold slack | Result |
| ---: | ---: | ---: | --- |
| 80 MHz | +1.834 | +0.178 | Met |
| 90 MHz | +0.731 | +0.159 | Met |
| 100 MHz | +1.159 | +0.145 | Met |
| 110 MHz | +0.681 | +0.138 | Met |
| 115 MHz | +0.493 | +0.143 | Met |
| **120 MHz** | **+0.110** | **+0.143** | **Met** |
| 125 MHz | -0.092 | +0.113 | Failed |
| 130 MHz | -0.372 | +0.113 | Failed |

**120 MHz is the highest clock that passed.** It applies to the core alone, on this part and with these tool settings. A full design leaves less room, and slack does not fall evenly between runs because each one is placed anew. The bus rate does not need a fast clock. 1 Mbit/s works from 8 MHz.

## Clock crossings

`s_axi_aclk` and `can_clk` may be asynchronous. The constraint file limits each crossing with a maximum delay, and nine groups of related bits also have a bus skew limit. Its only false path is the asynchronous reset input of the CAN clock domain. It uses no clock group, so an unknown crossing stays visible in the timing report.

The audit passed on the routed core. It checks the number, type and clocks of the registers in each of 15 crossing groups, the `ASYNC_REG` properties, that each of the 17 maximum delays and nine bus skew limits applies to every intended path, and that `report_cdc` lists nothing outside the known groups.

| Crossing | Method | Rows in `report_cdc` |
| --- | --- | --- |
| Control levels and event toggles | Two-stage synchronizers | 3 CDC-1, 13 CDC-3, 1 CDC-6 |
| FIFO pointers | Gray code through two stages | 4 CDC-3, 4 CDC-6 |
| FIFO contents | Read after the pointer has crossed | 99 CDC-1, 99 CDC-15 |
| Mailbox request and acknowledge | Two-stage synchronizers | 8 CDC-3 |
| Mailbox contents | Held stable from request to acknowledge | 382 CDC-15 |
| Bit timing registers | Change only while the controller is disabled | 2 CDC-4 |
| Reset of the CAN clock domain | Asynchronous assertion, two-stage release | 1 CDC-9 |

Vivado rates CDC-1 and CDC-4 as critical because it cannot see these protocols. **Your own report will show 104 critical rows for this configuration.** They are the ones in the table. The smallest bus skew slack is +9.172 ns.

Two kinds of rows depend on your design. The reset row becomes CDC-11 if one register drives the reset of two cores. The receive pin can add a CDC-1 and a CDC-3 row, because two synchronizers read it. The audit accepts these rows and checks both structures.

Vivado also gives four methodology warnings about the bus skew limits on the bit timing registers, which have fanout and logic in their paths. The values are static while the controller runs. One TIMING-9 warning repeats the CDC-1 finding.

## Nexys A7-100T designs

The complete board examples use `xc7a100tcsg324-1`. Each has two CAN nodes, the test logic and a 24 MHz clock from an MMCM. The MicroBlaze design also has a processor at 100 MHz with its memory and peripherals.

| Check | Native | AXI4-Lite | MicroBlaze |
| --- | ---: | ---: | ---: |
| Setup slack | +30.635 | +0.960 | +0.549 |
| Hold slack | +0.101 | +0.023 | +0.013 |
| Longest transmit pin delay | 9.581 ns | 11.476 ns | 11.216 ns |
| Routing errors | 0 | 0 | 0 |

The AXI4-Lite and the MicroBlaze design passed the same crossing audit for both instances. The transmit pin delay counts from the clock edge to the FPGA pad. It adds to the transceiver and cable delay and must fit in segment 1. All three images [ran on the board](validation.md#supplied-examples). The [test with the PEAK adapter](validation.md#images) used other images.
