### The libgc output format:
The circuit description of libgc consists of two files:
 - meta_info.txt
 - circuit.txt


#### meta_info.txt

The meta_info.txt contains the number of input pins (`INPUTS`), the number of output pins (`OUTPUTS`),
the number of gates (`GATES`), the ONE constant (if required) and all sub circuit references.

The meta_info.txt follows a key-value approach:
```
INPUTS = uint64
OUTPUTS = uint64
GATES = uint64
ONE = EDGE EDGE EDGE ...
subcircut0 = /home/user/subsircuit0
subcircut1 = /home/user/subsircuit1
...
```
An EDGE is of one of the following elements:
 - GATE_ID:PIN 
 - OUTPUT_ID
 - circuit_identifier:INPUT_ID

Examples for EDGE are:
```
2:0 // GATE_ID:PIN
19:1 // GATE_ID:PIN
-7 // OUTPUT_ID
sum32:+1 // circuit_identifier:INPUT_ID
```
A circuit identifier can be an arbitrary string, but must not be equal to `A`, `X`, `O` or `N` or
start with a number.
An circuit identifier identifies a sub circuit. This sub circuit can be found at the given path.   

#### circuit.txt
The circuit.txt file describes the binary circuit.
The general structure is: `NODE -> EDGE EDGE EDGE ...`

A NODE is of one of the following elements:
 - INPUT_ID
 - GATE_TYPE:GATE_ID
 - OUTPUT_ID
 - circuit_identifier:OUTPUT_ID

GATE_TYPE can be `A` (AND), `X` (XOR), `O` (OR) or `N` (NOT)

Further following NODE-EDGE combinations are allowed:
```
    INPUT_ID ---------------> GATE_ID:PIN
    INPUT_ID ---------------> OUTPUT_ID
    INPUT_ID ---------------> CIRCUIT_NAME:INPUT_ID
    GATE_ID ----------------> GATE_ID:PIN
    GATE_ID ----------------> CIRCUIT_NAME:INPUT_ID
    GATE_ID ----------------> OUTPUT_ID
    OUTPUT_ID --------------> CIRCUIT_NAME:INPUT_ID
    CIRCUIT_NAME:OUTPUT_ID -> GATE_ID:PIN
    CIRCUIT_NAME:OUTPUT_ID -> OUTPUT_ID
    CIRCUIT_NAME:OUTPUT_ID -> CIRCUIT_NAME:INPUT_ID
```