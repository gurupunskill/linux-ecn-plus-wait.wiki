## Network Congestion Basic

Network congestion occurs when senders overflows the network with too many packets. Degraded quality of service (QoS) is a result of the improper handling of network traffic. Symptoms of congestion: excess packet delay, packet loss and retransmission. Congestion can be caused due to multiple reasons such as low link bandwidth, greedy network apps or poorly design and configured network infrastructure. greedy network apps such as video streaming or file sharing lack tcp flow/congestion control mechanism and can contribute to congestion. 

## Congestion Control 

TCP resorts to packet drops to indicate congestion in the network. The main function of TCP is to control the reliable transfer of data from sender to receiver. 

Flow control in TCP makes sure that the source host does not overflow, whereas congestion control ensures that even the routers along the path does not become overflowed. 

TCP Congestion control method prevents congestion or remove the congestion once it has occurred. These congestion control algorithms are based on the concept that the network is "Black Box". 

Congestion state of network is determined by end systems examining the network state by slowly increase the network load until the network becomes congested - TCP determines congestion window by by gradually increasing the window size until a dropped packet is detected.  

Fast retransmit and Fast recovery are the congestion management techniques involved in these algorithms. This minimises the throughput of the output. 
