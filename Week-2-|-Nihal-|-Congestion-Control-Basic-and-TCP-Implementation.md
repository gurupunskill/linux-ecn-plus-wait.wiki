Congestion control and TCP congestion control was learned from Kurros and Ross, after which concepts were solidified during course hours.    

## Basics of Congestion Control  
 * A network is said to be congested when it carries more data that it can handle leading to loss of quality service. It increases the queuing delay, overflow of buffers and a loss of packets as a result.
 * There are various methods of congestion control: Black box, Grey box, and Green box.
 * When only hosts take care of congestion, congestion is detected by the loss of packets or a timeout.
 * When routers also help in congestion control they send a notification in the IP header notifying the hosts the presence of a congestion.
 * Congestion can be reduced by decreasing the rate of transmission and ensuring that the rate of transmission increases at a slower rate.
 * TCP uses New Reno currently which use Slow start, AIMD, fast transmit and fast recovery algorithms.
 * Recieval of an ACK signifies less congestion and results in probing.  

## Slow start
 * In slow start the initial value of cwnd is put as 1 and the ssthresh as infinity.
 * The value of cwnd increases by 1 every time an ACK arrives thus increasing transmission rate. The cwnd doubles after every RTT.
 * Once packet drop is noticed, the cwnd is reset to 1 and the sstreash is put as half of old cwnd value.
 * If the cwnd is greater than sstresh then switch to congestion avoidance(AIMD more accurately).  

## AIMD
 * In AIMD the value of cwnd increases by 1/cwnd every time an ACK arrives thus increasing transmission rate. The cwnd increases by 1 after every RTT.
 * Once packet drop is noticed, the system moves into fast recovery mode if timeout is via duplicate packets, else move into slow start if it was via timeout.  

# Fast Recovery
 * In fast recovery the idea is basically if a duplicate ACK has arrived, it means that the congestion isn't that bad. However, if it is a timeout then the congestion is quite bad.
 * Thus for the former case, we decrease the cwnd to half it's original value and proceeds to AIMD and in the latter case we reset cwnd to 1 and proceed to slow start.  

The FSM of Reno is given below.  

[[images/FSM.png]]

