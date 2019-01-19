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

**Engine Override Control Mode** (0-3):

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

**Engine Requested Torque/Torque Limit** (-125 to 125%):

Parameter provided to the engine or retarder in the torque/speed control message for controlling or limiting the output torque.

Requested torque to the engine is measured in indicated torque as a percentage of reference engine torque (see the engine configuration message, PGN 65251).  This is the engine torque at which the engine is expected to operate if the torque control mode is active or the engine torque which the engine is not expected to exceed if the torque limit mode is active.

Zero torque can be requested which implies zero fuel and, according to Figures SPN512_A and SPN512_B, the engine will not be allowed to stall.  The actual engine percent torque (SPN 513) should be zero and the engine should decelerate until the low idle governor kicks in, at which time the actual engine percent torque will be calculated as shown in Figures SPN512_A and SPN512_B and the engine torque mode bits (SPN 899) should be equal to 0000b - Low Idle Governor.

Requested torque to the retarder is measured in indicated torque as a percentage of reference retarder torque (see the retarder configuration message,  PGN 65249).  The logic used in enabling or disabling the retarder is based on the override control mode priority bits (SPN 897).

A zero torque request to the retarder is a disable request, and is used by a J1939 node to prevent the retarder from being activated by other combinations of inputs outside of J1939 commands. The Torque Limit Mode is commonly used for this purpose.

### ERC1

**Retarder Torque Mode** (0-15):

State signal which indicates which retarder torque mode is currently generating, limiting, or controlling the torque.  Note that the modes are not in prioritized order. Not all modes may be relevant for a given device.  Some devices may not implement all functions.  For typical priorities refer to Tables SPN518_A to SPN518_B for retarder control.  The data type of this parameter is measured.

Mode 0000b means “No request”: retarder torque = 0 (no braking).

Modes 0001b to 1110b indicate that there is either a torque request or the identified function is currently controlling the retarder: retarder torque may range from 0 (no braking) to the upper limit.

**Retarder Enable - Brake Assist Switch** (0-15):

Switch signal which indicates whether the operator wishes the retarder to be enabled for vehicle braking assist. The retarder does not check this switch, nor does the enabling of this switch engage the retarder. When this switch is “enabled,” the devices constructing TSC1 – destination retarder messages may command retarder torque for braking. For example, the cruise control should not request retarder torque if this switch is not “enabled.” The switch exists to prevent the engine retarder from being asked to be engaged via TSC1 in a noise sensitive area. See also SPN 572
* 00 Retarder - brake assist disabled
* 01 Retarder - brake assist enabled
* 10 Error
* 11 Not available

**Retarder Enable - Shift Assist Switch** (0-3):

Switch signal which indicates whether the operator wishes the retarder to be enabled for transmission shift assist.  The retarder does not check this switch, nor does the enabling of this switch engage the retarder.  When this switch is “enabled,” the transmission may activate the retarder (via the TSC1 message) to increase the rate of engine deceleration to assist in shift control.  The switch exists to prevent the engine retarder from being asked to be engaged via TSC1 in a noise sensitive area.  See SPN 571.
* 00 Retarder - shift assist disabled
* 01 Retarder - shift assist enabled
* 10 Error
* 11 Not available

**Actual Retarder - Percent Torque** (-125 to 125%):

Actual braking torque of the retarder as a percent of retarder configuration reference torque SPN 556.

**Intended Retarder Percent Torque** (-125 to 125%):

Braking torque of retarder that the retarder is currently trying to achieve.  This value takes into account all static limitations, but not the limitations due to the dynamic behavior of the retarder.  This value, if unchanged over a certain time, can and will be reached by the actual retarder - percent torque (See SPN 520).

**Engine Coolant Load Increase** (0-3):

Status of an event, external to the engine, that may increase the nominal temperature of the engine coolant liquid.
* 00 - No coolant load increase
* 01 - Coolant load increase possible
* 10 - Error
* 11 - Not available

**Retarder Requesting Brake Light** (0-3):

Indicates that whether the retarder is requesting that the brake lights are illuminated.
* 00 - Retarder is not requesting that the brake lights are illuminated
* 01 - Retarder is requesting that the brake lights are illuminated
* 10 - Reserved
* 11 - Not available/Take no action

**Retarder Road Speed Limit Switch** (0-3):

