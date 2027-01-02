# AnadoLogic CAN

**Classical CAN 2.0A/B for FPGA logic and AXI4-Lite systems**

`anl_can` · v1.0.1 · 2 January 2027

[**Open the datasheet (PDF)**](docs/anl_can_datasheet.pdf) · [Native interface](docs/native.md) · [AXI registers and interrupts](docs/axil.md) · [Board results](reports/validation.md) · [License](LICENSE) · [Release notes](CHANGELOG.md)

Connect FPGA logic or a processor to a Classical CAN network. The VHDL-93 controller supports standard and extended identifiers, data and remote frames with up to eight bytes, arbitration, automatic retransmission, error confinement and bus-off recovery. A physical bus needs an external transceiver. CAN FD is not supported. The package includes the source, a Vivado IP Catalog package, self-checking tests for Vivado XSim and QuestaSim, a C driver and three Nexys A7-100T designs, one of them with a MicroBlaze.

![Processor or logic, CAN engine and external transceiver](docs/images/architecture.svg)

## Choose an interface

| | Native | AXI4-Lite |
| --- | --- | --- |
| Top level | `anl_can` | `anl_can_axil` |
| Host | FPGA logic | Processor or AXI4-Lite master |
| Frame storage | Supplied by the application | RX and TX FIFOs of 2 to 64 frames and a priority transmit buffer |
| Acceptance | Four ID and mask pairs | Up to four filters on ID, format and remote flag |
| Events | One-clock pulses and status | Twelve sources on one interrupt |
| Clocks | One | Separate bus and CAN clocks |

A 24 MHz clock gives 125 kbit/s, 250 kbit/s, 500 kbit/s and 1 Mbit/s with the settings in the [timing guide](docs/native.md#nominal-bit-timing).

![500 kbit/s bit timing with sampling at 75 percent](docs/images/timing.svg)

## What was tested?

**4 of 4 hardware runs passed** on the Nexys A7-100T. A PC sent 40,184 requests through a PEAK PCAN-USB adapter over a physical CAN bus and compared every answer.

![A PC sends requests through a PEAK PCAN-USB adapter and a short CAN bus. A transceiver board connects the bus to the Nexys A7, where the FPGA answers.](docs/images/bench_overview.jpg)

| Nominal rate | Native | AXI4-Lite | Bus errors |
| --- | ---: | ---: | ---: |
| 500 kbit/s | 10,046 correct answers | 10,046 correct answers | 0 |
| 1 Mbit/s | 10,046 correct answers | 10,046 correct answers | 0 |

Each run covered standard and extended identifiers, data and remote frames and every length from 0 to 8 bytes. At 500 kbit/s both sides also competed for the bus, and the core lost and repeated more than 2,400 arbitrations in each run. The three board examples of the package also [ran on the Nexys A7-100T](reports/validation.md#supplied-examples). The adapter tests used one short two-node bus. Error handling was tested in simulation only, and no ISO 11898-1 conformance test was run.

## Inspect the evidence

| Report | What to look for |
| --- | --- |
| [Verification](reports/verification.md) | 56 tests pass in QuestaSim and Vivado XSim. They executed every statement and branch of the native core and caught 42 of 42 injected faults. |
| [Utilization](reports/utilization.md) | 536 LUTs for the native core on Artix-7. 2,650 LUTs for the AXI4-Lite version with four-frame FIFOs and four filters. No block RAM or DSPs. |
| [Post-route timing](reports/timing.md) | Both cores and three Nexys A7-100T designs met timing. Check the clock crossing audit and the maximum clock of the native core. |
| [Hardware validation](reports/validation.md) | Bench photographs, [wiring](reports/validation.md#hardware-setup), test steps, image hashes, [the four runs](reports/nexys_a7_20261231.csv) and [the example runs](reports/examples_20270102.csv) in CSV. |
| [Reproduction](reports/reproduction.md) | Tool versions, input fingerprints and the IP Catalog checks across nine AMD families. |

## Commercial package

Individuals and organizations can purchase the IP. The purchaser may use and modify it indefinitely, with no limit on projects, products, units, sites or locations, and may sell finished products that contain it. The IP itself may not be redistributed, resold or shared with any other party. Read the complete [commercial license](LICENSE) before purchase. It disclaims warranties and limits liability to the extent permitted by law.

This repository contains documentation and test evidence. The customer ZIP contains the implementation, tests, scripts, board examples, the C driver and the same license. See the [documentation notice](NOTICE.md).

[AnadoLogic](https://www.anadologic.com/) · [Contact the engineering team](mailto:info@anadologic.com)
