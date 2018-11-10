# ECN Implementation in Linux

This document will detail every (as many as possible) structure, variable and function used with respect to ECN. This document would serve as a useful reference during our ECN+ Implementation.

## Socket overview

The state of the TCP connection is stored in a sock structure. `sock` structure is a protocol-independent entity that stores information about source and destination addresses to be used for the connection, a pointer to the destination cache that is used for finding packet destinations efficiently, and other miscellaneous data about the connection state. The `sock` structure is defined in [include/net/sock.h](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/include/net/sock.h).


The sock structure has also a protocol specific portion of data, in which the TCP state is stored. This area holds information about the current congestion window size, maximum segment size, roundtrip time measurements, retransmission counters, and various other statistics. 
Each packet belonging to a socket is held in a structure called sk buff. Each socket has a dedicated queues for incoming and outgoing `sk_buff`s. In addition to the packet header and payload, sk buff has a small control portion, that includes various pointers and protocol identifiers. `sk_buff`s are linked to each other as a circular bidirectional linked list, which allows flexible iteration through packets. There is no physical socket buffers for incoming and outgoing data, but the socket buffer sizes that are set, for example, by using socket options only set an upper limit to the number of `sk_buff`s that may be linked to the socket.

I'm going to be taking some relevant parts of the `sock` struct and describe it.

```cpp
struct sock {
	.
	.
	socket_lock_t		sk_lock;
	struct sk_buff_head	sk_error_queue;
	struct sk_buff_head	sk_receive_queue;
	.
	.
	union {
		struct sk_buff	*sk_send_head;
		struct rb_root	tcp_rtx_queue;
	};
	struct sk_buff_head	sk_write_queue;	
}
```

`sk_lock` is a socket lock that ensures that only one process can use the socket at a time. It's used to prevent synchronization issues. `sk_receive_queue` holds the head pointer to the socket's receive queue. The `tcp_rtx_queue` is the head pointer to the red black tree holding all the packets that need to be retransmitted. `sk_write_queue` is the head pointer to the socket's write queue.

## [inet_ecn.h](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/include/net/inet_ecn.h)
`inet_ecn.h` is a header file that defines structs and functions to manipulate the IP headers for ECN.
```cpp
enum {
	INET_ECN_NOT_ECT = 0,	
	INET_ECN_ECT_1 = 1,
	INET_ECN_ECT_0 = 2,
	INET_ECN_CE = 3,
	INET_ECN_MASK = 3,
};
```
This enum defines the combined ECT, CE bits (bit 6 and 7 in the Type of Service (ToS) field of the IP header) that need to indicate the corresponding ECN states. This is defined in `RFC 3168 Section 5`.

---

```cpp
static inline int INET_ECN_is_ce(__u8 dsfield)
{
	return (dsfield & INET_ECN_MASK) == INET_ECN_CE;
}

static inline int INET_ECN_is_not_ect(__u8 dsfield)
{
	return (dsfield & INET_ECN_MASK) == INET_ECN_NOT_ECT;
}

static inline int INET_ECN_is_capable(__u8 dsfield)
{
	return dsfield & INET_ECN_ECT_0;
}
```

`__u8` is a type alias for an `unsigned char`. It's basically a 8bit long variable. `dsfield` is the IP ToS field that you'd need to pass to the function. The functions are pretty self-explnatory. `INET_ECN_is_ce` checks if the `dsfield` is `CE = 3 = 00000011`. CE stands for Congestion Experienced. `INET_ECN_not_ect` checks if the field is not ecn enabled (checks for `00`). `INET_ECN_is_capable` checks whether the ECN bits is set to ECT0 (`10`). ECT0 indicates that the packet is ECN enabled.

---

```cpp
static inline void INET_ECN_xmit(struct sock *sk)
{
	inet_sk(sk)->tos |= INET_ECN_ECT_0;
	if (inet6_sk(sk) != NULL)
		inet6_sk(sk)->tclass |= INET_ECN_ECT_0;
}

static inline void INET_ECN_dontxmit(struct sock *sk)
{
	inet_sk(sk)->tos &= ~INET_ECN_MASK;
	if (inet6_sk(sk) != NULL)
		inet6_sk(sk)->tclass &= ~INET_ECN_MASK;
}
```

`inet_sk` is a function rapper that converts a `sock` to an `inet_sock`. `tos` is the type of service field in the IPv4 header. `INET_ECN_xmit` works as an initialiser. It sets bit6 and bit7 of the tos to ECT0. `INET_ECN_dontxmit` sets it to 00.

---

