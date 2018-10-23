## Basics of Transport Layer  
 * Transport layer provides logical communication between two processes on two different hosts.
 * It is implemented only at the end systems and the data is sent in the form of segments.
 * The main functionality that should be present in any transport layer protocol is **multiplexing and demultiplexing.**
 * Other functionalities that are usually provided are error checking, reliability and congestion control.  
  
## Multiplexing and Demultiplexing  
 * The process of obtaining segments from network layer and passing it onto the application via its socket is called demultiplexing.
 * Each socket has a unique ID called a **port number**.
 * 0-1024 are well known port numbers which were decided in **RFC 1700**. Eg: HTTPs is 443
  
  The following is a **wireshark snippet** of a brief session where a github tab was momentiarily opened.  
  1. Three way handshake can be seen along with session termination.
  2. HTTPs has a port number of 443.
  3. TCP header fields can been below, with fields such as ACK number, SEQ number, window size etc.  

  ![Snippet1](https://drive.google.com/file/d/13Au_x0-6g5xjiGpiv--S6g6xue64j3Gq/view?usp=sharing)

 * UDP is connectionless and hence the socket is a two tuple while TCP is connection oriented and the socket is four tupled.

## UDP Basics  
 * It is a **connectionless** protocol, no handshake involved and was defined in RFC 768.
 * Adds almost nothing to IP other than a bit of error checking and IPC.
 * UDP is chosen over TCP has the apps have more control of data being sent, there are no connection states and for the small packet overhead.
 * RIP updates, SNMP and DNS work on UDP.
  
  The UDP header is 8B big and is shown in this **wireshark snippet**. It has 4 main parts.
  1. Source port #
  2. Destination port #
  3. Length
  4. Checksum

  ![Snippet2](https://drive.google.com/file/d/1UV0PAkGaS8me--qz6czJl3peZHX47xup/view?usp=sharing)

## UDP Variations  
  There are various other protocols which add on features of reliability and congestion control to this light weight UDP protocol getting the benefits of high-capacity throughput, minimal overhead, and the highest possible "goodput".  
  In **RUDP (Reliable UDP)**, each missing packet is indexed and once main transfer is done, all missing packets are retransferred. This can onlybe used in specific applications, but it still is very useful.
  Another important protocol is **DCCP (Datagram Congestion Control Protocol**. It:
  1. Provides reliability to UDP.
  2. Adds congestion control.
  It is first being implemented in Google go. The github link to the repo can be found [here](https://github.com/petar/GoDCCP). Furthermore [RFC 4340](https://tools.ietf.org/html/rfc4340) defines DCCP in detail.  
  > The Datagram Congestion Control Protocol (DCCP) is a transport
   protocol that provides bidirectional unicast connections of
   congestion-controlled unreliable datagrams.  DCCP is suitable for
   applications that transfer fairly large amounts of data and that can
   benefit from control over the tradeoff between timeliness and
   reliability.
   * Congestion control has **ECN** incorporated within it.
   * DCCP is intended for applications such as streaming media that can
   benefit from control over the tradeoffs between delay and reliable
   in-order delivery.