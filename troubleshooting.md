# Troubleshooting

This document records the main problems encountered while building the Pi-hole and Unbound homelab setup and how each issue was resolved.

## Wrong network connection

The Raspberry Pi was initially plugged into the ISP gateway instead of the TP-Link router. That caused the Pi to sit on the wrong physical network, which prevented it from reliably reaching the TP-Link router at `192.168.0.1` and made later DNS testing confusing.[file:317][file:318]

### Symptoms

- `ping 192.168.0.1` returned `Destination Host Unreachable` from `192.168.0.2`.[file:317][file:318]
- The Pi showed an address on `eth0`, but connectivity tests to the expected router still failed.[file:317]

### Fix

The Ethernet cable was moved from the ISP gateway to a LAN port on the TP-Link router. After that change, basic LAN connectivity started behaving correctly and the DNS tests became meaningful.[file:319]

## Unbound trust anchor failure

Unbound repeatedly failed to start because its configuration referenced `auto-trust-anchor-file: "/var/lib/unbound/root.key"`, but the `root.key` file did not exist. The system also lacked a working `unbound-anchor` command, so the missing file could not be regenerated the usual way.[file:282][file:283][file:320]

### Symptoms

- `sudo unbound-checkconf` reported that `/var/lib/unbound/root.key` did not exist.[file:324]
- `systemctl` and `journalctl` logs showed Unbound failing during validator initialization because of the trust anchor configuration.[file:320]
- `dig @127.0.0.1 -p 5335 google.com` returned `connection refused` because Unbound was not listening on that port.[file:319]

### Fix

The broken DNSSEC trust-anchor approach was abandoned in favor of a simpler Unbound configuration that does not depend on `root.key`. This kept the recursive resolver functional for the project while avoiding a dependency that was not present on the system.[file:329][file:330]

## Duplicate configuration loading

After replacing the Unbound configuration, Unbound still failed once because the main config file continued to load additional files through `include-toplevel: "/etc/unbound/unbound.conf.d/*.conf"`. That caused duplicate settings such as `interface: 127.0.0.1`, which produced a bind error.[file:330][file:331]

### Symptoms

- `sudo unbound-checkconf` reported `interface: 127.0.0.1 present twice, cannot bind same ports twice`.[file:330]
- The main config still contained the `include-toplevel` directive that pulled in other `.conf` files.[file:331]

### Fix

The solution was to stop loading the extra `.d` files and keep a single clean `unbound.conf` with only the settings needed for the project. That removed the duplicate interface definition and allowed the service to validate cleanly.[file:331]

## Final working state

The final working design uses the TP-Link router as the DHCP server and points LAN clients to Pi-hole for DNS. The TP-Link DHCP page shows `Primary DNS` set to `192.168.0.2`, which directs clients to the Raspberry Pi running Pi-hole.[file:271]

Unbound was then configured locally on the Pi to listen on `127.0.0.1:5335` with a minimal resolver configuration, avoiding the broken trust-anchor path.[file:329][file:331]

### Validation steps

Use these commands to validate the final setup:

```bash
sudo unbound-checkconf
```

```bash
dig @127.0.0.1 -p 5335 google.com
```

```bash
dig google.com
```

The first command checks that Unbound's configuration is valid. The second confirms that Unbound is responding locally on port `5335`, and the third verifies that the broader DNS path used by the system is working as expected.[web:191][web:280]