Retarder road speed limit switch states:
* 00 - Road speed limiting by retarder is disabled
* 01 - Road speed limiting by retarder is enabled.  The road speed that the retarder will limit will be determined when the switch transitions from 00 to 01
* 10 - Error Indicator
* 11 - Not Available

**Retarder Road Speed Exceeded Status** (0-3):

Retarder Road Speed Exceeded Status:
* 00 - Road speed is below threshold
* 01 - Road speed is above threshold and retarder is allowed to be activated
* 10 - Reserved
* 11 - Don't care/Take no action

**Source Address of Controlling Device for Retarder Control** (0-255):

The source address of the SAE J1939 device currently controlling the retarder.  It is used to expand the torque mode parameter (see SPN 899) in cases where control is in response to an ECU that is not listed in Table SPN899_A.  Its value may be the source address of the ECU transmitting the message (which means that no external SAE J1939 message is providing the active command) or the source address of the SAE J1939 ECU that is currently providing the active command in a TSC1 (see PGN 0) or similar message.  Note that if this parameter value is the same as the source address of the device transmitting it, the control may be due to a message on a non-SAE J1939 data link such as SAE J1922 or a proprietary link.

**Drivers Demand Retarder -  Percent Torque** (-125 to 125%):

The maximum torque selected by the driver when one or more modes  are selected by the driver, such as hand lever, switch, constant torque, constant velocity, etc.

**Retarder Selection, Non-Engine** (0-100%):

The position of the driver’s selector for retarders that are not part of the engine system, expressed as percent and determined by the ratio of current position to the maximum possible position. The physical device may be a lever, rotary dial, combination of switches, or other device that the driver can use to select the type or amount of retardation needed.

**Actual Maximum Available Retarder - Percent Torque** (-125 to 125%):

This is the maximum amount of torque that the retarder can immediately deliver. It is the same as the maximum torque shown in the Retarder’s Configuration message, but allows for a much faster rate of change than could be communicated by reissuing the configuration message.

### EBC1

**ASR Engine Control Active** (0-3):

State signal which indicates that ASR engine control has been commanded to be active. Active means that ASR actually tries to control the engine. This state signal is independent of other control commands to the engine (e.g., from the transmission) which may have higher priority.
* 00 - ASR engine control passive but installed
* 01 - ASR engine control active
* 10 - Reserved
* 11 - Not available

**ASR Brake Control Active** (0-3):

State signal which indicates that ASR brake control is active. Active means that ASR actually controls wheel brake pressure at one or more wheels of the driven axle(s).
* 00 - ASR brake control passive but installed
* 01 - ASR brake control active
* 10 - Reserved
* 11 - Not available

**Anti-Lock Braking (ABS) Active** (0-3):

State signal which indicates that the ABS is active.  The signal is set active when wheel brake pressure actually starts to be modulated by ABS and is reset to passive when all wheels are in a stable condition for a certain time.  The signal can also be set active when driven wheels are in high slip  (e.g., caused by retarder).  Whenever the ABS system is not fully operational (due to a defect or during off-road ABS operation) , this signal is only valid for that part of the system that is still working.  When ABS is switched off completely, the flag is set to passive regardless of the current wheel slip conditions.
* 00 - ABS passive but installed
* 01 - ABS active
* 10 - Reserved
* 11 - Not available

**EBS Brake Switch** (0-3):

Switch signal which indicates that the brake pedal is being pressed.  The EBS brake switch is independent of the brake light switch and has no provisions for external connections.
* 00 - Brake pedal is not being pressed
* 01 - Brake pedal is being pressed
* 10 - Error
* 11 - Not available

**Brake Pedal Position** (0-100%):

Ratio of brake pedal position to maximum pedal position.  Used for electric brake applications. 0% means no braking. Also when there are two brake pedals on the machine (Left Brake Pedal Position SPN 3033 and Right Brake Pedal Position SPN 3032) the maximum of the two should be transmitted for Brake Pedal Position.

**ABS Off-Road Switch** (0-3):

Switch signal which indicates the position of the ABS off-road switch.
* 00 - ABS off-road switch passive
* 01 - ABS off-road switch active
* 10 - Error
* 11 - Not available

**ASR Off-road Switch** (0-3):

Switch signal which indicates the position of the ASR off-road switch.
* 00 - ASR off-road switch passive
* 01 - ASR off-road switch active
* 10 - Error
* 11 - Not available

**ASR "Hill Holder" Switch** (0-3):

