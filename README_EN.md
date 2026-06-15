# Zabbix Keenetic SNMP

> Universal Zabbix 7.0 template for monitoring Keenetic routers via SNMP.

One template for **all Keenetic models** with the SNMP component installed (KeeneticOS 2.06+).
The interface LLD adapts to each model's port/interface count. No scripts — native SNMP polling only.

[Русская версия → README.md](README.md)

**Author:** Konstantin Tyutyunnik / Константин Тютюнник · [itforprof.com](https://itforprof.com) · MIT

## What it collects

| Group | Metrics |
|---|---|
| **System** | uptime, name, OS description, location, contact, services |
| **CPU** | utilization % (computed from UCD `ssCpuRaw` counters) |
| **Memory** | total / available / buffers / cached + utilization % |
| **Load** | load average 1 / 5 / 15 min |
| **Interfaces (LLD)** | traffic in/out (64-bit), oper/admin status, in/out errors, in/out discards, MAC |

**Graphs:** CPU, memory, load average (static) + per-interface traffic and errors/discards (prototypes).

### Not available on Keenetic via SNMP (any model)
The firmware exposes only standard MIBs (`SNMPv2-MIB`, `IF-MIB`, `UCD-SNMP-MIB`, `HOST-RESOURCES` uptime).
**Unavailable:** temperature, USB modems, Wi-Fi clients, WAN status, LTE/3G signal,
`hrStorage`/`hrProcessor`, CPU-percentage OIDs, `ifSpeed`/`ifHighSpeed`.

## Quick start

1. **On the router:** *System settings → OS update and component options* → install the **SNMP** component, then:
   ```
   service snmp
   system configuration save
   ```
   Default community is `public` (change it in production).
2. **Network:** allow UDP/161 to the router from the Zabbix server/proxy.
3. **In Zabbix:** *Data collection → Templates → Import* → `template/keenetic-snmp.yaml`.
4. Create a host with an **SNMP interface** (router IP, port 161) and link the **Keenetic by SNMP** template.
5. Community is driven by `{$SNMP_COMMUNITY}` (default `public`) or set directly on the host's SNMP interface.

The template links the stock **ICMP Ping** template (`fping` required on the server) — ICMP is the
root condition of the dependency chain.

## Macros

| Macro | Default | Purpose |
|---|---|---|
| `{$SNMP_COMMUNITY}` | `public` | SNMP v1/2c read community |
| `{$KEENETIC.CPU.UTIL.MAX}` | `90` | CPU utilization threshold, % |
| `{$KEENETIC.MEM.UTIL.MAX}` | `90` | Memory utilization threshold, % |
| `{$KEENETIC.LOAD.MAX}` | `4` | Load average (5m) threshold |
| `{$KEENETIC.IF.ERRORS.RATIO.WARN}` | `1` | Interface error-ratio threshold, % of unicast traffic |
| `{$KEENETIC.IF.ERRORS.CONTROL}` | `1` | Error-ratio alerting switch; mute one port with `{$KEENETIC.IF.ERRORS.CONTROL:"ifName"}=0` |
| `{$KEENETIC.IF.ERRORS.CONTROL:regex:"^(WifiMaster\|AccessPoint\|WiFi\|Wlan)"}` | `0` | Mutes Wi-Fi radios (ifInErrors there is RF noise, not link health) |
| `{$IFCONTROL}` | `1` | Global link-down alerting switch |
| `{$IFCONTROL:"ifName"}` | — | Mute link-down on one interface (`=0`) |
| `{$NET.IF.IFNAME.MATCHES}` | `.*` | LLD: which interfaces to discover (ifName regex) |
| `{$NET.IF.IFNAME.NOT_MATCHES}` | `Loopback` | LLD: which to exclude |
| `{$NET.IF.IFADMINSTATUS.NOT_MATCHES}` | `^2$` | LLD: exclude admin-down (relax to see disabled too) |
| `{$NET.IF.IFOPERSTATUS.NOT_MATCHES}` | `^6$` | LLD: exclude notPresent |

## Triggers & noise control

Dependencies form a chain so a full outage pages **once**:

```
ICMP unavailable (High)
  └── Keenetic: no SNMP data / nodata 10m (Warning)
        ├── high CPU >90% (Average)
        ├── high memory >90% (Average)
        ├── high load >4 (Warning)
        └── per-interface: link down · high in/out error ratio (Warning)
device restarted (Info, uptime<10m)  — independent
```

**Link-down** fires only on an **up→down** transition (real link loss) and stays until recovery
(`recovery_expression`). Never-connected ports (always down) never alert — no per-interface allowlist
needed. Mute a specific interface with `{$IFCONTROL:"ifName"}=0`.

**Interface errors** alert on the **error ratio** (errors as a % of unicast traffic), not absolute
counts — self-scaling across link speeds. Threshold `{$KEENETIC.IF.ERRORS.RATIO.WARN}` (1%). Wi-Fi
radios are muted by default (`{$KEENETIC.IF.ERRORS.CONTROL:regex:...}=0`) because `ifInErrors` on a
radio reflects RF/CRC noise of the whole channel, not link health; their data is still graphed. Mute
or unmute any interface with `{$KEENETIC.IF.ERRORS.CONTROL:"ifName"}=0`/`=1`.

## Compatibility

- **Zabbix:** 7.0
- **Keenetic:** any model on KeeneticOS 2.06+ with the SNMP component (KN-1010/1011/1012, Giga, Ultra, Sprinter, …)
- **SNMP:** v1 / v2c

## Links

- Keenetic SNMP setup: https://support.keenetic.com/hero/kn-1012/en/51149-setting-up-snmp-server.html
- Keenetic MIB archive: https://files.docs.keenetic.net/UserGuide/Reference%20information/MIBs.zip
- More: [docs/metrics.md](docs/metrics.md) · [docs/macros.md](docs/macros.md) · [docs/snmp-setup.md](docs/snmp-setup.md)

## License

MIT © 2026 Konstantin Tyutyunnik / Константин Тютюнник ([itforprof.com](https://itforprof.com))
