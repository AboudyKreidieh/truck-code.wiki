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
woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop woop

All interpreters are stored in a hash table used to quickly access individual interpreters in a compact sense. This interpreter mapping mapping is collected as follows:
```c++
#include <map>
#include "jbus/j1939_interpreters.h"  // get_interpreters

<map, J1939Interpreter*> interpreters = get_interpreters()
```
Individual interpreters are access through the PGN value that is unique to each interpreter. For example, to use the interpreter mapping to interpret a TSC1 message, this is done as follows:
```c++
#include "jbus/j1939_utils.h"  // TSC1

j1939_pdu_typ *pdu;  // a PDU message that has been identified to be TSC1 type 
void *interpreted_message = interpreters[TSC1]->convert(pdv)
```

<center><img width="300" src="https://github.com/AboudyKreidieh/truck-code/blob/master/docs/img/eq_pgn.png"></center>

In order to process J1939-formatted messages provided into their message specific format, a series of J1939 interpreter classes are implemented. These classes provide a sequence of common methods that may be used to systematically convert messages from the format seen in Fig.~\textbf{blank} to a more appropriate format as depicted in the J1939/71 standard. \textbf{blank}.

* **convert** (*j1939\_pdu\_typ\** $\to$ *void\**): This is the main method. It takes a PDU message, converts the data into its message specific format as dictated by the J1939/71 standard, and places the data in an object designed for that message. The message-specific associated with all interpreters can be found in \texttt{src/jbus/j1939\_struct.h}. For example, if the message is of type TURBO (or turbocharger), the object consists of attributes for the turbocharger speed and lube oil temperature. A pointer to the newly generated object is then returned by this methods for later used.
* **publish** (*void\** $\to$ *NULL*)}: Publishes the message derived from the convert method above to the pub/sub server under the same name as the message (e.g. TSC1).
* **import**: (blank). This is mainly for post-processing purposes and in order to convert strings of data printed data back into their structured format. For example, this is used to parse the string of PDU messages depicted in Fig. **blank** into a *j1939\_pdu\_typ* object.
* **print**: This is used mostly for debugging purposes and to collect information from the trucks in real-time 

Algorithm~\ref{alg:j1939_process} describes the procedure through which a PDU message is converted to its message specific format. Before execution, a map of interpreters is constructed to match each interpreter with its PGN value. During execution, the task first checks the pub/sub server for new PDU-formatted messaged. If a new message is received, the PGN value of the message is computed from the PDU format and PDU specific values and used to determine which J1939 interpreter should be used to correctly process the message. The interpreter's \texttt{covert} method is used to convert the PDU-formatted message to its message specific format, and finally the converted message is published to the pub/sub server for use my other methods.

![](https://github.com/AboudyKreidieh/truck-code/blob/master/docs/img/alg_process_j1939.png)

# Interpretable J1939 Messages
Only a subset of the J1939 message are available within the truck-code framework. These messages are:

| Message type | Description                                                                                  |
| ------------ | -------------------------------------------------------------------------------------------- |
| TSC1         | The override control mode defines which sort of command is used:                             |
|              | 00 Override disabled - Disable any existing control commanded by the source of this command. |

01 Speed control - Govern speed to the included “desired speed” value.
10 Torque control - Control torque to the included “desired torque” value.
11 Speed/torque limit control - Limit speed and/or torque based on the included limit values.  The speed limit governor is a droop governor where the speed limit value defines the speed at the maximum torque available during this operation.

If a device wants to know whether it has access to the engine, there are several possibilities:

a. Comparing its command with the actual engine broadcasts.
b. Looking at command modes from other devices.
c. Looking to the engine and retarder torque mode.

Remarks:

a. The realization of a torque limit (minimum selection) is possible by setting the speed limit to a high value (0xFAFF).
b. The realization of a speed limit (minimum selection) is possible by setting the torque limit to a high value (0xFA).
c. Limiting the retarder torque means to limit the magnitude of the torque request.  As the brake torque is represented by negative torque values, the limitation must be done by a maximum selection of the requested torque and the retarder internal torque signals.
d. For torque increasing functions, time limits for the torque or speed value (command) and the direct modes are desirable.

e. The selection of which device has control of the engine's speed or torque depends on the override mode priority (see SPN 897) with the highest priority device gaining control.  In the case of two devices with identical priority, the engine responds to speed/torque control commands over speed/torque limit commands and will act on the speed or torque commands on a first come, first served basis.  The torque limit will be a “lowest wins” selection (e.g., if one device commands 60% limit and another 80% limit, then the engine will limit torque to 60%).  Figure SPN695_A provides a flowchart of the torque/speed control priority selection logic.       |
| EEC1         | blank       |