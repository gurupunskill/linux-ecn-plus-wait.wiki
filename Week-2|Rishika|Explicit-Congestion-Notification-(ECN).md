As defined in RFC 3168, ECN is an extension to the TCP packet. It allows end to end network congestion notification without dropping the packets. 

* An ECN enabled router sets a mark in the IP header instead of dropping the packet, the receiver echoes the congestion indication; as if its detected a dropped packet. 