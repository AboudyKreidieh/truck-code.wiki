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

* **convert**: This is the main method. It takes a PDU message, converts the data into its message specific format as dictated by the J1939/71 standard, and places the data in an object designed for that message. The message-specific associated with all interpreters can be found in `include/jbus/j1939_struct.h`. For example, if the message is of type TURBO (or turbocharger), the object consists of attributes for the turbocharger speed and lube oil temperature. A pointer to the newly generated object is then returned by this methods for later used.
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
#include "jbus/j1939_struct.h"  // j1939_pdu_typ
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

#### Engine Override Control Mode (0-3):

The override control mode defines which sort of command is used:
* 00 Override disabled - Disable any existing control commanded by the source of this command.
* 01 Speed control - Govern speed to the included “desired speed” value.
* 10 Torque control - Control torque to the included “desired torque” value.
* 11 Speed/torque limit control - Limit speed and/or torque based on the included limit values.  The speed limit governor is a droop governor where the speed limit value defines the speed at the maximum torque available during this operation.

**Engine Requested Speed Control Conditions** (0-3):

This mode tells the engine control system the governor characteristics that are desired during speed control.  The four characteristics defined are:
* 00 Transient Optimized for driveline disengaged and non-lockup conditions
* 01 Stability Optimized for driveline disengaged and non-lockup conditions
* 10 Stability Optimized for driveline engaged and/or in lockup condition 1 (e.g., vehicle driveline)
* 11 Stability Optimized for driveline engaged and/or in lockup condition 2 (e.g., PTO driveline)

**Override Control Mode Priority** (0-3):

This field is used as an input to the engine or retarder to determine the priority of the Override Control Mode received in the Torque/Speed Control message (see PGN 0).  The default is 11 (Low priority).  It is not required to use the same priority during the entire override function.  For example, the transmission can use priority 01 (High priority) during a shift, but can set the priority to 11 (Low priority) at the end of the shift to allow traction control to also interact with the torque limit of the engine.

The four priority levels defined are:
* 00 - Highest Priority: Used for situations that require immediate action by the receiving device in order to provide safe vehicle operation (i.e., braking systems).  This level of priority should only be used in safety critical conditions.
* 01 - High Priority:  Used for control situations that require prompt action in order to provide safe vehicle operation.  An example is when the transmission is performing a shift and requires control of the engine in order to control driveline reengagement.
* 10 - Medium Priority : Used for powertrain control operations which are related to assuring that the vehicle is in a stable operating condition.  An example is when the traction control system is commanding the engine in order to achieve traction stability.
* 11 - Low Priority: Used to indicate that the associated command desires powertrain control but is needed for function which improves the driver comfort which may be overridden by other devices.  An example is cruise control or the non-critical part of a transmission shift to a new gear.

**Engine Requested Speed/Speed Limit** (0-8031.875 RPM):

Parameter provided to the engine from external sources in the torque/speed control message.  This is the engine speed which the engine is expected to operate at if the speed control mode is active or the engine speed which the engine is not expected to exceed if the speed limit mode is active.

**Engine Requested Torque/Torque Limit** (-125 to 125 %):

Parameter provided to the engine or retarder in the torque/speed control message for controlling or limiting the output torque.

Requested torque to the engine is measured in indicated torque as a percentage of reference engine torque (see the engine configuration message, PGN 65251).  This is the engine torque at which the engine is expected to operate if the torque control mode is active or the engine torque which the engine is not expected to exceed if the torque limit mode is active.

Zero torque can be requested which implies zero fuel and, according to Figures SPN512_A and SPN512_B, the engine will not be allowed to stall.  The actual engine percent torque (SPN 513) should be zero and the engine should decelerate until the low idle governor kicks in, at which time the actual engine percent torque will be calculated as shown in Figures SPN512_A and SPN512_B and the engine torque mode bits (SPN 899) should be equal to 0000b - Low Idle Governor.

Requested torque to the retarder is measured in indicated torque as a percentage of reference retarder torque (see the retarder configuration message,  PGN 65249).  The logic used in enabling or disabling the retarder is based on the override control mode priority bits (SPN 897).

A zero torque request to the retarder is a disable request, and is used by a J1939 node to prevent the retarder from being activated by other combinations of inputs outside of J1939 commands. The Torque Limit Mode is commonly used for this purpose.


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