Switch signal which indicates the position of the ASR “hill holder” switch.
* 00 - ASR “hill holder” switch passive
* 01 - ASR “hill holder” switch active
* 10 - Error
* 11 - Not available

**Traction Control Override Switch** (0-3):

Switch signal which indicates the position of the traction control override switch.  The traction control override signal disables the automatic traction control function allowing the wheels to spin.
* 00 - Off
* 01 - On
* 10 - Error
* 11 - Not available or not installed

**Accelerator Interlock Switch** (0-3):

Switch signal used to disable the accelerator and remote accelerator inputs, causing the engine to return to idle.
* 00 - Off
* 01 - On
* 10 - Error
* 11 - Not available

**Engine Derate Switch** (0-3):

Switch signal used to activate the torque limiting feature of the engine.  The specific nature of torque limiting should be verified with the manufacturer.
* 00 - Off
* 01 - On
* 10 - Error
* 11 - Not available

**Engine Auxiliary Shutdown Switch** (0-3):

Switch signal which requests that all engine fueling stop.
* 00 - Off
* 01 - On
* 10 - Error
* 11 - Not available

**Remote Accelerator Enable Switch** (0-3):

Switch signal which indicates that the remote accelerator has been enabled and controls the engine.  
* 00 - Off
* 01 - On
* 10 - Error
* 11 - Not available

*Note*: The accelerator interlock switch (see SPN 972) must be disabled in order for the remote accelerator to perform engine control.

**Engine Retarder Selection** (0-100%):

The position of the operator controlled selector, expressed as a percentage and determined by the ratio of the current position of the selector to its maximum possible position. Zero percent means no braking torque is requested by the operator from the engine while 100% means maximum braking.

**ABS Fully Operational** (0-3):

Signal which indicates whether an ABS system is fully operational or whether its functionality is reduced by a defect or by an intended action (e.g., by activation of an ABS-off-road switch or during special diagnostic procedures).  There are cases where the signal is necessary to fulfill legal regulations for special applications (e.g., switching off integrated retarders).
* 00 - Not Fully Operational
* 01 - Fully Operational
* 10 - Reserved
* 11 - Not available

**EBS Red Warning Signal** (0-3):

This parameter commands the EBS red optical warning signal
* 00 - Off
* 01 - On
* 10 - Reserved
* 11 - Take no action

**ABS/EBS Amber Warning Signal (Powered Vehicle)** (0-3):

This parameter commands the ABS/EBS amber/yellow optical warning signal
* 00 - Off
* 01 - On
* 10 - Reserved
* 11 - Take no action

**ATC/ASR Information Signal** (0-3):

This parameter commands the ATC/ASR driver information signal, for example a dash lamp.
* 00 - Off
* 01 - On
* 10 - Reserved
* 11 - Take no action

**Source Address of Controlling Device for Brake Control** (0-255):

The source address of the SAE J1939 device currently controlling the brake system. Its value may be the source address of the ECU transmitting the message (which means that no external SAE J1939 message is providing the active command) or the source address of the SAE J1939 ECU that is currently providing the active command in a TSC1 (see PGN 0) or similar message.  Note that if this parameter value is the same as the source address of the device transmitting it, the control may be due to a message on a non-SAE J1939 data link such as SAE J1922 or a proprietary link.

**Halt Brake Switch** (0-3):

Switch signal which indicates the position of the halt brake switch.
* 00 - Halt brake switch passive
* 01 - Halt brake switch active
* 10 - Error
* 11 - Not available

**Trailer ABS Status** (0-3):

State signal which indicates that ABS in the trailer is actively controlling the brakes.  A message is sent to the tractor from the trailer (i.e. by PLC). The receiving device in the tractor transfers this information to the J1939 network.  At the beginning of power on the message is sent by the trailer to indicate if this status information is supported. Timeout of the trailer ABS active can be done by monitoring of the Trailer warning light information.
* 00 - Trailer ABS Status Information Available But Not Active
* 01 - Trailer ABS Active
* 10 - Reserved
* 11 - Trailer ABS Status Information Not Available or Parameter Not Supported

**Tractor-Mounted Trailer ABS Warning Signal** (0-3):

This parameter commands the tractor-mounted trailer ABS optical warning signal.
* 00 Off
* 01 On
* 10 Reserved
* 11 Take no action

### ETC1

**Transmission Driveline Engaged** (0-3):

