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

<img align="center" width="400" height="200" src="https://github.com/AboudyKreidieh/truck-code/blob/master/docs/img/eq_pgn.png">

In order to process J1939-formatted messages provided into their message specific format, a series of J1939 interpreter classes are implemented. These classes provide a sequence of common methods that may be used to systematically convert messages from the format seen in Fig.~\textbf{blank} to a more appropriate format as depicted in the J1939/71 standard. \textbf{blank}.

* **convert** (j1939\_pdu\_typ\* $\to$ void\*): This is the main method. It takes a PDU message, converts the data into its message specific format as dictated by the J1939/71 standard, and places the data in an object designed for that message. The message-specific associated with all interpreters can be found in \texttt{src/jbus/j1939\_struct.h}. For example, if the message is of type TURBO (or turbocharger), the object consists of attributes for the turbocharger speed and lube oil temperature. A pointer to the newly generated object is then returned by this methods for later used.
* **publish** (void\* $\to$ NULL)}: Publishes the message derived from the convert method above to the pub/sub server under the same name as the message (e.g. TSC1).
* **import**: (blank). This is mainly for post-processing purposes and in order to convert strings of data printed data back into their structured format. For example, this is used to parse the string of PDU messages depicted in Fig. **blank** into a *j1939\_pdu\_typ* object.
* **print**: This is used mostly for debugging purposes and to collect information from the trucks in real-time 

Algorithm~\ref{alg:j1939_process} describes the procedure through which a PDU message is converted to its message specific format. Before execution, a map of interpreters is constructed to match each interpreter with its PGN value. During execution, the task first checks the pub/sub server for new PDU-formatted messaged. If a new message is received, the PGN value of the message is computed from the PDU format and PDU specific values and used to determine which J1939 interpreter should be used to correctly process the message. The interpreter's \texttt{covert} method is used to convert the PDU-formatted message to its message specific format, and finally the converted message is published to the pub/sub server for use my other methods.

![](https://github.com/AboudyKreidieh/truck-code/blob/master/docs/img/alg_process_j1939.png)

\begin{algorithm}
\caption{Process J1939 messages}\label{alg:j1939_process}
\begin{algorithmic}[1]
\Procedure{Translate\_PDU}{}
    \State $\textit{interpreters} \gets \text{mapping from }\textit{PGN}\text{ to }\textit{interpreter}$\\

    \While {true}
        \State $pdu\_message \gets \texttt{subscribe}()$
        \If {$pdu\_message \neq \text{NULL}$}
        \State $PGN \gets \texttt{get\_PGN}(pdu\_message)$
        \State $message \gets interpreters[PGN].\texttt{convert}(pdu\_message)$
        \State $interpreters[PGN].\texttt{publish}(message)$
        \EndIf
        % \If {$\textit{string}(i) = \textit{path}(j)$}
        % \State $j \gets j-1$.
        % \State $i \gets i-1$.
        % \State \textbf{goto} \emph{loop}.
        % \State \textbf{close};
        % \EndIf
% \EndProcedure
\end{algorithmic}
\end{algorithm}

# Interpretable J1939 Messages
Only a subset of the J1939 message are available within the truck-code framework. These messages are:

| Message type | Description |
| ------------ | ----------- |
| TSC1         | blank       |
| EEC1         | blank       |