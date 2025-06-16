# ROC debugging notes 

# Useful registers

- 0x00 - Control register
- 0x01 - Status
- 0x19 - PLL control
- 0x20 - Data request headers
- 0x35 - Test counter
- 0x36 - uBunch counter
- 0x41 - EWT counters  
- 0x42 - Heartbeat counter
- 0x85 - Output trace
- 0x1023 - FEB test counter 

# Telnet cheat sheet

Start Telnet in screen session: 

```bash
./home/mu2ecrv/CRVFirmware/scripts/telnetToRoc.sh 
```

Basic read/write commands:

```bash
RD <reg>           # Read a single value from register
RDI <reg> <n>      # Read n values from register
RDM <reg> <n> <m>  # Read multiple values with delay
WR <reg> <value>   # Write value to register
```

Status commands:

```bash
PWR                # Get ROC power info 
RD 1               # Monitor ROC status 
RD 77              # Monitor markers 
RD 3C              # Check heartbeats 
RD 3D              # Check trigger requests
RD 35              # Read ROC test counter 
LC RD 23           # Read FEB test counter 
LC ID              # Get FEB info
```

Control commands:

```bash
RESET              # Reset the ROC
TRIG 1             # Set trigger mode to 1 (TDAQ mode)
TRIG 0             # Set trigger mode to 0 (RJ45 mode) 
PWRRST 25          # Power cycle FEB ports
```

Setup commands:

```bash
LC                 # For FEB commands, e.g. LC CMBENA 1
LP <port>          # Select FEB port (1-4)
```

# Buffer Overview/Data Flow

* input FPGA input/rx FIFOs
* input FPGA RAM
* main FPGA link input buffer
* main FPGA event builder output spy buffer
* main FPGA output/tx spy buffer

## Main FPGA fiber output
This buffer stores a copy of the latest data sent out over the fiber.  
```WR 2 1``` to reset the buffer, ```RDM 85 N``` to read the buffer.
The data in this buffer should follow the mu2e package definitions, including the header and CRC packages before/after each 8-word package.

## Main FPGA Event Builder Spy Buffer
This is a spy buffer (might get removed in firmware version not requiring it to save resources).
It contains a copy of the event buffer that is then used by the package former to be sent out.
```WR 2 1``` to reset the buffer, ```RDM 5C N``` to read the buffer.
The format should be:
* number of words
* status?
* uB high
* uB low
* payload

## Main FPGA Link Buffers
One of each of these buffers containing the data transmitted by the input FPGAs.
In order to switch off the event building (and hence the reading from these buffers) ```WR 0 4```. To read the buffers ```RDM 24 NN``` (```24``` for input FPGA 0, ```25``` for input FPGA 1, ```26``` for input FPGA 2).
The format in these buffers should be:
* number of words
* status
* uB high
* uB low
* rest of the payload

## Input FPGA DDR
This memory is for event building. It can be read at any location. To debug, reset the write pointers to 0 so you know where to read (or check the read pointer position and read there). The write pointer positions are set/read with ```2``` (High) and ```3``` (Low).
The read pointer are set/read with ```404``` (High) and ```405``` (Low). The data is read with ```RDM 407 NN``` (reach read from ```407``` increments the read pointer by one word). 
For input FPGA 1 and 2 use ```8XX``` and ```CXX``` respectively.

## Input FPGA RX buffers
The data that comes from the FEBs is first stored in input FIFOs. Since its usually processed immediately, the processing needs to be switched off to see the data there. This is done by setting bit-6 in CRC register at ```0x400``` to ```0```. For example, to ```0x488```.
The FIFO content can be read out on ```0x420``` (port 1). The PHY error status can be read with ```0x414```, CRS status with ```0x415``` and **not-empty with** ```0x416```. The PHY can be reset by setting bit-0  in CRC register at ```0x400``` to ```1```, this auto-clears. So for example, write ```0x489```.




