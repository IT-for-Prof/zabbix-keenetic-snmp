# Zabbix Keenetic SNMP

> Универсальный шаблон Zabbix 7.0 для мониторинга роутеров Keenetic по SNMP.

Один шаблон на **все модели Keenetic** с установленным компонентом SNMP (KeeneticOS 2.06+).
LLD сам подстраивается под число портов/интерфейсов конкретной модели. Скрипты не нужны —
только нативный SNMP-опрос.

[English version → README_EN.md](README_EN.md)

**Автор:** Konstantin Tyutyunnik / Константин Тютюнник · [itforprof.com](https://itforprof.com) · MIT

## Что собирается

| Раздел | Метрики |
|---|---|
| **Система** | uptime, имя, описание ОС, расположение, контакты, сервисы |
| **CPU** | загрузка, % (вычисляется из счётчиков UCD `ssCpuRaw`) |
| **Память** | total / available / buffers / cached + утилизация, % |
| **Нагрузка** | load average 1 / 5 / 15 мин |
| **Интерфейсы (LLD)** | трафик in/out (64-бит), oper/admin-статус, in/out ошибки, in/out discards, MAC |

**Графики:** CPU, память, load average (статические) + на каждый интерфейс — трафик и ошибки/discards (прототипы).

### Чего у Keenetic нет по SNMP (ни на одной модели)
Прошивка отдаёт только стандартные MIB (`SNMPv2-MIB`, `IF-MIB`, `UCD-SNMP-MIB`, `HOST-RESOURCES` uptime).
**Недоступно:** температура, USB-модемы, клиенты Wi-Fi, статус WAN, сигнал LTE/3G,
`hrStorage`/`hrProcessor`, OID-ы CPU в процентах, `ifSpeed`/`ifHighSpeed`.

## Быстрый старт

1. **На роутере:** *Параметры системы → Обновления и компоненты* → установить компонент **SNMP**.
   Затем в командной строке роутера:
   ```
   service snmp
   system configuration save
   ```
   Community по умолчанию — `public` (смените на проде).
2. **Сеть:** разрешить UDP/161 к роутеру с Zabbix-сервера/прокси.
3. **В Zabbix:** *Data collection → Templates → Import* → `template/keenetic-snmp.yaml`.
4. Создать хост с **SNMP-интерфейсом** (IP роутера, порт 161), привязать шаблон **Keenetic by SNMP**.
5. Community задаётся макросом `{$SNMP_COMMUNITY}` (по умолчанию `public`) либо прямо в SNMP-интерфейсе хоста.

Шаблон линкуется со стоковым **ICMP Ping** (нужен `fping` на сервере) — пинг используется как
корневое условие зависимостей.

## Макросы

| Макрос | По умолч. | Назначение |
|---|---|---|
| `{$SNMP_COMMUNITY}` | `public` | SNMP v1/2c read community |
| `{$KEENETIC.CPU.UTIL.MAX}` | `90` | Порог загрузки CPU, % |
| `{$KEENETIC.MEM.UTIL.MAX}` | `90` | Порог утилизации памяти, % |
| `{$KEENETIC.LOAD.MAX}` | `4` | Порог load average (5 мин) |
| `{$KEENETIC.IF.ERRORS.RATIO.WARN}` | `1` | Порог доли ошибок интерфейса, % от unicast-трафика |
| `{$KEENETIC.IF.ERRORS.CONTROL}` | `1` | Выключатель алерта по ошибкам; заглушить порт: `{$KEENETIC.IF.ERRORS.CONTROL:"ifName"}=0` |
| `{$KEENETIC.IF.ERRORS.CONTROL:regex:"^(WifiMaster\|AccessPoint\|WiFi\|Wlan)"}` | `0` | Глушит Wi-Fi радио (ifInErrors там — шум эфира, не здоровье линка) |
| `{$IFCONTROL}` | `1` | Глобальный выключатель алерта link-down |
| `{$IFCONTROL:"ifName"}` | — | Точечно заглушить link-down на одном интерфейсе (`=0`) |
| `{$NET.IF.IFNAME.MATCHES}` | `.*` | LLD: какие интерфейсы обнаруживать (regex по ifName) |
| `{$NET.IF.IFNAME.NOT_MATCHES}` | `Loopback` | LLD: какие исключать |
| `{$NET.IF.IFADMINSTATUS.NOT_MATCHES}` | `^2$` | LLD: исключить admin-down (смягчите, чтобы видеть и выключенные) |
| `{$NET.IF.IFOPERSTATUS.NOT_MATCHES}` | `^6$` | LLD: исключить notPresent |

## Триггеры и подавление шума

Зависимости выстроены в цепочку, чтобы при полном отказе пришёл **один** алерт:

```
ICMP unavailable (High)
  └── Keenetic: no SNMP data / nodata 10m (Warning)
        ├── high CPU >90% (Average)
        ├── high memory >90% (Average)
        ├── high load >4 (Warning)
        └── per-interface: link down · high in/out error ratio (Warning)
device restarted (Info, uptime<10m)  — независимо
```

**Link-down** срабатывает только на переход **up→down** (реальная потеря линка) и держится до
восстановления (`recovery_expression`). Пустые порты без кабеля (всегда down) не алертят —
ручной список интерфейсов не нужен. Точечно выключается через `{$IFCONTROL:"ifName"}=0`.

**Ошибки интерфейсов** алертятся по **доле ошибок** (errors в % от unicast-трафика), а не по
абсолюту — метрика самомасштабируется под скорость линка. Порог `{$KEENETIC.IF.ERRORS.RATIO.WARN}`
(1%). Wi-Fi радио заглушены по умолчанию (`{$KEENETIC.IF.ERRORS.CONTROL:regex:...}=0`), т.к.
`ifInErrors` на радио отражает шум эфира (CRC), а не здоровье линка; данные при этом остаются на
графиках. Точечно вкл/выкл: `{$KEENETIC.IF.ERRORS.CONTROL:"ifName"}=0`/`=1`.

## Совместимость

- **Zabbix:** 7.0
- **Keenetic:** любая модель с KeeneticOS 2.06+ и компонентом SNMP (KN-1010/1011/1012, Giga, Ultra, Sprinter и т.д.)
- **SNMP:** v1 / v2c

## Ссылки

- Настройка SNMP на Keenetic: https://support.keenetic.com/hero/kn-1012/en/51149-setting-up-snmp-server.html
- MIB-архив Keenetic: https://files.docs.keenetic.net/UserGuide/Reference%20information/MIBs.zip
- Подробнее: [docs/metrics.md](docs/metrics.md) · [docs/macros.md](docs/macros.md) · [docs/snmp-setup.md](docs/snmp-setup.md)

## Лицензия

MIT © 2026 Konstantin Tyutyunnik / Константин Тютюнник ([itforprof.com](https://itforprof.com))
