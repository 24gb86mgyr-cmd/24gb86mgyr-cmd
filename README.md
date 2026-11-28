<div align="center">

<img src="assets/operator-terminal.svg" alt="24gb86mgyr-cmd — From diagnosis to design. Personal engineering lab." width="100%">

**Technical support mindset. Developer ambitions. Hardware curiosity.**

[Current build](https://github.com/24gb86mgyr-cmd/BitPirateC5WirelessExpander) · [Architecture](https://github.com/24gb86mgyr-cmd/BitPirateC5WirelessExpander#architecture) · [Engineering log](https://github.com/24gb86mgyr-cmd/BitPirateC5WirelessExpander/blob/main/CHANGELOG.md)

</div>

## `whoami`

I come from systems troubleshooting: understanding what happened, why it happened, and how to make it work reliably. Now I'm taking that same approach to building the tools themselves.

I'm interested in embedded development, network architecture, APIs, automation and compact computing. I like the idea of taking inexpensive hardware and turning it into something far more useful than its original specification suggests.

```text
$ cat engineering.conf
approach          = evidence_first
architecture      = modular
stability         = non_negotiable
learning          = hands_on
feature_creep     = rejected
```

## `./current-build`

<a href="https://github.com/24gb86mgyr-cmd/BitPirateC5WirelessExpander"><img src="assets/wexp-banner.svg" alt="BitPirate C5 Wireless Expander — open project" width="100%"></a>

### [BitPirate C5 Wireless Expander](https://github.com/24gb86mgyr-cmd/BitPirateC5WirelessExpander)

The original question was simple: can an ESP32-C5 talk to a Cardputer without soldering or removing its existing expansion hardware?

That became a native wireless operating mode for BitPirate v1.8: an ESP32-S3 terminal, an independently powered C5 coprocessor, and a framed TCP bridge across a trusted LAN.

<img src="assets/wexp-architecture.svg" alt="Cardputer ADV and C5 connected over a trusted LAN" width="100%">

| Development milestone | Evidence |
| :--- | :--- |
| Mode 26 — WIRELESS EXPANDER | Hardware validated |
| 2.4 / 5 GHz discovery | Validated on C5 v6.5 |
| v6.7 bridge-safe expansion | Initial hardware validation |
| Full source publication | In preparation |
| Zigbee coexistence | Planned experiment |

<details>
<summary><b>Open the field terminal</b></summary>

```text
24. LORA
25. EXPANDER
26. WIRELESS EXPANDER

WEXP> ping
[C5]
PONG FROM ESP32-C5
[C5 response complete]
```

[Read the validation notes](https://github.com/24gb86mgyr-cmd/BitPirateC5WirelessExpander/blob/main/docs/VALIDATION.md)

</details>

## `engineering --principles`

<img src="assets/engineering-loop.svg" alt="Investigate, build, validate: preserve working functionality, test and document evidence." width="100%">

> Protect the control plane first. Expand the capabilities second.

## `stack --list`

| Hardware & firmware | Systems & software |
| :--- | :--- |
| ESP32-S3 · ESP32-C5 · Cardputer ADV | TCP/IP · DNS · HTTP · TLS |
| C++ · Arduino · PlatformIO | Python · REST APIs · Git |
| Radio protocols · embedded interfaces | Cloud infrastructure · automation · diagnostics |

## `credits`

Inspired by [geo-tp / ESP32 Bit Pirate](https://github.com/geo-tp/ESP32-Bit-Pirate) and the [ESP32 Bus Expander](https://github.com/geo-tp/ESP32-Bus-Expander). Independent development with respect for upstream contributors and open-source licenses.

<div align="center">

**A little hardware. A lot of curiosity.**

<sub>BUILD / TEST / ITERATE &nbsp; · &nbsp; 67</sub>

</div>
