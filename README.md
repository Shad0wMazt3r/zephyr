# Zephyr slice: net-new-proto

Sliced from zephyrproject-rtos/zephyr @ 51a759b5ccba11d742bc6ca0f301dbf2eab6ef80 for focused security review.

QUIC, SSH and WireGuard implementations (recent additions).

## Review focus (attacker-reachable code)
- subsys/net/lib/quic
- subsys/net/lib/ssh
- subsys/net/lib/wireguard

## Context only (headers/helpers; consult as needed to understand the focus code)
- include/zephyr/net
- lib/net_buf
- include/zephyr/net_buf.h

Threat model: remote or over-the-air attacker sending crafted input to a device running Zephyr.
