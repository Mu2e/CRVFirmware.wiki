ROC debug notes to debug the different ROC buffers. 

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
TODO


