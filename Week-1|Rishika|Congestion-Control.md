## Network Congestion Basic

Network congestion occurs when senders overflows the network with too many packets. Degraded quality of service (QoS) is a result of the improper handling of network traffic. Symptoms of congestion: excess packet delay, packet loss and retransmission. Congestion can be caused due to multiple reasons such as low link bandwidth, greedy network apps or poorly design and configured network infrastructure. greedy network apps such as video streaming or file sharing lack tcp flow/congestion control mechanism and can contribute to congestion. 

## Congestion Control 

* TCP resorts to packet drops to indicate congestion in the network. The main function of TCP is to control the reliable transfer of data from sender to receiver. 

* Flow control in TCP makes sure that the source host does not overflow, whereas congestion control ensures that even the routers along the path does not become overflowed. 

* TCP Congestion control method prevents congestion or remove the congestion once it has occurred. These congestion control algorithms are based on the concept that the network is "Black Box". 

* Congestion state of network is determined by end systems examining the network state by slowly increase the network load until the network becomes congested - TCP determines congestion window by by gradually increasing the window size until a dropped packet is detected.  

* Fast retransmit and Fast recovery are the congestion management techniques involved in these algorithms. This minimises the throughput of the output. 

* Disadvantage: dropping of a packet can cause build up of queues at the router this could lead to loss of packets across multiple flows. 

### Active Queue Mangament (AQM)

AQM mechanism detects congestion before an overflow/drop occurs. Therefore this reduces queuing delay for all the traffic on that network. 

* Advantages: discussed in RFC 2309. Disadvantage caused by dropping of packet to detect overflow is eliminated through this technique. 

* AQM allows routers to use congestion experienced (CE) as codepoint in the packet header that is used to indicate congestion instead of packet drops. 

* AQM allows reduces the impact of loss on latency-sensitive flows. 

AQM used Random Early Detection(RED) to detect congestions which is being deployed in RFC 2309. AQM has different mechanisms to detect congestion, however without ECN, AQM uses packet drop as an indication. 
