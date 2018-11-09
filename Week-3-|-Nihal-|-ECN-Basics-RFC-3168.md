RFC 3168 is titles "The Addition of Explicit Congestion Notification (ECN) to IP" and talks about ECN.   

In TCP without ECN being implemented, congestion control is indicated by the presence of a packet loss. This packet loss impact is'nt seen much in thr throughput because of the FR-FR algorithm. Hoever, there are some cases where invidual packetlosses and delays incurred by packet losses are a huge problem , eg: Interactive traffic.  

In the current black box approach the only of indicating congestion was via a packet loss which is not good for packet loss sensitive networks. Thus it is necessary for the network to tell the nodes beforehand if a congestion is going to occur. AQM algorithm at the router sides predicts congestion earlier on in the network and informs the nodes of the congestion, the nodes then reduce the transmission rate. This notification can be done by setting a Congestion Experienced(CE) flag in the header. This thus provides us another way of notifying congestion apart from a packet loss.  
 
[[image/ecn1.png]]

> In the IP header, there is a 1 byte of data in the first reserved for TOS (type of service). Over here the last two bits are used for ECN (namely bits 6 and 7). Bit 6 is the ECN-Capable Transport (ECT) bit which is set when the nodes are ECN capable while bit 7 is the CE bit which indicates conngestion. 01 is not defined. ECT is necessary as not all nodes are ECN capable. Futhermore, CE is only set when the packet is going to be dropped as a result of queue overflow or when a packet loss is going to occur. 

For TCP, ECN requires three new pieces of functionality:

 * Negotiation between the endpoints during connection setup to determine if they are both ECN-capable.
 * An ECN-Echo (ECE) flag in the TCP header so that the data receiver can inform the data sender when a CE packet has been received.
 * And a Congestion Window Reduced (CWR) flag in the TCP header so that the data sender can inform the data receiver that the congestion window has been reduced.  

In the TCP header buts 4-7 are reserved. In this bit 8 is being used for CWR flag (to notify reciever that ECE flag has been seen and congestion has been taken care of) and the bit 9 is used for the ECE flag (it is first set in the TCP ACK packet to notify the sender that the network is congested, which is known by the CE flag being set in the IP header).  
[[image/ecn2.png]] 

For a TCP connection, a typical sequence of events in an ECN-based reaction to congestion is as shown (screenshot from RFC 3168 as it is well written)  
[[image/ecn3.png]]







