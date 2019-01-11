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

If you are a developer and wish to add additional processes to the framework, or if you would like to further understand the internals of the publish/subscribe abstraction, you are encouraged to review [this page](https://github.com/AboudyKreidieh/truck-code/wiki/Interacting-with-the-Pub-Sub-Server).