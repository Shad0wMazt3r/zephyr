# Zephyr slice: bt-le-host

Sliced from zephyrproject-rtos/zephyr @ 51a759b5ccba11d742bc6ca0f301dbf2eab6ef80 for focused security review.

Bluetooth LE host stack: HCI core, L2CAP, ATT, GATT, SMP, connection handling, ISO, advertising/scanning. Classic BR/EDR excluded.

## Review focus (attacker-reachable code)
- subsys/bluetooth/host/addr_internal.h
- subsys/bluetooth/host/addr.c
- subsys/bluetooth/host/adv.c
- subsys/bluetooth/host/adv.h
- subsys/bluetooth/host/aes_ccm.c
- subsys/bluetooth/host/att_internal.h
- subsys/bluetooth/host/att.c
- subsys/bluetooth/host/buf_view.h
- subsys/bluetooth/host/buf.c
- subsys/bluetooth/host/CMakeLists.txt
- subsys/bluetooth/host/conn_internal.h
- subsys/bluetooth/host/conn.c
- subsys/bluetooth/host/crypto_psa.c
- subsys/bluetooth/host/crypto.h
- subsys/bluetooth/host/cs.c
- subsys/bluetooth/host/data.c
- subsys/bluetooth/host/direction_internal.h
- subsys/bluetooth/host/direction.c
- subsys/bluetooth/host/ecc.c
- subsys/bluetooth/host/ecc.h
- subsys/bluetooth/host/gatt_gap_svc_validate.c
- subsys/bluetooth/host/gatt_gap_svc_validate.h
- subsys/bluetooth/host/gatt_internal.h
- subsys/bluetooth/host/gatt.c
- subsys/bluetooth/host/hci_common.c
- subsys/bluetooth/host/hci_core.c
- subsys/bluetooth/host/hci_core.h
- subsys/bluetooth/host/hci_raw_internal.h
- subsys/bluetooth/host/hci_raw.c
- subsys/bluetooth/host/id.c
- subsys/bluetooth/host/id.h
- subsys/bluetooth/host/iso_internal.h
- subsys/bluetooth/host/iso.c
- subsys/bluetooth/host/Kconfig
- subsys/bluetooth/host/Kconfig.gatt
- subsys/bluetooth/host/Kconfig.l2cap
- subsys/bluetooth/host/keys.c
- subsys/bluetooth/host/keys.h
- subsys/bluetooth/host/l2cap_internal.h
- subsys/bluetooth/host/l2cap.c
- subsys/bluetooth/host/monitor_buffer.h
- subsys/bluetooth/host/monitor.c
- subsys/bluetooth/host/monitor.h
- subsys/bluetooth/host/scan.c
- subsys/bluetooth/host/scan.h
- subsys/bluetooth/host/settings.c
- subsys/bluetooth/host/settings.h
- subsys/bluetooth/host/smp_null.c
- subsys/bluetooth/host/smp.c
- subsys/bluetooth/host/smp.h
- subsys/bluetooth/host/uuid.c

## Context only (headers/helpers; consult as needed to understand the focus code)
- include/zephyr/bluetooth
- subsys/bluetooth/common
- lib/net_buf
- include/zephyr/net_buf.h

Threat model: remote or over-the-air attacker sending crafted input to a device running Zephyr.