Driveline engaged indicates the transmission controlled portion of the driveline is engaged sufficiently to allow a transfer of torque through the transmission.  Driveline engaged is ACTIVE whenever the transmission is in gear and the clutch (if controlled by the transmission controller) is less than 100% clutch slip (clutch able to transfer torque).  This parameter should be used in conjunction with the parameter “Shift in Process” (SPN 574).  While a shift is in process, the receiver should not assume that the driveline is either fully engaged or disengaged (i.e., cruise control).
* 00 - Driveline disengaged
* 01 - Driveline engaged
* 10 - Error
* 11 - Not available

**Transmission Torque Converter Lockup Engaged** (0-3):
State signal which indicates whether the torque converter lockup is engaged.
* 00 - Torque converter lockup disengaged
* 01 - Torque converter lockup engaged
* 10 - Error
* 11 - Not available

**Transmission Shift In Process** (0-3):

Indicates that the transmission is in process of shifting from the current gear to the selected gear.  This state is generally ACTIVE during the entire time that the transmission controls the vehicle.  This includes any transmission clutch control, all engine control sequences, pulling to transmission neutral, and engaging the destination gear (e.g., until it is no longer sending commands and/or limits to the engine).  See also SPN 560.  (See Figure SPN574_A)
* 00 - Shift is not in process
* 01 - Shift in process
* 10 - Error
* 11 - Not available

**Transmission Output Shaft Speed** (0-8031.875 RPM):

Calculated speed of the transmission output shaft.

**Percent Clutch Slip** (0-100%):

Parameter which represents the ratio of input shaft speed to current engine speed (in percent).

**Engine Momentary Overspeed Enable** (0-3):

Command signal used to indicate that the engine speed may be boosted up to the maximum engine overspeed value to accommodate transmission downshifts.  The maximum time for overspeed is limited by the time defined in the engine configuration message (see PGN 65,251).  The transmission module must command a “override disabled” state at least once before the engine will accept a subsequent request for overspeed.
* 00 - Momentary engine overspeed is disabled
* 01 - Momentary engine overspeed is enabled
* 10 - Reserved
* 11 - Take no action

**Progressive Shift Disable** (0-3):

Command signal used to indicate that progressive shifting by the engine should be disallowed.
* 00 - Progressive shift is not disabled
* 01 - Progressive shift is disabled
* 10 - Reserved
* 11 - Take no action

**Transmission Input Shaft Speed** (0-8031.875 RPM):

Rotational velocity of the primary shaft transferring power into the transmission.  When a torque converter is present, it is the output of the torque converter.

**Source Address of Controlling Device for Transmission Control** (0-255):

The source address of the SAE J1939 device currently controlling the transmission. Its value may be the source address of the ECU transmitting the message (which means that no external SAE J1939 message is providing the active command) or the source address of the SAE J1939 ECU that is currently providing the active command in a TSC1 (see PGN 0) or similar message.  Note that if this parameter value is the same as the source address of the device transmitting it, the control may be due to a message on a non-SAE J1939 data link such as SAE J1922 or a proprietary link.

### EEC2

**Accelerator Pedal 1 Low Idle Switch** (0-3):

Switch signal which indicates the state of the accelerator pedal 1 low idle switch.  The low idle switch is defined in SAE Recommended Practice J1843.
* 00 - Accelerator pedal 1 not in low idle condition
* 01 - Accelerator pedal 1 in low idle condition
* 10 - Error
* 11 - Not available

**Accelerator Pedal Kickdown Switch** (0-3):

Switch signal which indicates whether the accelerator pedal kickdown switch is opened or closed.  The kickdown switch is defined in SAE J1843.
* 00 - Kickdown passive
* 01 - Kickdown active
* 10 - Error
* 11 - Not available

**Road Speed Limit Status** (0-3):

Status (active or not active) of the system used to limit maximum vehicle velocity.
* 00 - Active
* 01 - Not Active
* 10 - Error
* 11 - Not available

*Note*: While somewhat inconsistent with other J1939 status parameters, the states defining 00 = active and 01 = inactive for Road Speed Limit Status are NOT typographical errors, and should be implemented as stated.

**Accelerator Pedal 2 Low Idle Switch** (0-3):

Switch signal which indicates the state of the accelerator pedal 2 low idle switch.  The low idle switch is defined in SAE J1843.
* 00 - Accelerator pedal 2 not in low idle condition
* 01 - Accelerator pedal 2 in low idle condition
* 10 - Error
* 11 - Not available

