## Prologue
`RFC 3168` does not allow setting ECT codepoints on the SYN and the SYN/ACK packets. However, considering the large costs to a TCP transfer if a SYN/ACK packet is dropped due to the resulting transmission timeout, `The Power of ECN`, a paper published by _Aleksandar Kuzmanovic_ specifies a new ECN+ that would set ECT for the SYN/ACK packets as well.

ECT should **not** be set for SYN packets.
1. There are no guarantees that the other endpoint is ECN capable, or that it would be able to understand and react if the ECN/CE bits were set by a congested router. 
2. The ECT field in TCP SYN packets may be misused by malicious clients to improve the well-known TCP SYN attack, where the goal is to congest the web server’s listen queue by sending a large number of TCP SYN packets. By setting the ECT bit in TCP SYN packet’s headers, a malicious client would be able to easily inject a large number of TCP SYN packets through a potentially congested ECN enabled router. 

So, the SYN packet transmission remains unchanged from `RFC 3168`. So to initialize the connection, Host A would transmit an ECN-setup SYN packet to Host B.

On the other hand using ECT for SYN/ACK packets on the other hand is extremely beneficial with almost no disadvantages.
1. When the receiver gets a SYN packet with ECE set in the TCP header, it _knows_ that the sender is ECN capable. So, there's nothing stopping the receiver from immediately applying ECN and setting the ECT bit to the SYN/ACK Packet.
2. There aren't any security flaws. Provoking a "SYN/ACK Flood" to deny service to other parties would be inefficient because third parties would immediately drop these packets since they know that they didn't generate a SYN packet. 
3. There are tremendous benefits to performance. 

## The Specifics

### ECN+
__ECN+ mandates that Host A on receipt of a ECN Enabled SYN/ACK immediately send an ACK (Or a Piggybacked Data ACK) despite the state of the ECN/CE bit.__ Basically, even if the IP fields had the CE codepoint set, Host A shouldn't react but rather immediately send a packet.

``` The fundamental reason is that the existence of a congestion notification is not a valid indication that the flow should not be “admitted” into the system; that is only a necessity when packet losses are used to convey the network state.```

> There are three reasons why the above behavior will not cause a congestio collapse. 
> 1. If the network is indeed congested, the first data packet will re-experience congestion at the router, which will set the ECN/CE bit in the first TCP DATA packet. This will force Host B to set the ECN-Echo bit in the corresponding TCP ACK packet, which will further cause Host A to initially wait for a timeout of 3 seconds before re-sending the packet, and even longer if the congestion persists. Thus, the exponential backoff mechanism, which is necessary to protect network stability, is still in place. 
> 2. AQM algorithms are able to control extremely large flow aggregates. 
> 3. Even in an extremely heavily congested scenario caused by short-lived flows, the above approach only improves the performance without causing any stability side effects.

> TCP Hosts are only allowed to send data after the connection is in the `ESTABLISHED` state. This is after the receiver processes the receipts of the ACK in the final step of the three way handshake. Are we allowed to send data along with an ACK since technically the data would be sent before the TCP connection has reached the _ESTABLISHED_ State?
> 
> Yes. It's okay to send the data as long as the receiver buffers the data and only processes the data after it has processed the ACK. This is allowed from RFC 793.

### ECN+/Wait

Unlike a _vanilla_ ECN+ implementation where Host A responds as soon as it receives a SYN/ACK (irrespective of the ECT bits in the SYN/ACK packet's IP), RFC 5562 suggests restarting the retransmission timer and waiting for 3 seconds before sending an ACK or a piggybacked Data ACK.  
This reaction is similar to what `RFC 3168` recommends we do when the congestion window is reduced all the way to 1 and CE is still set on an incoming data packet => restart the transmission timer and send the data packet on timeout.  

#### SYN/ACK Packets Dropped in the Network

```
      ---------------------------------------------------------------
         TCP Node A             Router                  TCP Node B
         (initiator)                                   (responder)
         ----------             ------                  ----------

         ECN-setup SYN packet --->
                                          ECN-setup SYN packet --->

                               <--- ECN-setup SYN/ACK, possibly ECT
                                                 3-second timer set
                             SYN/ACK dropped               .
                                                           .
                                                           .
                                             3-second timer expires
                                    <--- ECN-setup SYN/ACK, not ECT
         <--- ECN-setup SYN/ACK
         Data/ACK --->
                                                      Data/ACK --->
                                   <--- Data (one to four segments)
      ---------------------------------------------------------------

            Figure 1: SYN exchange with the SYN/ACK packet dropped
```

If the SYN/ACK packet is dropped in the network, Host B waits for three seconds for the retransmission timer to expire. If the SYN/ACK packet with the ECT codepoint is dropeed then the responder should resend the SYN/ACK packet without the ECT codepoint set. 

