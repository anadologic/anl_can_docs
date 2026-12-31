# Native CAN interface

Use `anl_can` when FPGA logic sends and receives the frames. The application supplies the frame storage. The AXI4-Lite wrapper adds FIFOs, registers and an interrupt around the same core.

![Processor or logic, CAN engine and external transceiver](images/architecture.svg)

Compile `anl_can_pkg`, `anl_can_bit_clock`, `anl_can_confinement`, `anl_can_protocol` and `anl_can` into one library, in that order. The file list also covers the AXI4-Lite wrapper.

## Clock, reset and pins

All host signals use rising edges of `clk`. `rstn` is a synchronous, active-low reset. Hold it low for at least two rising edges at startup and keep the clock running while the node is active. Connect `can_rx_i` to the receiver output of an external transceiver and `can_tx_o` to its transmitter input. Recessive is high. `can_rx_i` has a two-stage synchronizer inside the core.

After reset the node waits for 11 recessive bits before it takes part in bus traffic.

## Frame record

`anl_can_pkg.t_can_frame` holds one frame.

| Field | Use |
| --- | --- |
| `Id` | 29 bits, right-aligned. A standard ID uses bits 10 through 0. The core drives the upper bits to zero in a received standard frame. |
| `Ide` | 1 for a 29-bit identifier |
| `Rtr` | 1 for a remote request. It carries a DLC and no data. |
| `Dlc` | 0 through 8 data bytes. The core sends values 9 through 15 as given with eight bytes, and returns a received value unchanged. |
| `Data` | Eight bytes. `Data(0)` is first on the bus. Unused bytes of a received frame are zero. |

## Sending and receiving

| Step | Contract |
| --- | --- |
| Offer a frame | Drive `tx_frame_i` and lower `tx_fifo_empty_i`. |
| Handover | The core pulses `tx_fifo_rden_o` when it has no frame of its own and captures the frame on that clock edge. `tx_frame_i` may change afterwards. The pulse depends on `tx_fifo_empty_i` in the same clock. |
| Retransmission | The core repeats its copy after lost arbitration, after any error and after bus off. It does not ask for the frame again. |
| Success | `tx_ack_o` pulses once. The next frame may follow on the next clock. |
| Reset | Reset discards a frame that the core has taken but not sent. |
| Receive | Store `rx_frame_o` when `rx_fifo_wren_o` is high. It stays valid until the next start of frame. |
| Full storage | With `rx_fifo_full_i` high, a matching frame gives `rx_fifo_overflow_pulse_o` in place of a write. `status_o.Overflow` clears when space returns. |

The node acknowledges every valid frame, also when a filter rejects it or the storage is full. It never stores its own frame. Failed attempts leave no trace on the storage outputs.

