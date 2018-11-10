## Prologue
### Blackbox TCPs and Conventional AQMs
A conventional blackbox TCP would receive no assistance or notification from the network to detect congestion. It would purely rely on packet loss (Either via timeout or duplicate ACKs) to detect congestion. The network's state is probed by the two hosts which gradually increase the number of packets transmitted in one round trip (as governed by the size of the congestion window) until a packet loss occurs.  
A router that is not employing Active Queue Management (AQM) would do nothing to reduce queueing delays. It would merely drop packets on buffer overflow. With AQMs, we can avoid this dropping and prevent synchronization of loss (discussed below). But a standard router with an AQM in the absence of ECN would merely drop all the packets (penalizing all flows equally) on congestion, just like a trash PQM router would. This has its fair share of disadvantages:
1. *Latency-sensitive packets are lost*: Time-sensitive applications must be prioritized over normal applications. For instance, Health monitoring data and an IOS update packet would both be penalized equally by a standard AQM router. 
2. *Packet Loss Synchronisation*: When the router penalizes all the flows, this would cause every flow's congestion window to be reduced and start gradually (whether it be `Slow Start` or AIMD). And all flows would again reach a point of congestion (although the time may vary depending on the RTTs of every flow. It is inevitable though).
3. There is also the possibility where the packet dropped for a flow may have been the last packet sent by the sender. These _tail-end_ packet losses are very expensive to the sender since there is no possibility of duplicate ACKs arriving for this packet. The sender must wait until timeout and wade into the deep latency-full waters of `Slow Start`. 

## RFC 3168. The Addition of Explicit Congestion Notification (ECN) to IP
We'll now discuss the proposed changes to the IP and TCP mechanism to incorporate Explicit Congestion Notification (ECN). The main purpose of ECN is to allow routers with an AQM to notify the hosts of congestion. But routers cannot access the Transport Layer (TCP) data for notification. So, we must resort to using codepoints in the IP Header for communication between the router and the hosts.  
Keep in mind, without ECN, the routers would ruthlessly drop packets to notify congestion. ECN was implemented to prevent this packet loss and yet notify the hosts of congestion. 

### IP Changes
ECN requires two bits in the IP header for four ECN codepoints. This is bit 6 and bit 7 in IP's Types of Service field (TOS) aka Differentiated Services field (dsfield). The code points are shown below.
```
      +-----+-----+
      | ECN FIELD |
      +-----+-----+
        ECT   CE         [Obsolete] RFC 2481 names for the ECN bits.
         0     0         Not-ECT
         0     1         ECT(1)
         1     0         ECT(0)
         1     1         CE

      Figure 1: The ECN Field in IP.

```
ECN mandates that TCP's response to a congestion notification from a Congestion Experienced (CE) packet must be the same as the reponse to a dropped packet. This is done to make ECN's deployment in existing systems easier.  

### TCP changes
ECN requires two bits in the TCP header which it borrows bits 8 and 9 from the Reserved field of the TCP header.  
In the TCP header, ECN uses the ECN-Echo (ECE) flag (Bit 9) for negotiating ECN-Capability. The Congestion Window Reduced flag is used by the sender to indicate that it has received the ECN notification and it has taken appropriate action.

```
        0   1   2   3   4   5   6   7   8   9  10  11  12  13  14  15
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+
      |               |               | C | E | U | A | P | R | S | F |
      | Header Length |    Reserved   | W | C | R | C | S | S | Y | I |
      |               |               | R | E | G | K | H | T | N | N |
      +---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+---+

      Figure 2: The new definition of bytes 13 and 14 of the TCP
                Header.
```

A standard ECN flow would be something like this:
1. Host A, Host B and the router between them are all ECN capable devices. HOST A and B already have established a TCP connection (we'll get to that later).
2. Host A, sets the ECT(0) codepoint in the IP header of the packets it needs to transmit. 
3. The router detects impeding congestion and also notices that the ECT codepoint is set in the packet that it would drop otherwise. Instead of dropping it, it chooses to keep the packet and set the CE (Congestion Experiences) codepoint in the IP header and forwards the packet.
4. Host B (Receiver) receives the packet with the CE codepoint set in the IP header. Then, to notify Host A that congestion has happened, it sets the ECN-Echo (ECE) flag in the TCP ACK that it sends to Host A (Sender).
5. Host A (sender) receives the ACK with the ECE bit set and reacts to the congestion as if a packet has been dropped (as this RFC mandates it do).
6. Host A after taking appropriate action, sets the CWR flag in the TCP header of the next packet it sends to Host B. This is to acknowledge its receipt of and reaction to the ECE flag.

