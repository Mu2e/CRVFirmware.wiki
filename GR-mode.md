# General Concept
The ROC is set to GR mode by setting bit `0` in register `0x58` to `1`.
In this mode, the ROC generates data whenever a EWT is received. The generated data, described below, is injected into the normal data path, aka in the buffer the FEB data ends up if a DR/prefetch is sent to the FEBs.
When a DR arrives, its handled "as normal". The data from this event buffer is returned to the DTC.

## Data Format
The GR data starts with a dedicated packets (8 words) containing:
- 0xcafe
- EWT count 
- marker count 
- last window number 
- (bits 15-8: CRC check, bits 7-4: PLL status, bit 0: Lock status)
- injection timestamp
- injection window
- 0xbeef

This is followed by a configurable number of packets (each 8 words of payload) containing a consecutive counter. This counter can be used to check the data integrity. The number of packets that are filled and sent back is set by bits `15 downto 8` of the same register (`0x58`)