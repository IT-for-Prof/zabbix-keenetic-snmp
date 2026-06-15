# Metrics & OID reference

All items are SNMP polled (or computed from polled counters). Keenetic exposes only standard MIBs.

## System (SNMPv2-MIB)

| Item | Key | OID | Notes |
|---|---|---|---|
| System: uptime | `sysUpTime` | `1.3.6.1.2.1.1.3.0` | Timeticks → seconds (RTRIM `s`, ×0.01); units `uptime` |
| System: name | `sysName` | `1.3.6.1.2.1.1.5.0` | inventory NAME |
| System: description | `sysDescr` | `1.3.6.1.2.1.1.1.0` | inventory OS_FULL |
| System: location | `sysLocation` | `1.3.6.1.2.1.1.6.0` | |
| System: contact | `sysContact` | `1.3.6.1.2.1.1.4.0` | |
| System: services | `sysServices` | `1.3.6.1.2.1.1.7.0` | |

## CPU (UCD-SNMP-MIB)

Keenetic does **not** expose CPU-percentage OIDs (`...2021.11.9/10/11`). Utilization is computed
from the raw jiffy counters with a `CHANGE_PER_SECOND` step on each, then a CALCULATED item.

| Item | Key | OID |
|---|---|---|
| CPU: raw user | `cpu.raw.user` | `1.3.6.1.4.1.2021.11.50.0` |
| CPU: raw nice | `cpu.raw.nice` | `1.3.6.1.4.1.2021.11.51.0` |
| CPU: raw system | `cpu.raw.system` | `1.3.6.1.4.1.2021.11.52.0` |
| CPU: raw idle | `cpu.raw.idle` | `1.3.6.1.4.1.2021.11.53.0` |
| **CPU: utilization** | `cpu.util` | calculated: `100*(user+nice+system)/(user+nice+system+idle)` |

## Memory (UCD-SNMP-MIB)

| Item | Key | OID |
|---|---|---|
| Memory: total | `mem.total` | `1.3.6.1.4.1.2021.4.5.0` (×1024 → bytes) |
| Memory: available | `mem.avail` | `1.3.6.1.4.1.2021.4.6.0` |
| Memory: buffers | `mem.buffer` | `1.3.6.1.4.1.2021.4.14.0` |
| Memory: cached | `mem.cached` | `1.3.6.1.4.1.2021.4.15.0` |
| **Memory: utilization** | `mem.util` | calculated: `100*(total-avail-buffer-cached)/total` |

## Load average (UCD-SNMP-MIB)

`1.3.6.1.4.1.2021.10.1.3.{1,2,3}` = Load-1 / Load-5 / Load-15 min (these are load averages, **not**
per-core values). Keys `la.load.1` / `la.load.5` / `la.load.15`.

## Interfaces — LLD (IF-MIB)

Discovery key `net.if.discovery`, OID:
`discovery[{#IFNAME},...31.1.1.1.1,{#IFADMINSTATUS},...2.2.1.7,{#IFOPERSTATUS},...2.2.1.8,{#IFTYPE},...2.2.1.3]`

Lost interfaces are disabled after 1 day and deleted after 30 days
(`enabled_lifetime` / `lifetime`).

Per discovered interface (indexed by `{#SNMPINDEX}`):

| Item | Key | OID column | Processing |
|---|---|---|---|
| Bits received | `net.if.in[]` | `31.1.1.1.6` (ifHCInOctets, 64-bit) | Δ/s ×8 → bps |
| Bits sent | `net.if.out[]` | `31.1.1.1.10` (ifHCOutOctets) | Δ/s ×8 → bps |
| Operational status | `net.if.status[]` | `2.2.1.8` | valuemap ifOperStatus |
| Administrative status | `net.if.adminstatus[]` | `2.2.1.7` | valuemap ifAdminStatus |
| Inbound errors | `net.if.in.errors[]` | `2.2.1.14` | Δ/s → eps |
| Outbound errors | `net.if.out.errors[]` | `2.2.1.20` | Δ/s → eps |
| Inbound unicast packets | `net.if.in.ucast.pkts[]` | `31.1.1.1.7` (ifHCInUcastPkts) | Δ/s → pps |
| Outbound unicast packets | `net.if.out.ucast.pkts[]` | `31.1.1.1.11` (ifHCOutUcastPkts) | Δ/s → pps |
| Inbound error ratio | `net.if.in.error.ratio[]` | calculated | `errors/(errors+ucast)` → % |
| Outbound error ratio | `net.if.out.error.ratio[]` | calculated | `errors/(errors+ucast)` → % |
| Inbound discards | `net.if.in.discards[]` | `2.2.1.13` | Δ/s → pps |
| Outbound discards | `net.if.out.discards[]` | `2.2.1.19` | Δ/s → pps |
| MAC address | `net.if.mac[]` | `2.2.1.6` | text |

`ifName` gives clean names on Keenetic: `ISP`, `Home`, `Guest`, `Wireguard0`, `AccessPoint`,
`AccessPoint_5G`, etc. `ifSpeed`/`ifHighSpeed` return 0 on Keenetic, so percent-of-bandwidth
triggers are intentionally not included.

## Not implemented by Keenetic firmware

`HOST-RESOURCES-MIB` `hrStorageTable`/`hrProcessorTable`, UCD `dskTable` (`...2021.9`),
UCD CPU percentage OIDs, and any vendor/enterprise OID (temperature, USB, Wi-Fi clients, WAN/LTE).
These return `No Such Object` and are deliberately absent from the template.
