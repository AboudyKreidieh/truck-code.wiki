# Table of contents
- [Introduction](#introduction)
- [Overview of Processes](#overview-of-processes)
- [Communication Between Processes](#communication-between-processes)

# Introduction
The processes spread out within the truck-code framework are responsible for everything from data acquisition and logging to torque/brake control. A sketch of the general architecture and how the various software processes interact with one another can be seen in the figure below. Each of these processes are described in detail in the next section.

![](https://github.com/AboudyKreidieh/truck-code/blob/master/resources/img/architecture.png)

**TODO: figure**

# Overview of Processes
The below pages provide a detailed description of each of process available within the framework.

* [can_man](https://github.com/AboudyKreidieh/truck-code/wiki/can_man)
* [rd_j1939](https://github.com/AboudyKreidieh/truck-code/wiki/rd_j1939)
* [translate_pdu](https://github.com/AboudyKreidieh/truck-code/wiki/translate_pdu)
* [comm](https://github.com/AboudyKreidieh/truck-code/wiki/comm)
* [log](https://github.com/AboudyKreidieh/truck-code/wiki/log)
* [sql2txt](https://github.com/AboudyKreidieh/truck-code/wiki/sql2txt)
* [ctrl_long](https://github.com/AboudyKreidieh/truck-code/wiki/ctrl_long)
* [dvi](https://github.com/AboudyKreidieh/truck-code/wiki/dvi)

# Communication Between Processes
Processes communicate asynchronous messages with one another via a publish/subscribe interface within the QNX operating system called "Persistent Publish/Subcribe", or [PPS](http://www.qnx.com/developers/docs/qnxcar2/index.jsp?topic=%2Fcom.qnx.doc.qnxcar2.ppsref%2Ftopic%2Fhowppsworks.html). These message are often communicated to multiple processes simultaneously. For example, the J1939 messages that are communicated to the PPS server by the `rd_j1939` process is received by both the `ctrl_long` and `logger` processes.

If you are a developer and wish to add additional processes to the framework, or if you would like to further understand the internals of the publish/subscribe abstraction, you are encouraged to review [this page](https://github.com/AboudyKreidieh/truck-code/wiki/Interacting-with-the-Pub-Sub-Server).
