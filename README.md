![OGI](Docs/Images/ONF_TMP.png)

<a href="https://github.com/Anime4000/RTL960x/graphs/contributors">
  <img src="https://contrib.rocks/image?repo=Anime4000/RTL960x" />
</a>

# Open PON Foundation

This repository aims to document and demystify the RTL960x platform for the global xPON community.

Every contribution no matter how small helps expand access and understanding.

[Open PON Foundation Website](https://www.openpon.org/)

## Community Forum

For discussions, troubleshooting, searchable issues, firmware experiments, tips, tricks, and networking-related topics:

[Pururin Collective Forum](https://www.pururin.moe/viewtopic.php?t=7)

Main GitHub repositories will remain focused on vendor-neutral and structured development discussions.  
Use the forum for non-neutral discussions, community experiments, ISP-specific tweaks, and informal sharing.

# SAFETY NOTICE

Custom **GPON SFP ONTs** operate outside standard ISP-controlled environments and must be handled with extreme caution.

Improper configuration or non-compliant behavior can destabilize the optical network. A single faulty ONU may trigger a **PON-wide disruption**, impacting multiple subscribers on the same fiber split. Network operators actively monitor such anomalies and may enforce **service suspension, account bans, or financial penalties**.

## Operational Risks
* **PON Blackout Events**  
  <sup>Misbehaving ONTs can disrupt upstream synchronization, affecting all users on the same GPON segment.</sup>

* **ISP Enforcement Actions**  
  <sup>Unauthorized devices or configurations may result in immediate disconnection, blacklisting, or penalties.</sup>

* **Unpredictable Stability**  
  <sup>Custom firmware and configurations may lead to intermittent connectivity or complete service failure.</sup>

## RESPONSIBILITY & SUPPORT

This project promotes **open knowledge and interoperability**, not reckless deployment.

All experimentation is performed **at your own risk**.  
Contributors may provide guidance when available, but support is **voluntary, limited, and not guaranteed**.

Do not endanger shared infrastructure.  
Do not disrupt others.  
Proceed with discipline.

### OPEN NETWORKING REQUIRES RESPONSIBILITY!

# Hacking RTL960x
## RTL9601x Device's
| Stick | SoC | NAND | Mode | 4-port `EthUni` | 2.5Gb | EoL |
|-------|-----|------|------|-----------------|-------|-----|
| VSOL V2801F | `RTL9601CI` | 8MiB | VEIP & PPTP | Forced All | MOD | ✅ |
| T&W TWCGPON657 | `RTL9601CI` | 16MiB | VEIP & PPTP | [`V1.9.0-240204`](Firmware/TWCGPON657/TWCGPON657_V1.9.0-240204.tar) | MOD | ✅ |
| UFiber Instant | `RTL9601CI` | 8MiB | PPTP | LAN 1 | NO | ✅ |
| DFP-34X-2C2 (A/UPC) | `RTL9601D` | 8MiB | VEIP & PPTP | Selective All | YES | ✅ |
| [Nokia G-010S-Q](https://github.com/Anime4000/RTL960x/issues/52#issuecomment-1208424756) | `RTL9601CI` | 16MiB | PPTP | NO | NO | ❓ |
> [!NOTE]
> OEM no plan to release new firmware, up to the private community build's V2.0 (which illegal to release publicly)

# RTL960x Families and their subtypes

## Apollomp family of chips (the very early stuff)
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9601 | Lexra? | SFU | [Public Datasheet](https://github.com/jameywine/realtek-doc/blob/main/datasheets/RTL9601-CG_Datasheet_Pre-1.0.pdf) |
| RTL9602B | Lexra? | ??? |
| RTL86906 | Lexra? | HGU | Router PON with 4 ports and wifi, [Public datasheet](https://github.com/jameywine/realtek-doc/blob/main/datasheets/RTL86907-CG_Datasheet_P0.9_20121106.pdf) |
| RTL9606 | Lexra? |
| RTL9607 | Lexra? | HGU | Router PON with 4 ports and wifi |
| RTL9602 | Lexra? |
| RTL9603 | Lexra? | HGU | Router PON with 100Mb ports and wifi |
| RTL8696 | Lexra? |
| RTL9607P | Lexra? |
| RTL8198B | Lexra? | HGU? | Non PON variant? |

## RTL9601B family of chips (still early stuff)
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9601B | Lexra | SFU | First generation GPON ONT on SFP, 1G only|

## RTL9602C family of chips
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9601CI | Lexra | SFU | 2nd generation GPON ONT on SFP, 1G and partial 2.5G. Comes with 32/64MB RAM |
| RTL9602CP | Lexra? | SFU?| Prototype variant? |
| RTL9601C | Lexra? | SFU | The older version of RTL9601CI? |
| RTL9602C-VA | Lexra? | HGU | Router ONT with 2 ports. Comes with 64/128MB RAM |
| RTL9601D | Lexra | SFU | 3rd generation GPON ONT on SFP, Stable 2.5G. Comes with 32/64MB RAM |

## RTL9603CVD family of chips
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9603C-VD | MIPS? | HGU? | Most likely router ONT. Comes with 64/128/256MB RAM |
| RTL9602C-VD5 | Lexra? | HGU? | Revision of RTL9602C-VA? Comes with 128MB RAM |
| RTL9603CE-VD | MIPS? | HGU? | Early revision?
| RTL9601D-VD | Lexra? | SFU? | Revision of RTL9601D? Comes with 32/64/128MB RAM |
| RTL9601DW-VD5 | Lexra | SFU? | What could "W" mean? Comes with 128MB RAM |

## RTL9607C gen 1 family of chips (proper MIPS stuff, codename ApolloPro)
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9607CP / RTL9607EP | MIPS? | HGU | Early Prototypes? 950MHz CPU. |
| RTL9603CT | MIPS? | HGU? | What could "T" mean? 600MHz CPU. |
| RTL9607C-VA | MIPS | HGU | Gen 1 of RTL9607C with 900MHz CPU and comes with 128/256/512MB RAM |
| RTL9607E-VA5 | MIPS? | HGU? | Early Prototype of gen 1 RTL9607C? 700 MHz and comes with 128 RAM |
| RTL9603C-VA | MIPS? | HGU? | 950MHz CPU and comes with 64/128/256MB RAM | 
| RTL9603CW-VA | MIPS | HGU? | Same mystery as RTL9601DW. 900MHz CPU and comes with 256/512MB RAM |
| RTL9603CP / RTL9603CE | MIPS? | HGU? |Early Prototypes? 950Mhz CPU |
| RTL8198D-VE | MIPS | HGU | RTL9607C but on Non PON routers. 900MHz CPU and comes with 128/256/512MB RAM |
| RTL9606C-VA | MIPS? | HGU? | 900MHz CPU and comes with 128/256/512MB RAM |

## RTL9607C gen 2 family of chips (codename ApolloPro Gen 2)
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9606C-VB | MIPS? | HGU? | 1150MHz CPU and comes with 128/256/512MB RAM |
| RTL8198D-VG | MIPS | HGU | Non PON variant with 1150/1250MHz CPU and comes with 128/256/512MB RAM |
| RTL9607C-VB | MIPS | HGU | Gen 2 of RTL9607C with 1150MHz CPU and comes with 128/256/512MB RAM |

## RTL8277C family of chips (Realtek Stuff of Cortina variety, codename Taurus)
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9619 | ARM | HGU? |
| RTL9619C | ARM | HGU? |
| RTL9617C | ARM | HGU? |
| RTL9615C | ARM | HGU? |
| RTL9607DQ | ARM | SFU/HGU | AIO unit, 4 Core & 1GHz CPU, optional 2.5GbE and POTS |
| RTL9617CM | ARM | HGU? |
| RTL9607DM | ARM | HGU? |
| RTL9607DS | ARM | HGU? |
| RTL8198XB | ARM | HGU | Non PON variant, 4 core & 1.2GHz CPU |
| RTL8198XBL | ARM | HGU | Lite version of RTL8198XB? |

## RTL9607F family of chips (Realtek Stuff of Cortina variety, codename Elnath)
| Chip     | Arch | Type       | Info |
|----------|------|------------|------|
| RTL9607FQ | ARM | HGU? |
| RTL9607FK | ARM | HGU? |
| RTL9607F | ARM | HGU | AIO unit, 2 Core & 1Ghz CPU, optional USB and POTS | 
| RTL9607FS | ARM | HGU? |
| RTL9607FD | ARM | HGU? |

*Here list known RTL960x PON based router/bridge*

## Other GPON
| Device              | Mode     | SoC          | NAND | UNI        | 4-port `EthUni` | EoL |
|---------------------|----------|--------------|------|------------|-----------------|-----|
| DFP-34X-2C2         | GPON SFP | ZTE          | ?    | PPTP/VEIP | NO, NO OMCI EDIT | ✅ |
| Huawei MA5671a      | GPON SFP | Lantiq | 16MiB | PPTP/VEIP | LAN 1 | ✅ |
| Nokia G-010S-P      | GPON SFP | Lantiq | 16MiB | PPTP/VEIP | LAN 1 | ✅ |
| Nokia G-010S-A      | GPON SFP | Lantiq | 16MiB | PPTP/VEIP | LAN 1 | ✅ |
> [!NOTE]
> Lantiq SFP are used/2nd hand, has limited OLT Support, even OLT Stick rejecting it

## 10G xPON ONU
| Stick               | Mode     | SoC       | NAND | Mode | 4-port `EthUni` |
|---------------------|----------|-----------|------|------|-----------------|
| [Hisense LTF7263-BH+](https://item.taobao.com/item.htm?spm=a230r.1.14.1.5d1b2e4eUxyGfI&id=658650417501) | [10G](https://twitter.com/YuukiJapanTech/status/1581277608729116672)[E/](https://twitter.com/YuukiJapanTech/status/1581127940468678658)[XG/XGS](https://twitter.com/YuukiJapanTech/status/1632025860999090178)PON | Realtek   | ?    | ?    | ? |
| [Hisense LTF7267-BH+](https://item.taobao.com/item.htm?spm=a230r.1.14.1.5d1b2e4eUxyGfI&id=658650417501) | [XG/XGSPON](https://twitter.com/YuukiJapanTech/status/1632025860999090178)   | Realtek   | ?    | ?    | ? |
| PRX126 | XG/XGSPON | Maxlinear PRX126 | ? | VEIP & PPTP | Maybe |
> [!NOTE]
> For **XG/XGS/10GE PON RTL CA series Hacking**, checkout [@YuukiJapanTech](https://github.com/YuukiJapanTech) on [Hacking CA8271x XGS-PON Stick](https://github.com/YuukiJapanTech/CA8271x)<br>
> For **XG/XGS PON MxL PRX series hacking**, checkout [@up-n-atom](https://github.com/up-n-atom/) on [8311](https://github.com/up-n-atom/8311)

# Guide, Links, Info
1. [Backup `env`, `env2` & `config` partition](https://github.com/Anime4000/RTL960x/discussions/28) <sup>Guide by [@tdmadam](https://github.com/tdmadam)</sup>
1. [Setup XPON ONU SFP Stick](Docs/StickSetup.md)
    * [Clone Stock ONU OMCI Info](Docs/Stock_ONU.md)
        * [Fiberhome](https://github.com/Anime4000/RTL960x/issues/131#issuecomment-1885032543) <sup>for who using Fiberhome ONT, high chance under Fiberhome OLT Standard, not Fiberhome OLT Universal</sup>
    * [ISP specific configuration](/Docs/ISP_specific_configuration.md)
    * [Troubleshoot](Docs/TroubleshootSetup.md)
3. [`flash get`, `flash set`](Docs/FLASH_GETSET_INFO.md)
    * [xPON Model Id](Docs/FLASH_GETSET_INFO.md#pon_vendor_id-4-ascii-character-maximum)
    * [LAN SDS Mode](Docs/FLASH_GETSET_INFO.md#lan_sds_mode)
    * [2.5GbE Compatibility](Docs/2.5Gb.md)
    * [Making the work on the Intel 82599es](https://omaera.org/wlog/tech/odi_sfp) <sup>Guide by [@z411](https://github.com/z411)</sup>
4. Health Reporting
    * [Telegram](https://github.com/Anime4000/RTL960x/issues/99#issuecomment-1611726668) <sup>Mikrotik script by [@smnrock](https://github.com/smnrock), sending health report via Telegram Bot</sup>
    * [Telegram via #!/bin/bash](https://github.com/Anime4000/RTL960x/discussions/277) <sup>Linux Bash script by [@chiragkrishna](https://github.com/chiragkrishna), sending health report via Telegram Bot</sup>
    * [Grafana](https://github.com/Strykar/GPON) <sup>dashboard and Prometheus collector for DDM-grade PON telemetry by [@Strykar](https://github.com/Strykar).</sup>
    * [GPON Telemetry Dashboard for RouterOS Containers](https://github.com/marfillaster/gpon-telemetry)
    * [ODI DFP-34X-2C2 firmware mod: telemetry JSON + current Dropbear](https://github.com/marfillaster/odi-gpon-fw-mod) <sup>build-from-source mod of the stock ODI image: read-only optics and PON-state JSON on port 8080 and a current Dropbear, by [@marfillaster](https://github.com/marfillaster)</sup>
6. [Diagnostic](Docs/DIAG.md)
    * [Factory Reset](Docs/factory_reset.md)
    * [Switch/Roll back Firmware](Docs/fw_part.md)
    * [`O5` no Internet](Docs/fakeO5.md) <sup>fake ONU Status cause by some OLT</sup>
    * [`OMCI_TM_OPT`](https://github.com/Anime4000/RTL960x/issues/35#issuecomment-1138255401) <sup>stick cause internet speed slow? this look at this, found by [@ccy](https://github.com/ccy)</sup>
    * [OMCI MIB INFO](Docs/OMCI_CLI.md) <sup>check various OMCI, VLAN, OLT</sup>
        * [Forward Operation `FwdOp`](https://github.com/Anime4000/RTL960x/issues/194#issuecomment-1722497606) <sup>discussion about special VLAN (vlan 1) to force bridge</sup>
        * [Forward Operation `FwdOp`](https://github.com/Anime4000/RTL960x/pull/94#issuecomment-1319016018) <sup>`fix_vlan.sh` script for special ISP</sup>
    * [OMCI VLAN](Docs/OMCI_VLAN.md) <sup>list available VLAN that provided by OLT</sup>
    * [SFU/HGU feature bits](https://gist.github.com/rajkosto/79034a1f7b3de3f40edf50ffbd8396b0) <sup>RE done by [@rajkosto](https://github.com/rajkosto) also define 4-port emulation `ignore_conn_uniNode_check` UniG on SFU firmware</sup>
    * [Wireshark](https://github.com/tdmadam/OMCI-for-SFP-Stick) <sup>OMCI decoding for Wireshark by [@tdmadam](https://github.com/tdmadam)</sup>
    * [UART](Docs/UART.md)
7. [TWCGPON657 × V2801F Firmware](Firmware/TWCGPON657/README.md)
8. [V2801F Auto Reboot](Docs/V2801F.md)
9. [Firmware Emulator](Tools/emulator)
10. Keygen
    * [V2801F](https://github.com/Anime4000/RTL960x/blob/main/Docs/VS_AUTH_KEY.md)
    * [DFP-34X-2C2](https://gist.github.com/rajkosto/29c513b96ea6262d2fb1f965a52ce16f)
11. SPI/EEPROM Programming 
    * [SPI Flash & EEPROM](https://github.com/Anime4000/RTL960x/discussions/286)
    * [SFP EEPROM for 2.5G AutoNeg](https://github.com/Anime4000/RTL960x/discussions/250) <sup>Linux host need this for 2.5G mode if not hacking kernel</sup>

For those interested in learning more about the inner workings of PON technology, [**Hack-Gpon.org**](https://hack-gpon.org/) offers extensive resources, tools, and guides for in-depth study. It’s a great resource if you’re ready to dive into the technical details and explore the complexities of GPON—a true rabbit hole of learning!

# Success Story
List of users has successfully ditch stock ONU!
1. [@stich86 2.5GbE Internet](https://github.com/Anime4000/RTL960x/issues/17#issuecomment-1101435506)
2. [My journey connecting fiber internet to my router](https://www.reddit.com/r/HomeNetworking/comments/vd0qm2/my_journey_connecting_fiber_internet_to_my_router/)
3. [Hinet users in TW](https://github.com/Anime4000/RTL960x/pull/44#issue-1281699738)
4. [@izhamsatria: ~2.5Gbps on TM Unifi](https://forum.lowyat.net/index.php?showtopic=4925452&st=500&p=105123186&#entry105123186) <sup>before <a href="https://www.lowyat.net/2022/286244/time-internet-2gbps-price/">TIME announce 2Gbps</a> plan in Malaysia</sup>
5. [Orange Fiber at 2Gbps (MikroTik 10Gbps CCR2004 router & ONT SFP+)](https://lafibre.info/remplacer-livebox/guide-de-connexion-fibre-directement-sur-un-routeur-voire-meme-en-2gbps/) <sup>In <a href="https://translate.google.com/">French</sup>
6. [MagtiCom Fiber in Georgia](https://telegra.ph/Georgia-DFP-34X-2C2-and-MagtiCom-04-23)
7. [T-Mobile Netherlands replacing Huawei ONT](https://providerforum.nl/topics/vervangen-t-mobile-huawei-gpon.95394/page-3#post-1348257) <sup>[English version](https://providerforum-nl.translate.goog/topics/vervangen-t-mobile-huawei-gpon.95394/page-3?_x_tr_sl=auto&_x_tr_tl=en&_x_tr_hl=en&_x_tr_pto=wapp#post-1348257)</sup>
8. [SilkNet Fiber in Georgia](https://telegra.ph/Georgia-DFP-34X-2C2-and-SilkNet-11-07)
9. [Bangladesh: Dot-Internet Dhaka](https://github.com/Anime4000/RTL960x/issues/307)

# VEIP vs PPTP
| Code | Full name | Meaning |
|------|-----------|---------|
| PPTP | Physical Path Termination Point | Directly binds to a specific LAN port, with OLT managing VLANs and settings on the ONT. |
| VEIP | Virtual Ethernet Interface Point | Acts like a virtual interface (e.g., `tap0`), allowing ONT firmware to assign to LAN ports, router mode, management, or VoIP. |
> [!NOTE]
> Since a PON SFP Stick has only one interface to the host, its firmware may struggle to manage VLANs from both PPTP and VEIP. Many firmware versions simply bridge all VLANs from both, regardless of configuration, which can lead to issues:
> - If the same VLAN ID is used for different services on PPTP and VEIP, the stick’s firmware might bridge them together without distinction, potentially causing issues with DHCP/IPoE.
> - Most firmware prioritizes PPTP first, using VEIP only if PPTP is unavailable. A few firmware versions allow manual VLAN selection for bridging, independent of PPTP/VEIP.
> 
> Also, note that if your ISP uses **ME 148** (which enforces PPPoE and routing on the ONT), you may not be able to bridge directly to your own router. For bridge mode, it's best to contact your ISP for assistance.

# 4-Port LAN (UNI)
Many ISPs use PPTP to bind specific LAN ports to different service providers, allowing one ONT to support multiple ISPs. For instance, LAN 1 might be configured for ISP 1, LAN 2 for ISP 2, and so forth. This setup is common in areas served by single fiber vendors that host multiple ISPs.

However, this multi-ISP setup can pose issues for PON Sticks, as they might struggle to bridge VLANs on any port other than LAN 1. This limitation occurs because PPTP configurations, along with the Forwarding Operation (FwdOp), are often designed specifically for ONTs and may not be fully recognized by PON sticks. Some advanced setups attempt to resolve this by using an HGU MIB file to "trick" the OLT (Optical Line Terminal) into accepting the ME 84 and ME 171 operations, allowing better compatibility.

# Fake O5 State
Some OLTs from manufacturers like Fiberhome, Calix and Nokia, which support Universal ONU, may provide a “false O5” state, which can be misleading. A device might reach the O5 state (the operational stage where data transmission typically begins) even with incorrect Serial Number or PLOAM Password. In this scenario, the OLT might allow the connection to reach O5 but won’t actually push any VLAN configurations (typically ME 84 & ME 171).

To resolve this, double-check all configuration parameters, including the serial number and password. If the connection still doesn’t work after verification, the OLT may be requiring Vendor-Specific Managed Entities (ME) (IDs 350-399) which are sometimes mandated by ISPs for authentication or additional configuration.

# O2-O5 Loop
A device entering an O2-O5 loop (oscillating between states) could indicate a similar issue as the "Fake O5" scenario. Another common reason for this loop is low optical receive power (RX), where the power level drops below the acceptable threshold (e.g., `<= -23 dBm`). When this happens, the OLT may refuse to allow a stable O5 state to maintain PON performance.

To address an O2-O5 loop caused by low RX power:

* Inspect and clean the fiber connector to ensure there’s no dirt or damage impacting signal strength.
* Check RX readings after cleaning, as improved optical power might stabilize the connection and help maintain a steady O5 state.

# ⚠️
> [!CAUTION]
> If you have attempted all troubleshooting steps and are still unable to establish a connection, it’s recommended to stop further adjustments. Persistent errors or invalid configurations will be flagged by your ISP, and further experimentation can unintentionally disrupt the entire PON network in your area, affecting other users.
>
> Please remember to use these tools responsibly and respect the shared network environment.
>
> Thank you for your consideration and cooperation.

# Repository Scope and Legal Considerations
Please note that this repository does not contain ISP-specific configurations or sensitive information, both for legal reasons and to ensure responsible use. We aim to provide general guidance without supporting any unauthorized activity.

If you’re looking for a reliable GPON Stick solution that is ready to use with minimal setup, consider checking with resellers in your country. Many resellers offer modified PON Sticks pre-configured for local ISPs, including:

* **Pre-configured serial numbers (S/N) and PLOAM passwords:**<br><sup>Some resellers can program these credentials before shipping, making installation seamless and avoiding configuration hassle.</sup>
* **Enhanced compatibility:**<br><sup>In many cases, these units are plug-and-play, tailored for compatibility with specific ISPs.</sup>

> [!NOTE]
> By choosing a pre-configured unit from a reputable source, you can save time and ensure stability without needing to adjust settings manually.

# Nijika Firmware
Modern, [Bootstrap WebGUI](Firmware_Mod#webgui), community patches for RTL9601D based is W.I.P.
![NIJIKA FW](Docs/111806936_p1.png)
<sup>Pixiv Artwork by [@しみずけいたろう](https://www.pixiv.net/en/artworks/111806936)</sup>

![OLT-Info](Docs/Images/webgui-dfp/7-olt_info.png)
<sup>Preview of OLT Info on Nijika Firmware</sup>

# Community Support
For community support and discussions, consider joining these groups. Please remember to be **respectful** and **mindful** that members are helping in their free time. PON settings can be very complex and difficult to understand,

# AI Agents
This repo has `AGENTS.md`, if file is missing, user might delete it, re-download/git/fetch from here: `https://raw.githubusercontent.com/Anime4000/RTL960x/refs/heads/main/AGENTS.md`
