## Explicit Congestion Notification(ECN)
As defined in RFC 3168, ECN is an extension to the TCP packet. It allows end to end network congestion notification without dropping the packets. 

* An ECN enabled router sets a mark in the IP header instead of dropping the packet, the receiver echoes the congestion indication; as if its detected a dropped packet. 

### Congestion Control vs. Congestion Avoidance 
* Congestion Control: Classic TCP waits for congestion to occur then recovers and adjusts the congestion window. It needs to see loss to slow down. 

* Congestion Avoidance: The network would be better if congestion could be avoided altogether: better performance due to low levels of loss and low levels of delay. 

### Addition of ECN in IP
* There is a 2 bit ECN field in the IP header; So the four code points are 00,01,10,11. 
* The data sender sets the code points 01 (ECT 0) & 10 (ECT 1) to indicate that the end-points are ECN enabled; These code points are also known as ECN-Capable Transport (ECT).  
* Sender can use either 01 or 10 to indicate ECT. These codes are mainly used to verify the the CE code will not be erased. 

![](https://patentimages.storage.googleapis.com/27/3c/87/407f3c6ee4b8f9/US20150029887A1-20150129-D00000.png)

* The not-ETC code point 00 indicates that the packet is not using ECN 
* The CE code point 11 is used to indicate congestion; set by the router. 