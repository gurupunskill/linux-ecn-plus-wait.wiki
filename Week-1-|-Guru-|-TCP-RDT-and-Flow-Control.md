# Introduction

# Kurose-Ross Transport Layer Notes
## Reliable Data Transfer in TCP
 * RDT Service over IP's unreliable service.
 * RDT in TCP Ensures that the data stream read out by a process form its' receive buffer is **uncorrupted, without gaps, withour duplication, and in order**.
 * TCP uses a single timer for all segments. 
    * Because having individual timer per segment has considerable overhead.
    * Associate the timer with the oldest unacknowledged segment. 
    * [RFC 6298](https://tools.ietf.org/html/rfc6298) describes the RTO timer algorithm. (Check under 5.)
 * Three main TCP _events_ associated with the sender:
    1. Data received from app layer.
    2. Timer timeout.
    3. ACK received.

    ```
        loop (forever) {
            switch(event) {
                event: data received from application above
                    create TCP segment with sequence number NextSeqNum
                    if (timer currently not running)
                        start timer
                    pass segment to IP
                    NextSeqNum=NextSeqNum+length(data)
                    break;
                    
                event: timer timeout
                    retransmit not-yet-acknowledged segment with 
                        smallest sequence number
                    start timer
                    break;

                event: ACK received, with ACK field value of y
                    if (y > SendBase) {
                        SendBase=y
                        if (there are currently any not-yet-acknowledged segments)
                            start timer
                    }
                    break;
            }
        } /* end of loop forever */

    ```

    Refer nice RDT figures on Page 243, Kurose and Ross
 * The timeout is doubled after every ACK Loss. 
    * But once ACK is received, RTO (Retransmission Timout) is calculated agaiin using the most recent EstRTT and DevRTT values.
    * Offers basic congestion control. Timer expiration is most likely caused by network congestion. 
        - Too many packets arriving at one or more router queues in network path
        - Packets are droppes / Long Queueing delays
        - If source continues to retransmit packets persistently, congestion may get worse. 
        - TCP makes every sender retransmit after longer and longer intervals.
 * Fast Retransmit
    * Magic number 3.
    * TCP Receiver send the sequence number of the last in-order byte it has received.
    * If the sender receives 3 duplicate ACKs (Sender transmits segments back-to-back) for the same Segment, it retransmits the segment before the timer expires. ***Fast Retransmit***.
 * TCP is GBN SR Hybrid.

## Flow Control
 * Make sure sender doesn't overflow the receive buffer.
 * Essentially speed matching => Mathcing the rate at which the sender is sending against the rate at which the receiving application is reading.
 * Sender maintains a receive window variable. Keeps track of the free space in the receiver buffer.
 * Consider that Host A is sending data to Host B. Host B would need to make the following calculation and send it back to Host A.
 
 ```
    rwnd = RcvBufferSize - [LastByteRcvd - LastByteRead]
 ```
 * Host A maintains `LastByteSent` and `LastByteAcked`. `LastByteSent - LastByteAcked` is the amount of unacknowledged data that Host A has sent. Host A needs to ensure that this value is lesser than `rwnd`.
 
 > _There is one minor technical problem with this scheme. To see this, supposeHost B’s receive buffer becomes full so that rwnd = 0. After advertising rwnd = 0 to Host A, also suppose that B has nothing to send to A. Now consider what happens. As the application process at B empties the buffer, TCP does not send new segments with new rwnd values to Host A; indeed, TCP sends a segment to Host A only if it has data to send or if it has an acknowledgment to send. Therefore, Host A is never informed that some space has opened up in Host B’s receive buffer — HostA is blocked and can transmit no more data! To solve this problem, the TCP specification requires Host A to continue to send segments with one data byte when B’s receive  window  is  zero.  These  segments  will  be  acknowledged  by  the  receiver. Eventually the buffer will begin to empty and the acknowledgments will contain a nonzero rwnd value._
>
> The above excerpt from Kurose and Ross offers good insight on a flow control corner case.