```cpp
static inline int IP_ECN_set_ce(struct iphdr *iph)
{
	u32 check = (__force u32)iph->check;
	u32 ecn = (iph->tos + 1) & INET_ECN_MASK;

	/*
	 * After the last operation we have (in binary):
	 * INET_ECN_NOT_ECT => 01
	 * INET_ECN_ECT_1   => 10
	 * INET_ECN_ECT_0   => 11
	 * INET_ECN_CE      => 00
	 */
	if (!(ecn & 2))
		return !ecn;

	/*
	 * The following gives us:
	 * INET_ECN_ECT_1 => check += htons(0xFFFD)
	 * INET_ECN_ECT_0 => check += htons(0xFFFE)
	 */
	check += (__force u16)htons(0xFFFB) + (__force u16)htons(ecn);

	iph->check = (__force __sum16)(check + (check>=0xFFFF));
	iph->tos |= INET_ECN_CE;
	return 1;
}
```

`IP_ECN_set_ce()` takes in a iphdr (defined in ip.h) and sets the tos ECN codepoints to `CE = 11`. Surprisingly, there are comments in this piece of code. `u32 ecn = (iph->tos + 1) & INET_ECN_MASK;` takes the TOS field, adds 1 to it and, gets the last two bits of this new `tos+1`. This gives us the new corresponding states for the defined ECN states. If the ECN codepoints are set to `NOT_ECT` or `CE`, then the function returns `!ecn`. This means that for `NOT_ECT`, it'll return 0, indicating that ECN is not enabled and hence ther is nothing to set. For the `CE` case, we have nothing to do and the function will return 1 indicating success. For the other two cases, we need to modify the tos and make the corresponding changes to the checksum(`iph->check`). 

This function is later called in `IP6_ECN_set_ce()` which basically does the same thing as the above function but also makes the corresponding changes for the IPv6 header. (IPv6, in my understanding, has differenct checksum calculations).

```cpp
static inline int INET_ECN_set_ce(struct sk_buff *skb)
{
	switch (skb->protocol) {
	case cpu_to_be16(ETH_P_IP):
		if (skb_network_header(skb) + sizeof(struct iphdr) <=
		    skb_tail_pointer(skb))
			return IP_ECN_set_ce(ip_hdr(skb));
		break;

	case cpu_to_be16(ETH_P_IPV6):
		if (skb_network_header(skb) + sizeof(struct ipv6hdr) <=
		    skb_tail_pointer(skb))
			return IP6_ECN_set_ce(skb, ipv6_hdr(skb));
		break;
	}

	return 0;
}
```

The two IPv4 and IPv6 variations are then called in `INET_ECN_set_ce()` which uses a switch case for the two protocols. 

> What is `__force` and `__sum16` and `__(insert_anything_here)`?
> _These are preprocessor macros that is used to ensure that the variables defined are compiled in the way they're expected to_ is what a quick google search provided me with. You can see their usefulness with `__sum16`. `check`, which is originally a 16bit variable is defined as a `u32` because of overflow possibilities on addition. So any conversions and additions that we should make must be in `u16` so that we don't lose information when you reassign the IP checksum. 
> 
> `htons` basically converts from the host byte orientation to the network byte orientation. (The host may be big endian and the network maybe using little endian)

---
```cpp
static inline void IP_ECN_clear(struct iphdr *iph)
{
	iph->tos &= ~INET_ECN_MASK;
}
```
This function clears the ECN codepoints in the IPv4 TOS.


Apart from the above discussed functions, `inet_ecn.h` defines multiple functions for encapsulating and decapsulating IPv4 and IPv6 headers. This is to do with _IP Tunnels_, I guess. `RFC 3168 Section 9.1.1` delves into ECN modifications that need to be made for it to be compatible with IP Tunnels. I will not delve further into this because I have no idea what this is.

---

## [tcp.h](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/include/net/tcp.h)

```cpp
struct tcphdr {
	__be16	source;
	__be16	dest;
	__be32	seq;
	__be32	ack_seq;
#if defined(__LITTLE_ENDIAN_BITFIELD)
	__u16	res1:4,
		doff:4,
		fin:1,
		syn:1,
		rst:1,
		psh:1,
		ack:1,
		urg:1,
		ece:1,
		cwr:1;
#elif defined(__BIG_ENDIAN_BITFIELD)
	__u16	doff:4,
		res1:4,
		cwr:1,
		ece:1,
		urg:1,
		ack:1,
		psh:1,
		rst:1,
		syn:1,
		fin:1;
#else
#error	"Adjust your <asm/byteorder.h> defines"
#endif	
	__be16	window;
	__sum16	check;
	__be16	urg_ptr;
};
```
The TCP header in all its glory. The bits in question are `ece` and `cwr`.

