# Zephyr slice: mgmt

Sliced from zephyrproject-rtos/zephyr @ 51a759b5ccba11d742bc6ca0f301dbf2eab6ef80 for focused security review.

Device management: mcumgr/SMP (image, fs, shell, OS groups; BT/UDP/serial transports), OSDP, EC host commands, hawkBit/UpdateHub/HTTP FOTA clients.

## Review focus (attacker-reachable code)
- subsys/mgmt/mcumgr
- subsys/mgmt/osdp
- subsys/mgmt/ec_host_cmd
- subsys/mgmt/hawkbit
- subsys/mgmt/updatehub
- subsys/mgmt/fota_http

## Context only (headers/helpers; consult as needed to understand the focus code)
- include/zephyr/mgmt
- lib/net_buf
- include/zephyr/net_buf.h

Threat model: remote or over-the-air attacker sending crafted input to a device running Zephyr.