*Note*: Also refer to SPN 558 Accelerator Pedal 1 Low Idle Switch and SPN 2971 Accelerator Pedal 3 Low Idle Switch.

**Accelerator Pedal Position 1** (0-100%):

The ratio of actual position of the analog engine speed/torque request input device (such as an accelerator pedal or throttle lever) to the maximum position of the input device.  This parameter is intended for the primary accelerator control in an application.  If an application has only one accelerator control, use SPN 91.    

For on-highway vehicles, this will typically be the operator’s accelerator pedal.  Although it is used as an input to determine powertrain demand, it also provides anticipatory information to transmission and ASR algorithms about driver actions.

**Engine Percent Load At Current Speed** (0-250%):

The ratio of actual engine percent torque (indicated) to maximum indicated torque available at the current engine speed, clipped to zero torque during engine braking.

**Remote Accelerator Pedal Position** (0-100%):

The ratio of actual position of the remote analog engine speed/torque request input device (such as an accelerator pedal or throttle lever) to the maximum position of the input device.     

For example, in on-highway vehicles this could be an accelerator control device that is external to the drivers cab or an accelerator that is controlled by a hand lever from the operators seat.

The Remote Accelerator Enable Switch is SPN 969. This parameter enables the remote accelerator operation.

**Accelerator Pedal Position 2** (0-100%):

The ratio of actual position of the second analog engine speed/torque request input device (such as an accelerator pedal or throttle lever) to the maximum position of the input device. This parameter is intended for secondary accelerator control in an application.  If an application has only one accelerator control, use SPN 91.

**Vehicle Acceleration Rate Limit Status** (0-3):

Status (active or not active) of the system used to limit maximum forward  vehicle acceleration.
* 00 - Limit not active
* 01 - Limit active
* 10 - Reserved
* 11 - Not available

*Note*: The effects of emission control limits, such as engine exhaust smoke control, are specifically excluded; they are not considered to be part of a function to limit vehicle acceleration.

**Actual Maximum Available Engine - Percent Torque** (0-100%):

This is the maximum amount of torque that the engine can immediately deliver as a percentage of the reference engine torque (SPN 544).  The Actual Maximum Available Engine - Percent Torque shall take into consideration all engine torque derates (e.g. air fuel ratio control (AFC), noise control, etc.) that could potentially be active in the system.  This parameter differentiates itself from the engine percent torque points 1 through 5 of the engine configuration map because it takes into account all dynamic internal inputs such as  AFC and that it is updated on a 50ms basis.

### EEC1

**Engine Torque Mode** (0-15):

State signal which indicates which engine torque mode is currently generating, limiting, or controlling the torque.  Note that the modes are not in prioritized order. Not all modes may be relevant for a given device.  Some devices may not implement all functions.  For typical priorities refer to Figures SPN512_A and SPN512_B for engine control.  The data type of this parameter is measured.  

Mode 0000b means “No request”: engine torque may range from 0 to full load only due to low idle governor output.

Modes 0001b to 1110b indicate that there is either a torque request or the identified function is currently controlling the engine: engine torque may range from 0 (no fueling) to the upper limit.

**Actual Engine - Percent Torque High Resolution** (0-0.875%):

This parameter displays an additional torque in percent of the reference engine torque.

When the MSB is set to 1, this parameter is not available.  When the MSB is set to 0, bits 1 to 3 indicate the desired torque with resolution of 0.125%/bit . Range is from 0 to 0.875% of reference torque.  

The parameter is used in combination with SPN 513 Actual Engine Torque. The resulting actual engine torque will be calculated by adding these two parameters.

**Driver's Demand Engine - Percent Torque** (-125 to 125%):

The requested torque output of the engine by the driver. It is based on input from the following requestors external to the powertrain: operator (via the accelerator pedal), cruise control and/or road speed limit governor. Dynamic commands from internal powertrain functions such as smoke control, low- and high-speed engine governing; ASR and shift control are excluded from this calculation. The data is transmitted in indicated torque as a percent of the reference engine torque. See PGN 65251 for the engine configuration message. Several status bits are defined separately to indicate the request which is currently being honored. This parameter may be used for shift scheduling.

**Actual Engine - Percent Torque** (-125 to 125%):

The calculated output torque of the engine.  The data is transmitted in indicated torque as a percent of reference engine torque (see the engine configuration message, PGN 65251).  The engine percent torque value will not be less than zero and it includes the torque developed in the cylinders required to overcome friction.

