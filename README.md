# Zephyr slice: net-services

Sliced from zephyrproject-rtos/zephyr @ 51a759b5ccba11d742bc6ca0f301dbf2eab6ef80 for focused security review.

Network service clients/servers that parse peer responses: DNS/mDNS/LLMNR, DHCPv4/v6, MQTT, MQTT-SN, CoAP.

## Review focus (attacker-reachable code)
- subsys/net/lib/dns
- subsys/net/lib/dhcpv4
- subsys/net/lib/dhcpv6
- subsys/net/lib/mqtt
- subsys/net/lib/mqtt_sn
- subsys/net/lib/coap

## Context only (headers/helpers; consult as needed to understand the focus code)
- include/zephyr/net
- lib/net_buf
- include/zephyr/net_buf.h

Threat model: remote or over-the-air attacker sending crafted input to a device running Zephyr.
