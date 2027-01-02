# CAN resource use

Vivado 2023.2, after routing. The cores use no block RAM and no DSP blocks. The FIFOs use distributed RAM.

## Cores alone

The part is `xc7a100tfgg484-2`. The AXI4-Lite version has four-frame FIFOs and four acceptance filters.

| Resource | `anl_can` | `anl_can_axil` |
| --- | ---: | ---: |
| Slice LUTs | 536 | 2,650 |
| LUTs as logic | 536 | 2,514 |
| LUTs as distributed RAM | 0 | 136 |
| Slice registers | 296 | 3,069 |
| Share of 63,400 LUTs | 0.85% | 4.18% |

The smallest AXI4-Lite configuration, with two-frame FIFOs and no filters, is in the [IP Catalog table](reproduction.md#ip-catalog-package). Four filters cost most of the difference, because their masks and IDs are stored on both sides of the clock crossing.

## Where the logic is

| Part of `anl_can_axil` | LUTs | Registers |
| --- | ---: | ---: |
| CAN core | 619 | 295 |
| Registers, interrupts and bus logic | 265 | 1,922 |
| Transmit FIFO | 424 | 24 |
| Receive FIFO | 295 | 24 |
| Priority buffer | 370 | 208 |
| Filter update mailbox | 419 | 530 |
| Status mailboxes | 268 | 66 |

Vivado moves and combines LUTs across these borders, so the rows do not add up exactly to the total.

## Nexys A7-100T designs

| Resource | Native | AXI4-Lite | MicroBlaze |
| --- | ---: | ---: | ---: |
| Slice LUTs | 1,393 | 4,662 | 7,302 |
| LUTs as memory | 0 | 272 | 411 |
| Slice registers | 1,356 | 4,824 | 7,930 |
| Block RAM tiles | 0 | 0 | 32 |
| DSP blocks | 0 | 0 | 3 |

Each design holds two nodes, a test sequencer or a processor, and a serial result line. The MicroBlaze design has FIFOs of 16 frames and four filters in each node. Its block RAM is the 128 KB program memory, and its DSP blocks belong to the multiplier of the processor. Do not use these totals as the cost of one core.
