I'm just going to list out our changes in one place so we can refer to it later

## Init 
The following changes were necessary to make ECN+ _accessible_. This is not based on any RFC. We needed to refer how ECN was implemented and make necessary changes to allow 

1. Added sysctl fields in `net/netns/ipv4.h`
```cpp
	// Adding flags for ECN+ and ECN+/Wait
 	int sysctl_tcp_ecn_plus;
	int sysctl_tcp_ecn_plus_wait;
```

2. Initialise these fields. Initialised them to the default value set for `systcl_tcp_ecn` in `net/ipv4/tcp_ipv4.c`.
```c
	net->ipv4.sysctl_tcp_ecn = 2;
	net->ipv4.sysctl_tcp_ecn_fallback = 1;

	// Initialisers for ecn_plus and ecn_plus wait flags
	net->ipv4.sysctl_tcp_ecn_plus = 2;
	net->ipv4.sysctl_tcp_ecn_plus_wait = 2;
```

3. Added these fields to the sysctl array so that the user can access it via proc/sys.
```c
	static struct ctl_table ipv4_net_table[] = {
	.
	.
	{
		.procname	= "tcp_ecn_plus_wait",
		.data		= &init_net.ipv4.sysctl_tcp_ecn_plus_wait,
		.maxlen		= sizeof(int),
		.mode		= 0644,
		.proc_handler	= proc_dointvec
	},
	{
		.procname	= "tcp_ecn_plus",
		.data		= &init_net.ipv4.sysctl_tcp_ecn_plus,
		.maxlen		= sizeof(int),
		.mode		= 0644,
		.proc_handler	= proc_dointvec
	},
	.
	.
};
```

4. We need to add fields to detect whether ECN+ or ECN+/Wait is "activated". The `tcp_sock` has a `ecn_flags` field that it uses to keep track of the current ECN state. `tcp_output.c` and `tcp_input.c` refer these states to know what action to take.
```c
#define	TCP_ECN_OK		1
#define	TCP_ECN_QUEUE_CWR	2
#define	TCP_ECN_DEMAND_CWR	4
#define	TCP_ECN_SEEN		8
// These flags are used in tcp_sock->ecn_flags
// which is a 8 bit field. Adding two more flags
// for ECN+ and ECN+/WAIT is alright.
#define TCP_ECN_PLUS_OK		16
#define TCP_ECN_PLUS_WAIT_OK	32
```

## `tcp_output.c`
1. We need to check whether the sysctl flags were activated. If they're activated, we need to activate corresponding flags in `tcp_sock`. All this happens before you send a syn packet for a connection.
```c
/* Packet ECN state for a SYN.  */
static void tcp_ecn_send_syn(struct sock *sk, struct sk_buff *skb)
{
	struct tcp_sock *tp = tcp_sk(sk);
	bool bpf_needs_ecn = tcp_bpf_ca_needs_ecn(sk);
	bool use_ecn = sock_net(sk)->ipv4.sysctl_tcp_ecn == 1 ||
		tcp_ca_needs_ecn(sk) || bpf_needs_ecn;
	
	// Added control code for ecn plus
	bool use_ecn_plus = sock_net(sk)->ipv4.sysctl_tcp_ecn_plus == 1;
	bool use_ecn_plus_wait = 
		sock_net(sk)->ipv4.sysctl_tcp_ecn_plus_wait == 1;

	if (!(use_ecn || use_ecn_plus || use_ecn_plus_wait)) {
		const struct dst_entry *dst = __sk_dst_get(sk);

		if (dst && dst_feature(dst, RTAX_FEATURE_ECN))
			use_ecn = true;
	}

	tp->ecn_flags = 0;

	if (use_ecn || use_ecn_plus || use_ecn_plus_wait) {
		TCP_SKB_CB(skb)->tcp_flags |= TCPHDR_ECE | TCPHDR_CWR;
		tp->ecn_flags = TCP_ECN_OK;

		if(use_ecn_plus) 
			tp->ecn_flags |= TCP_ECN_PLUS_OK;
		if(use_ecn_plus_wait) {
			tp->ecn_flags |= TCP_ECN_PLUS_OK;
			tp->ecn_flags |= TCP_ECN_PLUS_WAIT_OK;
		}

		if (tcp_ca_needs_ecn(sk) || bpf_needs_ecn)
			INET_ECN_xmit(sk);
	}
}
```

2. Check if ECN+ or ECN+/Wait flags are activated in ecn_flags. If so, send SYNACK with ECT codepoint in the IP set.

```c
/* Packet ECN state for a SYN-ACK */
static void tcp_ecn_send_synack(struct sock *sk, struct sk_buff *skb)
{
	const struct tcp_sock *tp = tcp_sk(sk);

	TCP_SKB_CB(skb)->tcp_flags &= ~TCPHDR_CWR;
	if (!(tp->ecn_flags & TCP_ECN_OK))
		TCP_SKB_CB(skb)->tcp_flags &= ~TCPHDR_ECE;
	else if ((tp->ecn_flags & TCP_ECN_PLUS_OK) || tcp_ca_needs_ecn(sk)
		|| tcp_bpf_ca_needs_ecn(sk))
		INET_ECN_xmit(sk);
}
```