Each of the four entries in `filter_bank_i` holds a 29-bit ID and mask. A one in the mask requires equality. A frame passes when **any** entry matches. An all-zero mask admits every frame. To accept a single ID, repeat its entry in all four places. These filters compare ID bits only. The [AXI filters](axil.md#filters) also cover the format and the remote flag.

With `loopback_i` high, a missing acknowledgment is not an error. The frame still leaves on `can_tx_o`. Connect `can_tx_o` to `can_rx_i` outside the core for this mode.

## Nominal bit timing

The bit rate is `clk / (quantum_clock_clks_i × (1 + time_segment1_i + time_segment2_i))`. The sample point follows the sync quantum and segment 1. Set the timing during reset and keep it constant during traffic.

![Twelve time quanta make one bit at 500 kbit/s](images/timing.svg)

These examples use a 24 MHz clock, segment 1 of 8, segment 2 of 3 and a jump width of 2. The sample point is at 75% of the bit. BRPR and BTR are the matching AXI register values.

| Nominal rate | Clocks per quantum | Nominal bit time | AXI BRPR | AXI BTR |
| --- | ---: | ---: | --- | --- |
| 125 kbit/s | 16 | 8 µs | `0x0F` | `0x0A7` |
| 250 kbit/s | 8 | 4 µs | `0x07` | `0x0A7` |
| 500 kbit/s | 4 | 2 µs | `0x03` | `0x0A7` |
| 1 Mbit/s | 2 | 1 µs | `0x01` | `0x0A7` |

A supported setting meets **all** of these limits.

- 8 to 25 quanta per bit
- Jump width no larger than either segment
- At least 5 clocks from the start of the bit to the sample point
- At least 2 clocks from the sample point to the end of the bit

One clock per quantum with segments 5 and 2 gives 1 Mbit/s at 8 MHz. Other settings are unsupported. They do not lock up the core, and it works again after a reset with a supported setting.

| Generic | Default | Effect |
| --- | --- | --- |
| `c_baud_rate_prescaler` | 1 | Range 1–64. `quantum_clock_clks_i` defaults to twice this value and accepts 1–256. |
| `c_sync_jump_width` | 3 | Default of `sync_jump_width_i`, 1–4 quanta |
| `c_time_segment1` | 8 | Default of `time_segment1_i`, 1–16 quanta |
| `c_time_segment2` | 3 | Default of `time_segment2_i`, 1–8 quanta |
| `c_triple_sampling` | false | Majority of the sample point and the two samples one and two quanta earlier. It needs segment 1 of at least 3. |

Only recessive-to-dominant edges synchronize, once between two sample points. The loop delay through both transceivers and the cable must fit in segment 1. In simulation two nodes with clocks 1.8% apart exchanged frames at 12 quanta per bit, segments 8 and 3 and a jump width of 2. A real bus also has delay and noise, so plan with a tighter tolerance.

## Status and errors

| Output | Meaning |
| --- | --- |
| `status_o.State` | Reset, error active, error passive or bus off |
| `status_o.ErrorWarning` | Either counter is 96 or more |
| `rx_err_cnt_o`, `tx_err_cnt_o` | Receive and transmit error counters (REC and TEC) |
| `bus_idle_o`, `bus_busy_o` | Never high together. Both are low in reset, while the node waits for 11 recessive bits, and in bus off. |
| `arbitration_lost_pulse_o` | The node lost arbitration and continues as a receiver |

Each detected error gives one clock pulse on one output. Latch the pulses if a slower host has to see them.

| Pulse | Cause |
| --- | --- |
| `ack_error_pulse_o` | No node acknowledged the frame |
| `bit_error_pulse_o` | The bus differs from the bit that the node drives |
| `stuff_error_pulse_o` | Six equal bits in the stuffed part of a frame |
| `form_error_pulse_o` | A dominant bit in a delimiter or in the end of frame |
| `crc_error_pulse_o` | A receiver found a wrong CRC |

The counters follow the CAN 2.0 rules. The node is error passive while either counter is 128 or more and goes bus off when TEC reaches 256. In bus off it drives recessive and neither acknowledges nor sends. REC reads zero and TEC counts down from 128, one step for each run of 11 recessive bits. After 128 runs the node is error active again and sends the frame it still holds. No host action is needed.

## Choices within the protocol

The CAN specification leaves some details open, and a monitor or a test bench can notice them.

- **Wrong stuff bit in a transmitter.** Outside arbitration it is a bit error, and TEC rises by 8. During arbitration it is a stuff error that does not change TEC.
- **Overwritten ACK bit.** A receiver that drives the ACK slot dominant and reads it recessive reports a bit error. REC rises by 1.
- **Successful reception.** REC goes down at the ACK slot. A form error later in the same frame is added on top.
- **Delivery.** A receiver delivers the frame at the last end-of-frame bit, whatever its level. A dominant level there starts an overload frame. For a transmitter it is a form error, and the frame is sent again.
- **Suspend transmission.** `bus_busy_o` stays high during the eight extra bits that an error-passive node waits after sending.
- **Overload frames.** The core answers overload conditions. It never requests a delay of its own.