**Engine Speed** (0-8031.875 RPM):

Actual engine speed which is calculated over a minimum crankshaft angle of 720 degrees divided by the number of cylinders.

**Source Address of Controlling Device for Engine Control** (0-255):

The source address of the SAE J1939 device currently controlling the engine.  It is used to expand the torque mode parameter (see SPN 899) in cases where control is in response to an ECU that is not listed in Table SPN899_A.  Its value may be the source address of the ECU transmitting the message (which means that no external SAE J1939 message is providing the active command) or the source address of the SAE J1939 ECU that is currently providing the active command in a TSC1 (see PGN 0) or similar message.  Note that if this parameter value is the same as the source address of the device transmitting it, the control may be due to a message on a non-J1939 data link such as SAE J1922 or a proprietary link.

**Engine Starter Mode** (0-15):

There are several phases in a starting action and different reasons why a start cannot take place.
* 0000 - start not requested
* 0001 - starter active, gear not engaged
* 0010 - starter active, gear engaged
* 0011 - start finished; starter not active after having been actively engaged (after 50ms mode goes to 0000)
* 0100 - starter inhibited due to engine already running
* 0101 - starter inhibited due to engine not ready for start (preheating)
* 0110 - starter inhibited due to driveline engaged or other transmission inhibit
* 0111 - starter inhibited due to active immobilizer
* 1000 - starter inhibited due to starter over-temp
* 1001-1011 - Reserved
* 1100 - starter inhibited - reason unknown
* 1101 - error (legacy implementation only, use 1110)
* 1110 - error
* 1111 - not available

**Engine Demand – Percent Torque** (-125 to 125%):

The requested torque output of the engine by all dynamic internal inputs, including smoke control, noise control and low and high speed governing.

### ETC2

**Transmission Selected Gear** (-125 to 125):
The gear that the transmission will attempt to achieve during the current shift if a shift is in progress, or the next shift if one is pending (i.e., waiting for torque reduction to initiate the shift).

**Transmission Actual Gear Ratio** (0-64.255):

The gear currently engaged in the transmission or the last gear engaged while the transmission is in the process of shifting to the new or selected gear.  Transitions toward a destination gear will not be indicated.  Once the selected gear has been engaged then Transmission Current Gear (SPN 525) will reflect that gear.

**Transmission Requested Range** (0-255 per byte):

Range selected by the operator.  Characters may include P, Rx, Rx-1...R2, R1, R, Nx, Nx-1...N2, N1, N, D, D1, D2..., Dx, L, L1, L2..., Lx-1, 1, 2, 3,...  If only one displayed character is required, the second character shall be used and the first character shall be a space (ASCII 32) or a control character (ASCII 0 to 31).  If the first character is a control character, refer to the manufacturer’s application document for definition.

**Transmission Current Range** (0-255 per byte):

Range currently being commanded by the transmission control system. Characters may include P, Rx, Rx-1...R2, R1, R, Nx, Nx-1...N2, N1, N, D, D1, D2..., Dx, L, L1, L2..., Lx-1, 1, 2, 3,... If only one displayed character is required, the second character shall be used and the first character shall be a space (ASCII 32) or a control character (ASCII 0 to 31).  If the first character is a control character, refer to the manufacturer’s application document for definition.

### GFI2

**Engine Fuel Flow Rate 1** (0 to 6425.5 m^3/h):

The rate at which the fuel is flowing through a fuel valve.

**Engine Fuel Flow Rate 2** (0 to 6425.5 m^3/h):

The rate at which the fuel is flowing through a fuel valve.

**Engine Fuel Valve 1 Position** (0-100%):

The position of a gaseous fuel valve that is metering the fuel flow to the engine.  0% indicates no fuel flow through valve and 100% means maximum fuel flow through valve.

**Engine Fuel Valve 2 Position** (0-100%):

The position of a gaseous fuel valve that is metering the fuel flow to the engine.  0% indicates no fuel flow through valve and 100% means maximum fuel flow through valve.

### EI

**Engine Pre-filter Oil Pressure** (0-1000 kPa):

Gage pressure of the engine oil before the oil reaches the oil filter.

**Engine Exhaust Gas Pressure** (-250 to 251.99 kPa):

Gage pressure of the exhaust gasses as measured at the turbine inlet of the turbocharger.

