# Table of Contents
* [Introduction](#introduction)
* [Description of J1939 Messages](#description-of-j1939-messages)
* [Procedure for Interpreting Messages](#procedure-for-interpreting-messages)
* [Interpretable J1939 Messages](#interpretable-j1939-messages)

# Introduction
J1939 is blank.

# Description of J1939 Messages
**Add figure** sample j1939 message. All generic messages come in the form presented here, with the PDU format and PDU specific components dictating the type of message provided, and the trailing bytes depicting the content of the message.

* **timestamp**: A timestamp object with attributes for the hour, minute, second, and millisecond. This may be used
* **priority**:
* **pdu\_format**:
* **pdu\_specific**:
* **src\_address**:
* **num\_bytes**: number of trailing bytes describing the specific message.
* **data\_field[]**: list of integer values representing the content bytes of the message (maximum 8 bytes).

# Procedure for Interpreting Messages
In order to process J1939-formatted messages provided into their message specific format, a series of J1939 interpreter classes are implemented. These classes provide a sequence of common methods that may be used to systematically convert messages from their generic PDU format, described in the previous section, to a more appropriate format as depicted in the J1939/71 standard. Each interpreter contains an implementation of the following three methods:

* **convert**: This is the main method. It takes a PDU message, converts the data into its message specific format as dictated by the J1939/71 standard, and places the data in an object designed for that message. The message-specific associated with all interpreters can be found in \texttt{src/jbus/j1939\_struct.h}. For example, if the message is of type TURBO (or turbocharger), the object consists of attributes for the turbocharger speed and lube oil temperature. A pointer to the newly generated object is then returned by this methods for later used.
* **import**: This method is used to parse the string PDU messages that may be stored using logging into an object. This is mainly for post-processing purposes and in order to convert strings of data printed data back into their structured format.
* **print**: Prints the message to a file or stdout. This is used mostly for debugging purposes and to collect information from the trucks in real-time.

For simplicity of usage, all interpreters are stored in a hash table used to quickly access individual interpreters in a compact sense. This interpreter mapping mapping is collected as follows:
```c++
#include <map>
#include "jbus/j1939_interpreters.h"  // get_interpreters

<map, J1939Interpreter*> interpreters = get_interpreters()
```

Individual interpreters are access through the PGN value that is unique to each interpreter. For example, to use the interpreter mapping to interpret a TSC1 message, this is done as follows:
```c++
#include "jbus/j1939_utils.h"  // TSC1

j1939_pdu_typ *pdu;  // a PDU message that has been identified to be TSC1 type
void *interpreted_message = interpreters[TSC1]->convert(pdu)
```

For examples of the J1939 interpreter being used, refer to the source files for [translating PDU messages]() and [reading J1939 messages from the CAN card]().

# Interpretable J1939 Messages
Only a subset of the J1939 message are available within the truck-code framework. These messages are represented in the table below, with subsequent sections describing the constituents of each message and what specific values refer to.

| Message type    | Parameter Group Number* | Description                                                   |
| --------------- | ----------------------- | ------------------------------------------------------------- |
| [TSC1](#tsc1)   | (0, 0)                  | Torque/Speed Control doc. in J1939-71, p149                   |
| [ERC1](#erc1)   | (240, 0)                | Electronic Retarder Controller #1 doc. in J1939-71, p150      |
| [EBC1](#ebc1)   | (240, 1)                | Electronic Brake Controller #1 doc. in J1939-71, p151         |
| [ETC1](#etc1)   | (240, 2)                | Electronic Transmission Controller #1 doc. in J1939-71, p151  |
| [EEC2](#eec2)   | (240, 3)                | Electronic Engine Controller #2 doc. in J1939-71, p152        |
| [EEC1](#eec1)   | (240, 4)                | Electronic Engine Controller #1 doc. in J1939-71, p152        |
| [ETC2](#etc1)   | (240, 5)                | Electronic Transmission Controller #2 doc. in J1939-71, p152  |
| [GFI2](#gfi2)   | (254, 129)              | Gaseous Fuel Information 2, J1939-71, sec 5.3.123             |
| [EI](#ei)       | (254, 146)              | Engine Information, J1939-71, sec 5.3.105                     |
| [FD](#fd)       | (254, 189)              | Fan Drive doc. in J1939-71, sec. 5.3.58                       |
| [EBC2](#ebc2)   | (254, 191)              | Electronic Brake Controller #2 doc. in J1939-71, p170         |
| [HRVD](#hrvd)   | (254, 193)              | High Resolution Vehicle Distance doc. in J1939-71, p170       |
| [TURBO](#turbo) | (254, 221)              | Turbocharger doc. in J1939-71, p153                           |
| [EEC3](#eec3)   | (254, 223)              | Electronic Engine Controller #3 doc. in J1939-71, p154        |
| [VD](#vd)       | (254, 224)              | Vehicle Distance doc. in J1939-71, p154                       |
| [RCFG](#rcfg)   | (254, 225)              | Retarder Configuration doc. in J1939-71, p155                 |
| [ECFG](#ecfg)   | (254, 227)              | Engine Configuration doc. in J1939-71, p156                   |
| [ETEMP](#etemp) | (254, 238)              | Engine Temperature doc. in J1939-71, p160                     |
| [PTO](#pto)     | (254, 240)              | Power Takeoff Information doc. in J1939-71, p161              |
| [CCVS](#ccvs)   | (254, 241)              | Cruise Control/Vehicle Speed doc. in J1939-71, p162           |
| [LFE](#lfe)     | (254, 242)              | Fuel Economy doc. in J1939-71, p162                           |
| [AMBC](#ambc)   | (254, 245)              | Ambient Conditions doc. in J1939-71, p163                     |
| [IEC](#iec)     | (254, 246)              | Inlet/Exhaust Conditions doc. in J1939-71, p164               |
| [VEP](#vep)     | (254, 247)              | Vehicle Electrical Power doc. in J1939-71, p164               |
| [TF](#tf)       | (254, 248)              | Transmission Fluids doc. in J1939-71, p164                    |
| [RF](#rf)       | (254, 251)              | Retarder Fluids doc. in J1939-71, p164                        |

\* Parameter group number (PGN) values are expressed in terms of (PDU format, PSU specific).

### TSC1

### ERC1

### EBC1

### ETC1

### EEC2

### EEC1

### ETC2

### GFI2

### EI

### FD

### EBC2

### HRVD

### TURBO

### EEC3

### VD

### RCFG

### ECFG

### ETEMP

### PTO

### CCVS

### LFE

### AMBC

### IEC

### VEP

### TF

### RF
