# Macros reference

All thresholds and discovery filters are macros — tune them on the host (override) or template
(default) without editing items/triggers.

## Connection

| Macro | Default | Notes |
|---|---|---|
| `{$SNMP_COMMUNITY}` | `public` | SNMP v1/2c read community. The host's SNMP interface references this macro; override per host. |

## Thresholds

| Macro | Default | Used by |
|---|---|---|
| `{$KEENETIC.CPU.UTIL.MAX}` | `90` | `avg(cpu.util,5m) > X` (Average) |
| `{$KEENETIC.MEM.UTIL.MAX}` | `90` | `min(mem.util,5m) > X` (Average) |
| `{$KEENETIC.LOAD.MAX}` | `4` | `avg(la.load.5,10m) > X` (Warning) |
| `{$KEENETIC.IF.ERRORS.RATIO.WARN}` | `1` | per-interface `min(error.ratio,5m) > X` % of unicast traffic (Warning); override one port with `{$KEENETIC.IF.ERRORS.RATIO.WARN:"ifName"}` |
| `{$KEENETIC.IF.ERRORS.CONTROL}` | `1` | error-ratio alerting master switch; mute one port with `{$KEENETIC.IF.ERRORS.CONTROL:"ifName"}=0` |
| `{$KEENETIC.IF.ERRORS.CONTROL:regex:"^(WifiMaster\|AccessPoint\|WiFi\|Wlan)"}` | `0` | mutes Wi-Fi radios (ifInErrors there is RF/CRC noise, not link health); data still graphed |

`{$KEENETIC.LOAD.MAX}` default of 4 suits ~2-core SoCs (load > 2× cores = saturated); adjust for the
model's core count.

## Interface discovery (LLD filter)

The discovery rule filters with an AND of these macros (official Zabbix `{$NET.IF.*}` convention):

| Macro | Default | Effect |
|---|---|---|
| `{$NET.IF.IFNAME.MATCHES}` | `.*` | Discover interfaces whose `ifName` matches this regex |
| `{$NET.IF.IFNAME.NOT_MATCHES}` | `Loopback` | Exclude interfaces whose `ifName` matches |
| `{$NET.IF.IFADMINSTATUS.NOT_MATCHES}` | `^2$` | Exclude admin-down (2). Set to e.g. `^$` to also discover disabled interfaces |
| `{$NET.IF.IFOPERSTATUS.NOT_MATCHES}` | `^6$` | Exclude notPresent (6) |

Examples:
- Hide guest Wi-Fi APs and VLAN subinterfaces:
  `{$NET.IF.IFNAME.NOT_MATCHES}` = `Loopback|Guest|AccessPoint|Vlan`
- Only the WAN and tunnel:
  `{$NET.IF.IFNAME.MATCHES}` = `^(ISP|Wireguard0)$`

## Per-interface link-down control

| Macro | Default | Effect |
|---|---|---|
| `{$IFCONTROL}` | `1` | Master switch for the link-down trigger prototype |
| `{$IFCONTROL:"<ifName>"}` | (inherits `1`) | Context override — set `=0` to mute link-down on one interface |

The link-down trigger is gated by `{$IFCONTROL:"{#IFNAME}"}=1` and fires only on an up→down
transition. To stop alerting on, say, LAN port `1`:
set host macro `{$IFCONTROL:"1"}` = `0`.
