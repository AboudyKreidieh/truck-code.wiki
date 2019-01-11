# Table of contents
- [Introduction](#introduction)
- [Overview of Processes](#overview-of-processes)
    * [rd_jbus](#rd_jbus)
    * [rd_sensors](#rd_sensors)
    * [comm](#comm)
    * [long_out](#long_out)
    * [ctrl_long](#ctrl_long)
    * [log](#log)
    * [dvi](#dvi)
- [Communication Between Processes](#communication-between-processes)

# Introduction
The processes spread out within the truck-code framework are responsible for **blank**. An overview of the list of processes available within the framework can be seen in Figure 1 below. These 

# Overview of Processes
In this section, we provide a detailed description of each of process available within the framework.

## rd_jbus
blank

## rd_sensors
blank

## comm
blank

## long_out
blank

## ctrl_long
blank

## log
blank

## dvi
blank

# Communication Between Processes
Processes communicate asynchronous messages with one another via a publish/subscribe interface within the QNX operating system called "Persistent Publish/Subcribe", or [PPS](http://www.qnx.com/developers/docs/qnxcar2/index.jsp?topic=%2Fcom.qnx.doc.qnxcar2.ppsref%2Ftopic%2Fhowppsworks.html). These message are often communicated to multiple processes simultaneously. For example, the J1939 messages that are communicated to the PPS server by the `rd_j1939` process is received by both the `ctrl_long` and `logger` processes.

Interfacing with the publish/subscribe server is abstracted and handled by the `PubSub` object located with `src/utils/pub_sub.h`. This object is responsible for creating connections with the the appropriate PPS objects and handle the sending and receiving of messages. This is particularly helpful is users and developers wish to augment the existing codebase with new processes and features. In order to create a new `PubSub` object, type:
```c++
#include "utils/pub_sub.h"

ps = PubSub()
```

The `PubSub` object is designed to handle publishing and subsctibing to specific objects within the framework. The names of these objects can be found within the `SUBSCRIBE_ALLOWED` list within the same header file (see our documentation). In order to subscribe to one of these objects, simply type:
```c++
ps.subscribe("TSC1")
```
where "TSC1" can be replaced with other valid string variables. If an invalid variable is provided, the following error is raised:
```
Error: Variable "blank" cannot be subscribed.
```
where blank will be the name of the variable. In order to retrieve subscription results from all variables that have changed, type:
```c++
res = ps.get_subscription_results()
```
This will return list of pointers to variables, where the variables are the objects in the order they were subscribed.

If alternatively you would like to use the `PubSub` object for publishing new messages within the server, this can be done by typing:
```c++
#include "jbus/j1939_struct.h"

TSC1 = new j1939_tsc1_typ()
ps.publish("TSC1", TSC1)
```