---

`tcp.h` is a header file that has basic definitions for the TCP module.  
```cpp
#define	TCP_ECN_OK		1
#define	TCP_ECN_QUEUE_CWR	2
#define	TCP_ECN_DEMAND_CWR	4
#define	TCP_ECN_SEEN		8
```
  
The `tcp_sock->ecn_flags` byte is an "ECN status byte". This byte is particularly used in [tcp_input.c](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/net/ipv4/tcp_input.c), line 244 onwards. 

* The first macro is utilised for checking if the ECE bit in the ecn_flags byte (defined in tcp.h) is set or not.
* The second macro is used to show that CWR has been set, i.e, the ECE bit has been acknowledged.
* The third macro is used to tell TCP that the sender has sent a CWR, reduced cwnd and as a result might have low cwnd values, thus wanting a faster ACK.
* The final macro is used to tell TCP that the packet is a retransmitted packet, i.e, it was seen.  

---

```cpp
#define TCPHDR_ECE 0x40
#define TCPHDR_CWR 0x80
#define TCPHDR_SYN_ECN	(TCPHDR_SYN | TCPHDR_ECE | TCPHDR_CWR)
```
The tcp_flags defined in tcp.h basically are the flag bits in bytes 13 and 14 of the TCP header. In the header bits 8 and 9 are CWR and ECE respectively, which is shown in the first two macros. These macros are used in [tcp_output.c](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/net/ipv4/tcp_output.c) from lines 308.  
The third macro takes care of the ECN middlebox problem defined in RFC 3168, section [6.1.1.1](https://tools.ietf.org/html/rfc3168#section-6.1.1.1). This macro has been used in line 2864 for tcp_output.c too.  

```cpp
static inline void tcp_ca_event(struct sock *sk, const enum tcp_ca_event event)
{
	const struct inet_connection_sock *icsk = inet_csk(sk);

	if (icsk->icsk_ca_ops->cwnd_event)
		icsk->icsk_ca_ops->cwnd_event(sk, event);
}

/* Events passed to congestion control interface */
enum tcp_ca_event {
	CA_EVENT_TX_START,	/* first transmit when no packets in flight */
	CA_EVENT_CWND_RESTART,	/* congestion window restart */
	CA_EVENT_COMPLETE_CWR,	/* end of congestion recovery */
	CA_EVENT_LOSS,		/* loss timeout */
	CA_EVENT_ECN_NO_CE,	/* ECT set, but not CE marked */
	CA_EVENT_ECN_IS_CE,	/* received CE marked IP packet */
};
```
This function defines various events that can occur during congestion control. These vents are passed to the above function.  

---

```cpp
/* Requires ECN/ECT set on all packets */
#define TCP_CONG_NEEDS_ECN	0x2

static inline bool tcp_ca_needs_ecn(const struct sock *sk)
{
	const struct inet_connection_sock *icsk = inet_csk(sk);

	return icsk->icsk_ca_ops->flags & TCP_CONG_NEEDS_ECN;
}
```
This macro is used to set ECT fields for packets by using the '&' operator.
It is used in:
* Line 1079 of tcp.h, where the socket has ECN capability and hence needs ECT to be set (shown above).
* Line 170 of tcp_cong.c to assign the congestion control.  

---

## [tcp_input.c](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/net/ipv4/tcp_input.c)

This is where all the reciever state machines are implemented. Linux uses multiple flags to indicate the next action that TCP needs to take.


```cpp
static void tcp_ecn_queue_cwr(struct tcp_sock *tp)
{
	if (tp->ecn_flags & TCP_ECN_OK)
		tp->ecn_flags |= TCP_ECN_QUEUE_CWR;
}
static void tcp_ecn_accept_cwr(struct sock *sk, const struct sk_buff *skb)
{
	if (tcp_hdr(skb)->cwr) {
		tcp_sk(sk)->ecn_flags &= ~TCP_ECN_DEMAND_CWR;

		/* If the sender is telling us it has entered CWR, then its
		 * cwnd may be very low (even just 1 packet), so we should ACK
		 * immediately.
		 */
		inet_csk(sk)->icsk_ack.pending |= ICSK_ACK_NOW;
	}
}

static void tcp_ecn_withdraw_cwr(struct tcp_sock *tp)
{
	tp->ecn_flags &= ~TCP_ECN_DEMAND_CWR;
}
```

`tcp_ecn_queue_cwr` adds the `TCP_ECN_QUEUE_CWR` to the tcp socket's `ecn_flags`. This indicates to the control engine that the next packet sent via this socket must have the CWR bit set in the tcp header.  

`tcp_ecn_accept_cwr` switches off the `TCP_ECN_DEMAND_CWR` flag. This indicates that to the control engine that the most recent `sk_buff` in the `rtx_queue` has the cwr flag set and the receiver should no longer demand a cwr.  

`tcp_ecn_withdraw_cwr` just does the first part of the previous function, without changing the ACK now flag or checking the `sk_buff` for an actual `cwr`. 

---

```cpp
static void __tcp_ecn_check_ce(struct sock *sk, const struct sk_buff *skb)
{
	struct tcp_sock *tp = tcp_sk(sk);

	switch (TCP_SKB_CB(skb)->ip_dsfield & INET_ECN_MASK) {
	case INET_ECN_NOT_ECT:
		/* Funny extension: if ECT is not set on a segment,
		 * and we already seen ECT on a previous segment,
		 * it is probably a retransmit.
		 */
		if (tp->ecn_flags & TCP_ECN_SEEN)
			tcp_enter_quickack_mode(sk, 2);
		break;
	case INET_ECN_CE:
		if (tcp_ca_needs_ecn(sk))
			tcp_ca_event(sk, CA_EVENT_ECN_IS_CE);

		if (!(tp->ecn_flags & TCP_ECN_DEMAND_CWR)) {
			/* Better not delay acks, sender can have a very low cwnd */
			tcp_enter_quickack_mode(sk, 2);
			tp->ecn_flags |= TCP_ECN_DEMAND_CWR;
		}
		tp->ecn_flags |= TCP_ECN_SEEN;
		break;
	default:
		if (tcp_ca_needs_ecn(sk))
			tcp_ca_event(sk, CA_EVENT_ECN_NO_CE);
		tp->ecn_flags |= TCP_ECN_SEEN;
		break;
	}
}

static void tcp_ecn_check_ce(struct sock *sk, const struct sk_buff *skb)
{
	if (tcp_sk(sk)->ecn_flags & TCP_ECN_OK)
		__tcp_ecn_check_ce(sk, skb);
}
```

The `__tcp_ecn_check_ce` checks whether the `sk_buff` in question has the CE flags set in its IP Header TOS. This function uses the `enum` that was defined back in `inet_ecn.h`. The first `INET_ECN_NOT_ECT` case considers whether the packet was a retransmit. `RFC 3168 Section 6.1.5` concretely states the reason why retransmitted packets should not have the ECT bits set.

The `INET_ECN_CE` case takes the actions that need to be taken if congestion was ecperienced. The `tcp_ca_event()`, that was defined in `tcp.h` is called. This registers that a congestion window event needs to occur. It then sets the `ecn_flags` to `TCP_ECN_SEEN` and ensures that `DEMAND_CWR` is activated. 

The last case is the default one where CE is not set. So it sets the state to NO_CE and ecn_flags to TCP_ECN_SEEN.

---

```cpp
static void tcp_ecn_rcv_synack(struct tcp_sock *tp, const struct tcphdr *th)
{
	if ((tp->ecn_flags & TCP_ECN_OK) && (!th->ece || th->cwr))
		tp->ecn_flags &= ~TCP_ECN_OK;
}

static void tcp_ecn_rcv_syn(struct tcp_sock *tp, const struct tcphdr *th)
{
	if ((tp->ecn_flags & TCP_ECN_OK) && (!th->ece || !th->cwr))
		tp->ecn_flags &= ~TCP_ECN_OK;
}

static bool tcp_ecn_rcv_ecn_echo(const struct tcp_sock *tp, const struct tcphdr *th)
{
	if (th->ece && !th->syn && (tp->ecn_flags & TCP_ECN_OK))
		return true;
	return false;
}
```

The above three functions takes care of the `ecn_flag` changes that need to be made in case a ECN enabled syn, synack or a normal ECE packet is received. The functions ensure that this is an ECN enabled socket before modifications.

---

## [tcp_output.c](https://github.com/gurupunskill/linux-ecn-plus-wait/blob/master/net/ipv4/tcp_output.c)

This is where all the sender state machines are implemented. Linux uses multiple flags to indicate the next action that TCP needs to take.

```cpp
/* Packet ECN state for a SYN-ACK */
static void tcp_ecn_send_synack(struct sock *sk, struct sk_buff *skb)
{
	const struct tcp_sock *tp = tcp_sk(sk);

	TCP_SKB_CB(skb)->tcp_flags &= ~TCPHDR_CWR;
	if (!(tp->ecn_flags & TCP_ECN_OK))
		TCP_SKB_CB(skb)->tcp_flags &= ~TCPHDR_ECE;
	else if (tcp_ca_needs_ecn(sk) ||
		 tcp_bpf_ca_needs_ecn(sk))
		INET_ECN_xmit(sk);
}
```
This function helps set the correct ECN state for a SYN-ACK packet. Some points that were learnt are:
* `sock` is a structure that is used to implement AF-INET sockets and `sk_buff` is a structure which conatins information for sockets queues(buffers).
* The CWR flag is set to 0.
* If the host does not support ECN then set the ECE flag as 0, this signifies a `non-setup ECN SYN-ACK`.
* Otherwise set it ECT codepoint in IP header as 10.  

---

```cpp
/* Packet ECN state for a SYN.  */
static void tcp_ecn_send_syn(struct sock *sk, struct sk_buff *skb)
{
	struct tcp_sock *tp = tcp_sk(sk);
	bool bpf_needs_ecn = tcp_bpf_ca_needs_ecn(sk);
	bool use_ecn = sock_net(sk)->ipv4.sysctl_tcp_ecn == 1 ||
		tcp_ca_needs_ecn(sk) || bpf_needs_ecn;

	if (!use_ecn) {
		const struct dst_entry *dst = __sk_dst_get(sk);

		if (dst && dst_feature(dst, RTAX_FEATURE_ECN))
			use_ecn = true;
	}

	tp->ecn_flags = 0;

	if (use_ecn) {
		TCP_SKB_CB(skb)->tcp_flags |= TCPHDR_ECE | TCPHDR_CWR;
		tp->ecn_flags = TCP_ECN_OK;
		if (tcp_ca_needs_ecn(sk) || bpf_needs_ecn)
			INET_ECN_xmit(sk);
	}
}
```
This function is called during tcp connection initialization, as sending a SYN packet is the first step to TCP connection establishment.  
* The `use_ecn` variable checks whether it is ECN compatible and then sets it to 1.
* If `use_ecn` is 1, then the ECE and CWR flags are set to one thus creating a ECN-setup SYN packet, after which the ECT codepoint is set to 10.

---

```cpp
static void tcp_ecn_clear_syn(struct sock *sk, struct sk_buff *skb)
{
	if (sock_net(sk)->ipv4.sysctl_tcp_ecn_fallback)
		/* tp->ecn_flags are cleared at a later point in time when
		 * SYN ACK is ultimatively being received.
		 */
		TCP_SKB_CB(skb)->tcp_flags &= ~(TCPHDR_ECE | TCPHDR_CWR);
}
```

This code is to take care of the middle boc issue also reffered to as `ECN fallback` mechanism where the ECE and CWR falgs are set to 0 making the ECN SYN packet a normal SYN packet now.

---

```cpp
tcp_ecn_make_synack(const struct request_sock *req, struct tcphdr *th)
{
	if (inet_rsk(req)->ecn_ok)
		th->ece = 1;
}
```
This function is used in the main `tcp_make_synack` function. This function is used  to set ECE flag in the header to 1 if the host is ECN capable which is seen by the ecn_ok flag.

---

```cpp
/* Set up ECN state for a packet on a ESTABLISHED socket that is about to
 * be sent.
 */
static void tcp_ecn_send(struct sock *sk, struct sk_buff *skb,
			 struct tcphdr *th, int tcp_header_len)
{
	struct tcp_sock *tp = tcp_sk(sk);

	if (tp->ecn_flags & TCP_ECN_OK) {
		/* Not-retransmitted data segment: set ECT and inject CWR. */
		if (skb->len != tcp_header_len &&
		    !before(TCP_SKB_CB(skb)->seq, tp->snd_nxt)) {
			INET_ECN_xmit(sk);
			if (tp->ecn_flags & TCP_ECN_QUEUE_CWR) {
				tp->ecn_flags &= ~TCP_ECN_QUEUE_CWR;
				th->cwr = 1;
				skb_shinfo(skb)->gso_type |= SKB_GSO_TCP_ECN;
			}
		} else if (!tcp_ca_needs_ecn(sk)) {
			/* ACK or retransmitted segment: clear ECT|CE */
			INET_ECN_dontxmit(sk);
		}
		if (tp->ecn_flags & TCP_ECN_DEMAND_CWR)
			th->ece = 1;
	}
}
```

This function sets up the ECN state for a packet that is about to be sent.
* If the flag says its a normal ECN, then set ECT code point and set CWR flag
* If it is a retransmitted packet, set ECT codepoint to `00`  


---