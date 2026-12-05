# Zephyr slice: net-core

Sliced from zephyrproject-rtos/zephyr @ 51a759b5ccba11d742bc6ca0f301dbf2eab6ef80 for focused security review.

Core IP stack: IPv4/IPv6, TCP, UDP, ICMP, fragmentation/reassembly, 6LoWPAN, net_pkt handling.

## Review focus (attacker-reachable code)
- subsys/net/ip

## Context only (headers/helpers; consult as needed to understand the focus code)
- include/zephyr/net
- lib/net_buf
- include/zephyr/net_buf.h

Threat model: remote or over-the-air attacker sending crafted input to a device running Zephyr.
