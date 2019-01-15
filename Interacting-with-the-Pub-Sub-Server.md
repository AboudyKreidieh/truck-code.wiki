# Table of Contents
- [Introduction](#introduction)
- [Overview of QNX PPS](#overview-of-qnx-pps)
- [Sending and Receiving Messages](#sending-and-receiving-messages)

# Introduction
blank

# Overview of QNX PPS
blank

# Sending and Receiving Messages

Interfacing with the publish/subscribe server is abstracted and handled by the `PubSub` object located with `src/utils/pub_sub.h`. This object is responsible for creating connections with the the appropriate PPS objects and handle the sending and receiving of messages. This is particularly helpful is users and developers wish to augment the existing codebase with new processes and features. In order to create a new `PubSub` object, type:
```c++
#include "utils/pub_sub.h"

ps = PubSub()
```

The `PubSub` object is designed to handle publishing and subsctibing to specific objects within the framework. The names of these objects can be found within the `SUBSCRIBE_ALLOWED` list within the same header file (see our documentation). In order to subscribe to one of these objects, simply type:
```c++
ps.subscribe("TSC1")
```
where *TSC1* can be replaced with other valid string variables. If an invalid variable is provided, the following error is raised:
```
Error: Variable "blank" cannot be subscribed.
```
where *blank* will be the name of the variable. In order to retrieve subscription results from all variables that have changed, type:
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
where, again, *TSC1* can be replaced with the appropriate object. If the object is not available in the `PUBLISH_ALLOWED` object, this will once again through an error message.