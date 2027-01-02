# AXI4-Lite CAN programming guide

`anl_can_axil` puts registers, frame FIFOs and one interrupt in front of the CAN core. The bus ports are named `s_axi_*` and form a 32-bit AXI4-Lite slave with independent address and data channels. Connect `can_rx_i` and `can_tx_o` to an external transceiver. `irq_o` is an active-high level. Bit zero is the least significant bit, and all offsets are hexadecimal byte offsets.

## Clocks and configuration

| Port | Use |
| --- | --- |
| `s_axi_aclk` | Bus and register clock. It must be at least as fast as `can_clk`. |
| `can_clk` | CAN core clock, from 8 MHz for 1 Mbit/s. The two clocks may be asynchronous. Keep both running. |
| `s_axi_aresetn` | Active-low reset, synchronous to `s_axi_aclk`. It also resets the CAN side, which leaves reset in step with `can_clk`. |

Missing `can_clk` edges delay the end of a reset and stall reads of ECR and SR while the controller is enabled.

| Generic | Default | Selection |
| --- | --- | --- |
| `C_CAN_RX_DPTH`, `C_CAN_TX_DPTH` | 2, 2 | Each FIFO holds 2, 4, 8, 16, 32 or 64 complete frames |
| `C_CAN_NUM_ACF` | 0 | 0 through 4 acceptance filters |
| `C_S_AXI_ADDR_WIDTH` | 8 | 8 through 32. Supply local addresses. Nonzero bits above bit 7 return DECERR. A Vivado block design assigned 4 KB. Use 12 for that range, or the registers repeat every 256 bytes. |
| `C_S_AXI_DATA_WIDTH` | 32 | Fixed at 32 |

Apply `axi_can_cdc.xdc` to each instance in implementation, after both clocks are defined. The [IP Catalog package](../reports/reproduction.md#ip-catalog-package) does this for you. If fixed logic drives the bus and never writes the priority buffer, synthesis removes that buffer. The constraint file allows this. The [timing report](../reports/timing.md#clock-crossings) describes the crossings.

## Start at 500 kbit/s

1. Apply both clocks and reset. At a 24 MHz CAN clock, enter configuration by clearing CEN in SRR. Wait for SR bit 0.
2. Set BRPR to `0x03` and BTR to `0x0A7`. Use MSR `0x02` for local loopback or `0x00` for normal operation. Set up filters and interrupt enables if needed.
3. Set SRR to `0x02`. Poll SR for loopback (`0x02`) or normal (`0x08`) with a system timeout. Use the [bit timing table](native.md#nominal-bit-timing) for other nominal rates.
4. Confirm the selected TX buffer has space. Write all four words. Observe TXOK and, in loopback, RXOK. Read the received frame in order. Clear serviced events through ICR.

In loopback the frame stays inside the controller, and `can_tx_o` remains recessive.

## Register map

| Offset | Name | Access and meaning |
| --- | --- | --- |
| `00` | SRR | Bit 1 enables the selected mode. Write bit 0 to start software reset. |
| `04` | MSR | Bit 1 requests loopback in configuration. Bit 0 requests sleep. Loopback takes priority. |
| `08` | BRPR | Bits 7–0 encode clocks per time quantum minus one. Writable in configuration. |
| `0C` | BTR | Bits 8–7 encode jump width, 6–4 segment 2 and 3–0 segment 1. Each encodes its value minus one. Writable in configuration. |
| `10` | ECR | Read receive count in bits 15–8 and transmit count in 7–0. |
| `14` | ESR | Write ones to clear sticky ACK, bit, stuffing, form and CRC errors in bits 4 through 0. |
| `18` | SR | Read queue, error and mode status. |
| `1C / 20 / 24` | ISR / IER / ICR | Read pending events, set enables, or write ones to clear pending events. |
| `30 / 34 / 38 / 3C` | TX FIFO | Write ID, DLC, DW1, DW2. The fourth accepted write queues a frame. |
| `40 / 44 / 48 / 4C` | Priority TX | Same layout. One pending frame can precede queued traffic. |
| `50 / 54 / 58 / 5C` | RX FIFO | Read ID, DLC, DW1, DW2. The completed DW2 response removes the head. |
| `60` | AFR | Enable available filter pairs in bits 0 to 3. |
| `64 / 68` through `7C / 80` | AFMR / AFIR | Mask and ID words for each pair at an eight-byte stride. |

Reserved words inside the window return zero and ignore writes. Outside the window, accesses receive DECERR. Serialize each four-word transaction. A read from an empty RX FIFO returns zero and raises RXUFLW. Treat the returned data as invalid.

## Frame words

| Word | Encoding |
| --- | --- |
| ID, standard | Put ID in bits 31–21 and RTR in bit 20. Clear the lower 20 bits. |
| ID, extended | Put ID bits 28–18 in 31–21, set bits 20 and 19, put ID bits 17–0 in 18–1 and RTR in bit 0. |
| DLC | Four-bit length in bits 31–28. Use 0–8. |
| DW1 / DW2 | Bytes 0–3 and 4–7, most significant byte first in each word. Always transfer both words, including for a remote request. |

For standard ID `0x123` and payload `CA 4E` the sequence is `0x24600000`, `0x20000000`, `0xCA4E0000`, `0x00000000`. A priority frame cannot replace the active frame during arbitration loss or retry.

## Filters

Each enabled pair compares all 32 bits of the encoded ID word, including format and remote flags. Mask bits set to one require equality. Any matching enabled pair accepts the frame. With no pair enabled, all frames pass. Disable a pair and wait for SR bit 11 to clear before editing it. Wait for each update to finish before issuing another. Mask and ID storage survive reset. Enable bits for unavailable pairs remain zero.

## Status and interrupts

SR bits 11, 10 and 9 indicate filter update busy, TX FIFO full and priority buffer full. Bits 8–7 encode configuration (0), error active (1), bus off (2) or error passive (3). Bits 6–0 report error warning, bus busy, bus idle, normal, sleep, loopback and configuration.

| ISR, IER, ICR bits | Events from high bit to low bit |
| --- | --- |
| 11–8 | Wake, sleep, bus off, error |
| 7–4 | RX nonempty, overflow, underflow, RX success |
| 3–0 | Priority buffer full, TX FIFO full, TX success, arbitration lost |

`irq_o` is a registered active-high level. A simultaneous hardware event wins over an ICR clear. Allow one AXI cycle low before reassertion. Clearing CEN clears pending bits in `0xF53` while the `0x0AC` subset persists until serviced. Loopback can set RXOK and TXOK together. An event bit cannot count multiple frames.

## Software

The C driver checks and sets the configuration, sends and receives frames, changes filters and acknowledges events. The register header names every offset and bit in this guide. The MicroBlaze example uses both with an interrupt controller.

## Compatibility limits

The layout follows the programming model of AMD DS791 with these differences.

- During bus-off recovery REC reads zero and TEC counts down from 128.
- ACFBSY marks the publication of a filter change.
- One SR read combines FIFO flags from the bus clock with CAN status from the CAN clock. ECR and SR reads are separate snapshots.
- The error rules are those of the [native core](native.md#choices-within-the-protocol).

Check an existing driver against these points before using it.
