# Enabling SNMP on Keenetic

Official guide: https://support.keenetic.com/hero/kn-1012/en/51149-setting-up-snmp-server.html

Keenetic supports **SNMP v1/2c** via a dedicated, separately-installed component. The same procedure
applies to every model.

## 1. Install the SNMP component

Web UI → *System settings → OS update and component options* → find and add **SNMP** → apply
(the router reinstalls firmware with the component and reboots).

## 2. Enable and configure (CLI)

Open the router CLI (Web UI → *Management → Command line*, or SSH/Telnet) and run:

```
service snmp
snmp community <your-community>     # optional; default is "public"
snmp contact "<admin>"              # optional, -> sysContact
snmp location "<site>"              # optional, -> sysLocation
system configuration save
```

> Change the default community `public` to a private value whenever the router is reachable from the
> Internet.

## 3. Allow access

SNMP listens on **UDP/161**. Permit it from the Zabbix server/proxy:
- KeeneticOS firewall: add a rule allowing UDP/161 to the router on the relevant interface (e.g. a VPN
  tunnel or management segment). By default the router does not answer SNMP/ICMP to clients arriving
  over a WireGuard/VPN interface until you add such a rule.

## 4. Verify from the Zabbix host

```bash
snmpget  -v2c -c <community> <router-ip> 1.3.6.1.2.1.1.5.0    # sysName
snmpwalk -v2c -c <community> <router-ip> 1.3.6.1.2.1.31.1.1.1.1  # ifName list
```

A reply confirms reachability; then create the Zabbix host with an SNMP interface and link the
**Keenetic by SNMP** template.

## What you can monitor

Only standard MIBs are exposed: `SNMPv2-MIB` (system), `IF-MIB` (interfaces, incl. 64-bit counters),
`UCD-SNMP-MIB` (CPU jiffies, memory, load average), `HOST-RESOURCES-MIB` (uptime only). There are no
Keenetic enterprise OIDs — temperature, USB modems, Wi-Fi clients, WAN status and LTE signal are
**not** available over SNMP on any model. See [metrics.md](metrics.md).
