# Table of contents
- [Introduction](#introduction)
- [Overview of Processes](#overview-of-processes)
- [Communication Between Processes](#communication-between-processes)

# Introduction
The processes spread out within the truck-code framework are responsible for **blank**. An overview of the list of processes available within the framework can be seen in Figure 1 below. These

# Overview of Processes
The below pages provide a detailed description of each of process available within the framework.

* [can_man](#can_man)
* [rd_j1939](./rd_j1939.md)
* [translate_pdu](#translate_pdu)
* [comm](#comm)
* [long_out](#long_out)
* [ctrl_long](#ctrl_long)
* [log](#log)
* [dvi](#dvi)

## can_man
blank

## translate_pdu
The `translate_pdu` process is responsible for post-processing messages that have been collected during the logging process into a format that is human-interpretable. This is to assist in the analysis of vehicle performance during the research and development procedure, and to facilitate the procedure of debugging the device during production from the perspective of the internal vehicle properties communicated via the J-bus.

As discussed in [this page](https://github.com/AboudyKreidieh/truck-code/wiki/Interpreting-J1939-Messages), messages are provided by the J-bus as generic PDU-formatted messages, which serve as a compact form of passing vehicle state information. This is also the format that the messages are logged and stored. An example of a logged file can be seen in the figure below.

![](https://github.com/AboudyKreidieh/truck-code/blob/master/resources/img/stored_pdu.png)

In order to transform the messages in the file into the formats described [here](https://github.com/AboudyKreidieh/truck-code/wiki/Interpreting-J1939-Messages#interpretable-j1939-messages), the `translate_pdu` can be called as follows:

```
./translate_pdu INFILE -o OUTFILE
```

This takes the path to the above file as an input and creates an output file in the path `OUTFILE` (defaulted to *j1939_output.txt*) of the form seen in the figure below:

![](https://github.com/AboudyKreidieh/truck-code/blob/master/resources/img/stored_j1939.png)

If, alternatively, you would like to return the messages in a slightly more compact format where the names of each element is not returned, this can be done by adding a `-n` flag to the command:

```
./translate_pdu INFILE -o OUTFILE -n
```

The resulting file can be seen in the figure below:

![](https://github.com/AboudyKreidieh/truck-code/blob/master/resources/img/stored_j1939_numeric.png)

## comm
The `comm` process is responsible for sending and receiving basic safety messages between vehicles. The messages are shared using the dynamic short range communication (DSRC) communication protocol, described in this [article](TODO).

## long_out
blank

## ctrl_long
blank

## log
blank

## sql2txt

## dvi
blank

# Communication Between Processes
Processes communicate asynchronous messages with one another via a publish/subscribe interface within the QNX operating system called "Persistent Publish/Subcribe", or [PPS](http://www.qnx.com/developers/docs/qnxcar2/index.jsp?topic=%2Fcom.qnx.doc.qnxcar2.ppsref%2Ftopic%2Fhowppsworks.html). These message are often communicated to multiple processes simultaneously. For example, the J1939 messages that are communicated to the PPS server by the `rd_j1939` process is received by both the `ctrl_long` and `logger` processes.

If you are a developer and wish to add additional processes to the framework, or if you would like to further understand the internals of the publish/subscribe abstraction, you are encouraged to review [this page](https://github.com/AboudyKreidieh/truck-code/wiki/Interacting-with-the-Pub-Sub-Server).
