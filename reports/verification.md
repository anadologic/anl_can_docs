# CAN verification

**All 56 tests passed in QuestaSim 10.7c and in Vivado XSim 2023.2 on 1 January 2027.** The RTL was compiled as VHDL-93 and the self-checking benches as VHDL-2008. This report covers simulation only. The [hardware test](validation.md) has its own report.

## Test totals

| Group | Tests | Checks | QuestaSim | XSim |
| --- | ---: | ---: | --- | --- |
| Native core | 28 | 109,939 | Passed | Passed |
| AXI4-Lite controller | 20 | 46,838 | Passed | Passed |
| Nexys A7-100T designs | 8 | Result line | Passed | Passed |

Both simulators made the same number of checks in every test. The test list names all tests and their FIFO and filter settings.

## Native core

The bench puts up to three cores on a wired-AND bus with an independent model of a CAN node. The model has its own encoder, receiver and bit clock and uses no function from the RTL. A test between copies of the same core would not show an error that all copies share.

| Area | What the tests cover |
| --- | --- |
| Frames | Every length from 0 to 8, DLC 9 to 15, standard and extended, data and remote frames, reserved bits of either level, stuff bit after the CRC, reference bit streams |
| Arbitration | Random frames from several nodes that start together, standard against extended frames with the same base ID, loser receives and acknowledges the winner |
| Errors | One disturbed bit at each position of a frame, error and overload frames, passive flags, late dominant bits |
| Counters | Each counting rule with its exceptions, the warning, passive and bus-off limits, recovery after 128 runs of 11 recessive bits |
| Frame spacing | Start in the third intermission bit, back-to-back frames, suspend transmission |
| Bit timing | Supported combinations of quanta, segments and jump width, 1 Mbit/s at 8 MHz, sample point position, resynchronization, hard synchronization, majority sampling |
| Host side | Handover, filters, full storage, loopback, reset at every bit of a sent and of a received frame |

### Clock tolerance

Two nodes exchanged frames without an error with clocks up to **1.8% apart**. The setting was 12 quanta per bit, segments 8 and 3 and a jump width of 2. The search used steps of 0.1% in both directions. The bus had no delay and no noise.

## AXI4-Lite controller

Separate read and write tests cover each register group, reserved addresses, partial byte strobes, held responses and address-first and data-first writes. Traffic tests cover both FIFOs at two depths, the priority buffer, no, two and four filters, loopback, sleep and wake-up, the error registers, bus off and all twelve interrupt sources. The bus and CAN clocks are asynchronous.

XSim 2023.2 corrupts local vectors that a procedure holds across a wait. For this reason two vectors in `check_config_exit_timing` are computed where they are used. The steps and limits of the test are the same in both simulators.

## Board designs

The bench runs the complete Nexys A7-100T designs from the board clock to the serial output and decodes the result line. Each scenario ran with the native and the AXI4-Lite design. The AXI4-Lite nodes send through the transmit FIFO and the priority buffer in turn.

| Scenario | Expected result | Result |
| --- | --- | --- |
| Bus inside the FPGA, 500 kbit/s | 88 frames, no error, CRC-32 `95452BC8` | 2/2 passed |
| External bus with 240 ns transceiver loop delay, 1 Mbit/s, two passes | The same frames and CRC-32 in both passes | 2/2 passed |
| Node B disconnected | Code `01`, no frames | 2/2 passed |
| One disturbed bit on the external bus | All frames arrive, code `06` | 2/2 passed |

The bench shortens the start delay and the timeout. It keeps the clocks and the baud rate. The CRC-32 matches an independent calculation in the host script.

### MicroBlaze design

A separate bench runs the compiled firmware on the processor model of Vivado XSim at 1 Mbit/s. The nodes are two instances of the IP Catalog package. The firmware checked a filter on each node, sent the 88 frames and served the interrupts. The CRC-32 and the LEDs were correct with the bus inside the FPGA and with an external bus that has a 240 ns transceiver loop delay. QuestaSim did not run this bench.

## C driver

The host test runs the driver against a register model on the PC. It passed 669 checks. They cover the offsets and bit masks, the limits of every setting, the order of the accesses, filter changes, events that are pending at the start, and each error result. The driver was also changed in 24 ways, for example with a wrong mask or a missing wait. The test failed in all 24 cases.

## Injected RTL faults

Each of 42 copies of the RTL received one fault and ran the native or the AXI4-Lite group in QuestaSim. The tests caught **42 of 42**. A native copy without a fault passed all tests. The [list](faults_20270101.csv) names the first test that failed for each fault.

| Source | Injected faults |
| --- | --- |
| Bit clock | Sample one quantum early and late, no resynchronization, no hard synchronization, jump width ignored, no majority vote |
| Protocol | CRC polynomial, missing CRC error, ACK after a CRC error, stuff length, missing last stuff bit, SRR outside arbitration, end of frame, intermission and suspend rules, exceptions of the counting rules, length of a recovery run |
| Error confinement | Wrong penalties and rewards, counter limits, passive and bus-off thresholds, REC in bus off, number of recovery runs |
| Native top level | Filter mask bit, write into full storage, frame not captured |
| AXI4-Lite | Byte strobes, address window, order of the priority buffer |

These faults are a sample. They show that the benches notice mistakes of this kind, and not that no mistake is left.

## Coverage

QuestaSim recorded coverage of the RTL during the full regression.

| Unit | Statements hit | Branches hit |
| --- | ---: | ---: |
| `anl_can_bit_clock` | 46 / 46 | 28 / 28 |
| `anl_can_confinement` | 25 / 25 | 25 / 25 |
| `anl_can_protocol` | 202 / 202 | 226 / 226 |
| `anl_can` | 30 / 30 | 19 / 19 |
| `anl_can_fifo` | 52 / 52 | 18 / 18 |
| `anl_can_mailbox` | 29 / 29 | 12 / 12 |
| `anl_can_axil` | 721 / 736 | 365 / 388 |
| `anl_can_axil_pkg` | 166 / 184 | 50 / 68 |
| **Total** | **1,271 / 1,304 (97.47%)** | **743 / 784 (94.77%)** |

**Every statement and branch of the native core was executed.** The gaps are in the AXI4-Lite wrapper. They are fallback branches for register reads that an earlier branch already serves, defaults of functions that no caller reaches, and a status read that meets a full request mailbox. Condition terms, toggles and FSM transitions have gaps too. Questa's merged figure over all enabled metrics is **93.95%**.

The figures include the cores inside the board designs, but not the test logic around them. Coverage shows what the tests executed. It does not prove that the core is correct.
