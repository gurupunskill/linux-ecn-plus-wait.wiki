# ECN Implementation in Linux

This document will detail every (as many as possible) structure, variable and function used with respect to ECN. This document would serve as a useful reference during our ECN+ Implementation.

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
'tcp.h' is a header file that has basic definitions for the TCP module.  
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
* Line 1079 of tcp.h, where the socket has ECN capapbility and hence needs ECT to be set (shown above).
* Line 170 of tcp_cong.c to assign the congestion control.  

```cpp
static inline bool tcp_bpf_ca_needs_ecn(struct sock *sk)
{
	return (tcp_call_bpf(sk, BPF_SOCK_OPS_NEEDS_ECN, 0, NULL) == 1);
}
```
Didn't understand this code at all. Need help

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

---