**Engine Fuel Rack Position** (0-100%):

Measured position of the engine fuel rack. A value of 0% rack represents no fueling and a value of 100% rack represents maximum fueling.

**Engine Gas Mass Flow Rate 1** (0-3212.75 kg/h):

Gas mass flow rate delivered to an engine through its first fuel control system.  See SPN 3467 for the second fuel control system.

**Instantaneous Estimated Brake Power** (0-32127.5 kW):

Estimate of the power developed by the engine.

### FD

**Estimated Percent Fan Speed** (0-100%):

Estimated fan speed as a ratio of the fan drive (current speed) to the fully engaged fan drive (maximum fan speed).  A two state fan (off/on) will use 0% and 100% respectively.  A three state fan (off/intermediate/on) will use 0%, 50% and 100% respectively.  A variable speed fan will use 0% to 100%. Multiple fan systems will use 0 to 100% to indicate the percent cooling capacity being provided.

Note that the intermediate fan speed of a three state fan will vary with different fan drives, therefore 50% is being used to indicate that the intermediate speed is required from the fan drive.

**Fan Drive State** (0-15):

This parameter is used to indicate the current state or mode of operation by the fan drive.
* 0000 - Fan off: Used to indicate that the fan clutch is disengaged and the fan is inactive.
* 0001 - Engine system–General: Used to indicate that the fan is active due to an engine system not otherwise defined.
* 0010 - Excessive engine air temperature: Used to indicate that the fan is active due to high air temperature.
* 0011 - Excessive engine oil temperature: Used to indicate that the fan is active due to high oil temperature.
* 0100 - Excessive engine coolant temperature: Used to indicate that the fan is active due to high coolant temperature.
* 0101 - Excessive transmission oil temperature: Used to indicate fan is active due to excessive transmission oil temperature.
* 0110 - Excessive hydraulic oil temperature: Used to indicate fan is active due to excessive hydraulic oil temperature.
* 0111 - Default Operation: Used to indicate fan is active due to a error condition resulting in default operation.
* 1000 - Not defined
* 1001 - Manual control: Used to indicate that the fan is active as requested by the operator.
* 1010 - Transmission retarder: Used to indicate that the fan is active as required by the transmission retarder.
* 1011 - A/C system: Used to indicate that the fan is active as required by the air conditioning system.
* 1100 - Timer: Used to indicate that the fan is active as required by a timing function.
* 1101 - Engine brake: Used to indicate that the fan is active as required to assist engine braking.
* 1110 - Other
* 1111 - Not available

**Fan Speed** (0-8031.875 RPM):

The speed of the fan associated with engine coolant system.

**Hydraulic Fan Motor Pressure** (0-32127.5 kPa):

The hydraulic pressure used to drive the fan system, sensed before the hydraulic fan motor.

**Fan Drive Bypass Command Status** (0-100%):

Status of the Fan Drive Bypass Command as being commanded by the ECU.  The fan drive bypass diverts pump pressure away from the hydraulic motor to maintain the fan drive pressure.  0% is defined as no bypass (i.e. diverting no fan drive pressure) and 100% is defined as full bypass (i.e. diverting the maximum fan drive pressure) from the fan motor.

### EBC2

**Front Axle Speed** (0-250.996 km/h):

The average speed of the two front wheels.

**Relative Speed; Front Axle, Left Wheel** (-7.8125 to 7.8125 km/h):

The speed of the front axle, left wheel relative to the front axle speed, SPN 904.

**Relative Speed; Front Axle, Right Wheel** (-7.8125 to 7.8125 km/h):

The speed of the front axle, right wheel relative to the front axle speed, SPN 904.

**Relative Speed; Rear Axle #1, Left Wheel** (-7.8125 to 7.8125 km/h):

The speed of the rear axle \#1, left wheel relative to the front axle speed, SPN 904.

**Relative Speed; Rear Axle #1, Right Wheel** (-7.8125 to 7.8125 km/h):

The speed of the rear axle \#1, right wheel relative to the front axle speed, SPN 904.

**Relative Speed; Rear Axle #2, Left Wheel** (-7.8125 to 7.8125 km/h):

The speed of the rear axle \#2, left wheel relative to the front axle speed, SPN 904.

**Relative Speed; Rear Axle #2, Right Wheel** (-7.8125 to 7.8125 km/h):

The speed of the rear axle \#2, right wheel relative to the front axle speed, SPN 904.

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
