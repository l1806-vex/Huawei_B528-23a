# Huawei B528-23a
My teardown and disassembly guide for the Huawei B528-23a router.

## Why?
I have no specific use for it and it's somewhat outdated. I initially planned to use it as a backup uplink in my homelab, but I ended up using a better Alcatel router. Still, it can be useful in locations without Fiber or DSL service.  
You might need a disassembly guide, as I couldn't find any online except for some obscure Russian ones.

## Specifications & Features
The Huawei B528-23a is a 4G LTE Cat6 CPE router with an integrated cellular modem and Wi‑Fi access point. It is still useful for basic home or small office connectivity where wired Internet isn’t available.

#### Supported Network Standards
**Cellular:**
- 4G LTE Cat6, up to **300 Mbps download / 50 Mbps upload**
- LTE FDD bands: **B1, B3, B7, B8, B20, B32**  
- LTE TDD band: **B38**  
- Backward compatible with **3G UMTS / DC-HSPA+** and **2G GSM / EDGE**
- Uses a **Micro SIM** slot, SIM-unlockable

**Wi-Fi:**
- Dual band **802.11 b/g/n/ac** (2.4 GHz & 5 GHz)  
- Up to **867 Mbps** wireless throughput with 2×2 MIMO  
- Supports **up to ~64 wireless users** simultaneously

**Ports & Interfaces:**
- 1× Gigabit Ethernet LAN (RJ45)  
- 1× RJ11 telephony/VoIP port  
- 2× external antenna connectors (TS-9)  
- Built-in antennas for LTE and Wi-Fi

**Standard Functions:**
- DHCP, NAT, firewall  
- Wi-Fi security: WPA/WPA2  
- WPS button  
- SMS over cellular interface

## Real-life performance
Being completly serious, it can provide a decent connection via LTE/4G (whatever you call it). Mine was locked to T-Mobile PL, but was later on unlocked since the phase out of those devices to replace them with 5G variants. 
<br>
#### Speed
I have performed one speedtest on Speedtest.net, with results:
- Download: 48.93 Mbps
- Upload: 29.04 Mbps
  
- Check for yourself - <a href="https://www.speedtest.net/result/18716373192">speedtest.net results</a>

## Parts
Click the sections below to view images:

<details>
<summary>Main elements (case, skeleton, etc.)</summary>
<br><img src="https://github.com/l1806-vex/Huawei_B528-23a/blob/main/pictures/huawei%20b528-23a%20parts.png?raw=true"/>
</details>

<details>
<summary>Screws</summary>
11 screws in total, all Phillips head  
<br><img src="https://github.com/l1806-vex/Huawei_B528-23a/blob/main/pictures/huawei%20b528-23a%20screws.png?raw=true"/>
</details>

<h6>* All photos were taken by me. If you plan to use them elsewhere, please provide a link to this repository.</h6>

## Disassembly
Disassembly is fairly straightforward, except for removing the bottom cover (see **Parts > Main elements > Bottom Cover**). Here are the steps:

<details>
  <summary>Case disassembly</summary>

  <details>
    <summary>Step 1: Top cover</summary>
    On the top of the router (Parts > Main elements > Top Cover), you will see the Huawei logo and a small gap between the case and the floating element. Carefully pry around the edges until the cover pops off.
  </details>

  <details>
    <summary>Step 2: Upper case</summary>
    Unscrew the 2 screws securing the upper part of the case to the internal skeleton.
  </details>

  <details>
    <summary>Step 3: Bottom cover</summary>
    On the bottom of the router (Parts > Main elements > Bottom Cover), locate the "Warranty Seal" sticker. Pierce it with a screwdriver until you feel the screw underneath, then unscrew it.
  </details>

  <details>
    <summary>Step 4: Separating the bottom cover from the main case</summary>
    There is a small gap between the main case and the bottom cover. Separation may be difficult because the parts are tightly fitted, but it is possible. It took me about 30 minutes.
  </details>

  <details>
    <summary>Step 5: Removing the skeleton</summary>
    Slide out the skeleton holding the mainboard and antennas. This completes the basic disassembly.
  </details>

</details>

<details>
  <summary>Further disassembly</summary>
  Further steps involve unscrewing additional screws and unclipping the antennas. Be very careful, as the antennas are thin and fragile.
</details>

# WIP
More will be added soon.
