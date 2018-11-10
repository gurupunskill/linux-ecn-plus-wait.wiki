## Prologue
### Blackbox TCPs and Conventional AQMs
A conventional blackbox TCP would receive no assistance or notification from the network to detect congestion. It would purely rely on packet loss (Either via timeout or duplicate ACKs) to detect congestion. The network's state is probed by the two hosts which gradually increase the number of packets transmitted in one round trip (as governed by the size of the congestion window) until a packet loss occurs.  

A router that is not employing Active Queue Management (AQM) would do nothing to reduce queueing delays. It would merely drop packets on buffer overflow. With AQMs, we can avoid this dropping and prevent synchronization of loss (discussed below). But a standard router with an AQM in the absence of ECN would merely drop all the packets (penalizing all flows equally) on congestion, just like a trash PQM router would. This has its fair share of disadvantages:
1. Higher packet delay and a large number of packet losses.
2. *Latency-sensitive packets are lost*: Time-sensitive applications must be prioritized over normal applications. For instance, Health monitoring data and an IOS update packet would both be penalized equally by a standard AQM router. 
3. *Packet Loss Synchronisation*: When the router penalizes all the flows, this would cause every flow's congestion window to be reduced and start gradually (whether it be `Slow Start` or AIMD). And all flows would again reach a point of congestion (although the time may vary depending on the RTTs of every flow. It is inevitable though).
4. There is also the possibility where the packet dropped for a flow may have been the last packet sent by the sender. These _tail-end_ packet losses are very expensive to the sender since there is no possibility of duplicate ACKs arriving for this packet. The sender must wait until timeout and wade into the deep latency-full waters of `Slow Start`. 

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
ECN mandates that TCP's response to a congestion notification from a Congestion Experienced (CE) packet must be the same as the response to a dropped packet. This is done to make ECN's deployment in existing systems easier.  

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
### How does ECN work?
A typical sequence of events for an ECN enabled host would be something like this:
1. Host A, Host B and the router between them are all ECN capable devices. HOST A and B already have established a TCP connection (we'll get to that later).
2. Host A sets the ECT(0) codepoint in the IP header of the packets it needs to transmit. 
3. The router detects impending congestion and also notices that the ECT codepoint is set in the packet that it would drop otherwise. Instead of dropping it, it chooses to keep the packet and set the CE (Congestion Experiences) codepoint in the IP header and forwards the packet.
4. Host B (Receiver) receives the packet with the CE codepoint set in the IP header. Then, to notify Host A that congestion has happened, it sets the ECN-Echo (ECE) flag in the TCP ACK that it sends to Host A (Sender).
5. Host A (sender) receives the ACK with the ECE bit set and reacts to the congestion as if a packet has been dropped (as this RFC mandates it does).
6. Host A, after taking appropriate action, sets the CWR flag in the TCP header of the next packet it sends to Host B. This is to acknowledge its receipt of and reaction to the ECE flag.

> Now, a question arises. Why can't the router send a notification directly to Host A, instead of going indirectly through B?  
> This is because of the routing asymmetry on the Internet. A packet sent to B via one route need not imply that the ACK from B will be sent to A via the same route. This means that the router would then need to keep track of which MAC and IP the address had come from, which would make ECN very expensive for large networks. 

### TCP initialization with ECN
To use ECN, both hosts must first exchange information about their willingness to use ECN. To do so, RFC 3168 makes the following changes to the SYN and SYN-ACK packets:
```
   We call a SYN packet with the ECE and CWR flags set an 
   "ECN-setup SYN packet", and we call a SYN packet with at least one 
   of the ECE and CWR flags not set a "non-ECN-setup SYN packet".  
   Similarly, we call a SYN-ACK packet with only the ECE
   flag set but the CWR flag not set an "ECN-setup SYN-ACK packet", and
   we call a SYN-ACK packet with any other configuration of the ECE and
   CWR flags a "non-ECN-setup SYN-ACK packet".
```
The initialization works like this:
1. Host A sends an ECN-setup SYN packet. Setting both the ECE and the CWR bits for a SYN packet indicates that the sending TCP is ECN-Capable (and not as an indication of congestion).
2. Host B replies with an ECN-setup SYN-ACK packet, where the ECE flag is set but not the CWR flag. This serves as an indication that host B is also ECN-capable. If not, Host B would respond with a standard non-ECN-setup SYN-ACK packet.
Only after this initialization can any of the hosts set the ECT codepoint on any of their data packets. 
A receiver will respond to incoming data packets that have the CE codepoint set in the IP header by setting ECE in outgoing TCP Acknowledgement (ACK) packets. And a sender will respond to incoming packets that have ECE set by reducing the congestion window and setting CWR when appropriate.  

### Some inobvious specifics
 * If a host sets the ECT codepoint then it MUST correctly set/clear the CWR TCP bit on all subsequent packets in the connection. 
 * The hosts are NOT ALLOWED to set the ECT codepoints in IP during initialisation. 
 * The RFC also mandates that the hosts not react to the ECE flag more than once per window of data. ie. TCP should reduce the congestion window only once per RTT.
 * Hosts MUST NOT set ECT codepoints in the IP header for retransmitted packets. Hosts must also ignore the ECN TCP fields of the incoming data packets that are outside the receiver's current window. 
> Why not set ECT for the SYN and SYN-ACK packets as well?  
> 1. This gives more information to a malicious intermediate router. It can use this information to reinforce a flooding attack by setting the ECE bits in its packets.  
> 2. There is no assurance that the other end or any of the intermediaries are ECN-enabled. So expecting a ECN response is futile.  
>  
> Why should retransmitted packet not have the ECT bit enabled?
> 1. If the TCP sender were to set an ECT codepoint on a retransmitted packet, then if an unnecessarily-retransmitted packet was later dropped in the network, the end nodes would never receive the indication of congestion from the router setting the CE codepoint. Thus, setting an ECT codepoint on retransmitted data packets is not consistent with the robust delivery of the congestion indication even for packets that are later dropped in the network.  
> 2. In addition, an attacker capable of spoofing the IP source address of the TCP sender could send data packets with arbitrary sequence numbers, with the CE codepoint set in the IP header.  On receiving this spoofed data packet, the TCP data receiver would determine that the data does not lie in the current receive window, and return a duplicate acknowledgement.  
> So, denying the retransmitted packets ECN protection is okay since in an ECN-enabled environment the congestions would be mild and packets would bet rarely dropped due to congestion in the first place, and so instances of retransmitted packets should very rarely arise. If packets are being retransmitted, then ECN couldn't prevent those packet losses either way, making it no better than a standard blacbox TCP.

```
   On receiving an out-of-window packet, the TCP data
   receiver has to decide whether or not to treat the CE codepoint in
   the packet header as a valid indication of congestion, and therefore
   whether to return ECN-Echo indications to the TCP data sender.  If
   the TCP data receiver ignored the CE codepoint in an out-of-window
   packet, then the TCP data sender would not receive this possibly-
   legitimate indication of congestion from the network, resulting in a
   violation of end-to-end congestion control.  On the other hand, if
   the TCP data receiver honors the CE indication in the out-of-window
   packet, and reports the indication of congestion to the TCP data
   sender, then the malicious node that created the spoofed, out-of-
   window packet has successfully "attacked" the TCP connection by
   forcing the data sender to unnecessarily reduce (halve) its
   congestion window.  To prevent such a denial-of-service attack, we
   specify that a legitimate TCP data sender MUST NOT set an ECT
   codepoint on retransmitted data packets, and that the TCP data
   receiver SHOULD ignore the CE codepoint on out-of-window packets.
```
## Advantages
RFC 5562 summarizes the advantages really well.
```
   The use of ECN allows TCP to react to
   congestion while avoiding unnecessary retransmission timeouts.  Thus,
   using ECN has several benefits:

   1) For short transfers, a TCP connection's congestion window may be
      small.  For example, if the current window contains only one
      packet, and that packet is dropped, TCP will have to wait for a
      retransmission timeout to recover, reducing its overall
      throughput.  Similarly, if the current window contains only a few
      packets and one of those packets is dropped, there might not be
      enough duplicate acknowledgements for a fast retransmission, and
      the sender of the data packet might have to wait for a delay of
      several round-trip times (RTT) using Limited Transmit [RFC3042].
      With the use of ECN, short flows are less likely to have packets
      dropped, sometimes avoiding unnecessary delays or costly
      retransmission timeouts.

   2) While longer flows may not see substantially improved throughput
      with the use of ECN, they may experience lower loss.  This may
      benefit TCP applications that are latency- and loss-sensitive,
      because of the avoidance of retransmissions.
```