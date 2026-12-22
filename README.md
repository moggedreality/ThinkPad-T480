[https://github.com/moggedreality/ThinkPad-T480](https://moggedreality.github.io/ThinkPad-T480/)

<a id="top"></a>

# ThinkPad T480 Field Guide

A field guide · 2018 → floating around in the market

## The ThinkPad you can't kill.

Built in 2018, the ThinkPad T480 remains one of the most heavily modified laptops in circulation. Instead of retiring them, enthusiasts are unlocking their BIOS, dropping in 64 GB of DDR4, upgrading the panels, and running them as primary machines. It represents the end of an era before ultrabooks locked everything down: two physical RAM slots, an external hot-swappable battery, and a mechanical feel that modern chiclet boards still haven't matched.

[r/thinkpad](https://www.reddit.com/r/thinkpad/search/?q=T480&restrict_sr=1) · [Discord](https://discord.com/invite/TeuBhFkkB6)

**[Open the parts bin](#parts)** · **[Try the undervolt lab](#undervolt)**

**Contents:** [Variants](#specs) · [Mods](#mods) · [Parts](#parts) · [Undervolt](#undervolt) · [Fixes](#catch) · [Linux](#linux) · [Sites](#sites)

| Stat | Detail |
|---|---|
| **7** | CPU options, from dual-core to quad-core |
| **2** | real SO-DIMM slots |
| **64 GB** | RAM reported working |
| **2** | batteries, each with its own charge limit |

---

<a id="specs"></a>

## 01 · Variants: Every way it shipped.

Machine types 20L5 and 20L6. 336.6 × 232.5 × 19.95 mm, from 1.63 kg. Per Notebookcheck's series page and Lenovo's PSREF spec sheet.

### Processors

*all 7 on the spec sheet · 15 W*

| Item | Detail |
|---|---|
| **Core i5-8250U `Popular`** | 4C/8T · 1.6–3.4 GHz · 6 MB |
| **Core i5-8350U `Popular`** | 4C/8T · 1.7–3.6 GHz · 6 MB |
| **Core i7-8550U `Popular`** | 4C/8T · 1.8–4.0 GHz · 8 MB |
| **Core i7-8650U `Popular`** | 4C/8T · 1.9–4.2 GHz · 8 MB |
| **Core i3-8130U `Unpopular`** | 2C/4T · 2.2–3.4 GHz · 4 MB |
| **Core i5-7300U `Unpopular`** | 2C/4T · 2.6–3.5 GHz · 3 MB |
| **Core i5-7200U `Unpopular`** | 2C/4T · 2.5–3.1 GHz · 3 MB |

`Popular` are the four quad-core 8th-gen chips: they are the ones the undervolt reports and mod threads are written about. `Unpopular` are the dual-core i3 and the 7th-gen i5s, which turn up rarely. That's a judgement call, not sales data. The 8th-gen chips use DDR4-2400 and the 7th-gen ones DDR4-2133.

### Graphics

| Item | Detail |
|---|---|
| **Intel HD / UHD Graphics 620** | integrated · HD on 7th gen, UHD on 8th |
| **NVIDIA GeForce MX150** | 2 GB GDDR5, optional · i7 only in EMEA |

### Screens

| Item | Detail |
|---|---|
| **HD · 1366×768** | TN |
| **FHD · 1920×1080** | IPS |
| **FHD touch** | IPS |
| **WQHD · 2560×1440** | IPS, no HDR |

Notebookcheck flagged panel flicker on specific SKUs, so check yours before you buy.

### Memory and storage

| Item | Detail |
|---|---|
| **2 × DDR4-2400 SO-DIMM** | 32 GB official |
| **M.2 2280 NVMe** | up to 1 TB official |
| **2.5" SATA** | HDD or SSD, 7 mm |
| **Intel Optane** | M.2 option |
| **128 GB M.2 in WWAN slot** | factory option, x2 |

### Model numbers you will run into

| Model | Configuration |
|---|---|
| **20L6S01V00** | i7-8550U · MX150 · FHD |
| **20L50010US** | i7-8650U · FHD touch |
| **20L50011US** | i5-8350U |
| **20L50000SP** | i5-8250U |

[↑ Back to top](#top)

---

<a id="hidden"></a>

## 02 · The overlooked parts: Quiet flexes. Loud payoff.

### 01. Per-battery charge limits

TLP can set separate thresholds for the internal and external battery, so each pack gets its own ceiling.

### 02. Two real SO-DIMM slots

Nothing soldered. A thread on the ThinkPads forum covers running 2 × 32 GB, even though Lenovo lists 32 GB.

### 03. A second NVMe, in the WWAN slot

A 2242 drive can sit where the cellular card goes. Users report it working, with the caveat that some boards run that slot at x2.

### 04. Two USB-C ports, not twins

Only one does Thunderbolt 3, Power Delivery, DisplayPort and USB 3.1 Gen 2. Plug into the wrong one and a dock quietly underperforms.

### 05. NFC, SmartCard and ThinkShutter

Optional extras that show up on the right SKU: a webcam shutter, a smart-card reader, NFC under the palm rest.

### 06. First-class Linux and Qubes support

The Arch wiki keeps a dedicated T480 page, the throttling fix has its own repo, and the Qubes forum runs a long-lived T480 thread.

[↑ Back to top](#top)

---

<a id="mods"></a>

## 03 · Modding: The scene that never left.

A condensed wall from the ThinkPads forum modding guide and the awesome-thinkpad-mods list.

| Mod | Notes |
|---|---|
| **RAM to 2 × 32 GB** | 64 GB, reported working. |
| **NVMe in the WWAN slot** | WD SN520, KingSpec 2242 drives. |
| **Dual-pipe heatsink + PTM7950** | The dGPU cooler on a no-dGPU board. |
| **Undervolt** | The guide's author stayed on BIOS 1.25 to keep it. |
| **Intel AX210** | Wi-Fi 6E and Bluetooth 5.2. |
| **X1 Extreme glass trackpad** | A smoother surface, needs centring. |
| **Backlight colour sheet** | Change the keyboard glow. |
| **T25 seven-row keyboard** | The "frankenpad" transplant. |
| **BOE0791 IPS or 4K panel** | With the 40-pin cable. |
| **BIOS whitelist removal** | CH341A clip, soldering skills. |
| **Mix-and-match batteries** | Internal 24 Wh plus a 72 Wh pack. |
| **eGPU over Thunderbolt 3** | Through the one real TB3 port. |

### Coreboot: Supported by coreboot and Libreboot.

The first flash needs a hardware clip on a 16 MiB SOIC-8 chip with a CH341A or Raspberry Pi. Update the stock Thunderbolt firmware first, then use Boot Guard "deguard" and me_cleaner. A bad flash can brick the board.

#### Works

- Intel graphics, internal display, mini-DP out
- Keyboard, TrackPoint, ACPI
- SATA and NVMe, USB, Ethernet
- WLAN, WWAN, Bluetooth, VT-x and VT-d
- NVMe in the WWAN slot

#### Doesn't

- Thunderbolt 3 controller
- Lower-right USB-C beyond charging and DP
- A reliable MX150
- Some Fn keys and headphone detect

### The FrankenPad

kitsunyan's write-up: a T25 body with a T480 board, about 1.56 kg. The kits are sold by XY Tech. The same builder reports the TrackPoint dying after suspend, and leaving NFC enabled in the BIOS fixed it.

### Ground-up rebuild

Innolux IGZO 1080p panel, X1E glass trackpad, Chicony backlit keyboard (FRU 01HX419), a 3D-printed TrackPoint cap and a 72 Wh pack, in a build log on the ThinkPads forum.

### Hackintosh, Qubes, modded BIOS

OpenCore builds exist. Qubes runs with coreboot and me_cleaner. Modded BIOS files are built per machine with a CH341A and ASProgrammer.

### The cheapest cooling mod

A dGPU heatsink and fan, about US\$15, on a machine with no dGPU. Tape over the missing chip's contact area, repaste the CPU.

| Result | What it is |
|---|---|
| 1330 → 1580 | Cinebench R20 |
| 3.0–3.1 GHz | at about 25 W |
| 73–75 °C | under load |

[↑ Back to top](#top)

---

<a id="parts"></a>

## 04 · The parts bin: Every part that fits. Official and not.

Move the six dials. The build sheet fills in with part numbers from retailer listings and build logs, and the meter shows how far from stock you've drifted.

### Build sheet

Every option on the six dials:

#### Memory

| Dial | Option | Type | Part | Notes |
|---|---|---|---|---|
| 8 GB | 8 GB | Lenovo part | `1 x 8 GB DDR4 SO-DIMM` | One build's stock config. There are two slots, so a matched pair gets you dual channel. |
| 16 GB | 16 GB | Lenovo part | `2 x 8 GB DDR4-2400 SO-DIMM` | A matched pair for dual channel. Laptop DDR4 only, not DDR5 or desktop DIMMs. |
| 32 GB | 32 GB | Lenovo part | `2 x 16 GB DDR4 SO-DIMM` | The maximum in Lenovo's listed configurations. |
| 64 GB | 64 GB | Community-tested | `2 x 32 GB, e.g. Corsair CMSX32GX4M1A2666C18` | Two 32 GB sticks work. The 2666 kit ran down-clocked to 2400. |

#### Storage

| Dial | Option | Type | Part | Notes |
|---|---|---|---|---|
| SATA | 2.5-inch SATA | Lenovo part | `7 mm SATA SSD` | A 4 TB Samsung 870 QVO (MZ-77Q4T0B) has been installed here, at SATA III speeds. |
| NVMe | M.2 NVMe | Lenovo part | `M.2 2280 PCIe NVMe, 2242 fits too` | The main bay takes 2.5-inch SATA or M.2 2280, not both. A WD SN520 512 GB in 2242 beat the SATA SSD it replaced. |
| NVMe x2 | Two NVMe drives | Mod or kit | `2242 NVMe in the WWAN slot` | It replaces WWAN, and some boards run that slot at PCIe 3.0 x2. Don't assume a 2280 fits. |

#### Display

| Dial | Option | Type | Part | Notes |
|---|---|---|---|---|
| HD | 1366 x 768 | Lenovo part | `Stock TN panel, 30-pin cable` | The basic panel. Plenty of builders replace it first. |
| FHD | 1920 x 1080 | Lenovo part | `FHD IPS, or Innolux IGZO low-power, 30-pin cable` | One builder swapped in an Innolux IGZO low-power panel and warns off BOE and AUO IGZO for ghosting. |
| WQHD | 2560 x 1440 | Lenovo part | `FRU 00NY664 (LP140QH2-SPB1) + 40-pin cable FRU 01YR503` | It needs the 40-pin cable because the stock cable has 30 pins. |
| 4K | 3840 x 2160 | Mod or kit | `UHD panel + 40-pin cable` | XY Tech sells a 4K HDR glossy panel. Power draw is the trade-off. |

#### Wireless

| Dial | Option | Type | Part | Notes |
|---|---|---|---|---|
| 8265 | Intel 8265 | Lenovo part | `Intel Wireless-AC 8265` | The original card, with Bluetooth 4.2 hardware. |
| AX200 | Intel AX200 | Community-tested | `Lenovo FRU 02HK705` | One thread says go Lenovo-branded, though a retail AX200 worked for one user at about 580 Mbps on gigabit fibre. |
| AX210 | AX210 / Killer 6E | Community-tested | `Intel Killer AX1675x, M.2 2230, Bluetooth 5.2` | Fitted in a 2022 upgrade. Wi-Fi 6E needs a compatible router and antennas. |

#### Keyboard

| Dial | Option | Type | Part | Notes |
|---|---|---|---|---|
| Stock | Stock keyboard | Lenovo part | `Match your layout, backlit or not` | The six-row ThinkPad keyboard. |
| Backlit | Backlit Chicony | Lenovo part | `FRU 01HX419 (also 01HX459, 01HX499)` | One buyer went through a warped unit and a dead-TrackPoint unit before a good one arrived. |
| T25 | T25 seven-row | Mod or kit | `XY Tech T25 FrankenPad kit` | The T480 can be modded to take the T25 keyboard. The kit's bottom half comes with Wi-Fi 6 and a dual heatpipe fan. |

#### Cooling

| Dial | Option | Type | Part | Notes |
|---|---|---|---|---|
| Stock | Stock heatsink | Lenovo part | `Single heatpipe` | 2.6 to 2.7 GHz at about 19 W under Cinebench in one test. |
| Dual pipe | dGPU heatsink + fan | Community-tested | `about US$15, or XY Tech's S$35 dual heatpipe fan` | Tape over the missing GPU's contact area, repaste with Kryonaut. 3.0 to 3.1 GHz at about 25 W and 73 to 75 °C. Cinebench R20 about 1330 to 1580. |
| + Undervolt | Heatsink + undervolt | Community-tested | `intel-undervolt or ThrottleStop` | One 8th-gen ThinkPad reached about 3.9 GHz single-core with throttled and a -105 mV undervolt. See the undervolt lab. |

**Mod meter levels:** Sleeper: stock and perfect → Tinkerer → Hardware hacker → FrankenPad territory

### The shelf.

#### Lenovo-numbered

**Backlit keyboard** · *Lenovo part*  
`FRU 01HX419`  
The same listing carries 01HX459 and 01HX499. One buyer went through a warped unit and a dead-TrackPoint unit before a working Chicony-made one.

**WQHD 14-inch panel** · *Lenovo part*  
`FRU 00NY664 · LP140QH2-SPB1`  
2560 x 1440. It needs the 40-pin cable, because the stock cable has 30 pins.

**40-pin LCD cable** · *Lenovo part*  
`FRU 01YR503`  
Goes with the WQHD panel.

**4G WWAN card (L850-GL)** · *Lenovo part*  
`FRU 01AX792 · 5W10V25803`  
Antenna kit 01YR494 / 01YR495. An L830-EB card, 01AX761, is also listed for the T480.

**Wi-Fi 6 card (AX200)** · *Lenovo part*  
`FRU 02HK705`  
The Lenovo-branded card is the safe choice. The original is the Intel 8265, which carries Bluetooth 4.2 hardware.

**Batteries** · *Lenovo part*  
`01AV421 · 01AV423 · 01AV427`  
Internal 24 Wh is 01AV421. External packs come in 24, 48 and 72 Wh: 01AV423 or 01AV452 for 24 Wh, 01AV427 or 01AV425 for 72 Wh.

**Chargers and ports** · *Lenovo part*  
`45 W · 65 W USB-C`  
65 W is the one to buy. Only one of the two USB-C ports does Thunderbolt 3, Power Delivery, DisplayPort and USB 3.1 Gen 2.

**Firmware** · *Lenovo part*  
`BIOS 1.56 · TB 20.22.05.30`  
BIOS 1.56 landed in October 2025. The Thunderbolt firmware package from July 2022 is marked Critical.

#### Community-tested

**64 GB of RAM** · *Community-tested*  
`2 x Corsair CMSX32GX4M1A2666C18`  
Two 32 GB sticks in the T480. The 2666 kit ran down-clocked to 2400.

**4 TB in the 2.5-inch bay** · *Community-tested*  
`Samsung 870 QVO MZ-77Q4T0B`  
SATA III speeds, and Windows 11 installed on it.

**A 2242 NVMe in the main slot** · *Community-tested*  
`WD SN520 512 GB`  
Benchmarked well above the stock SATA SSD it replaced, and it left the 2.5-inch bay free.

**Wi-Fi 6E** · *Community-tested*  
`Intel Killer AX1675x (AX210), M.2 2230`  
Bluetooth 5.2. Replaces the 8265.

**Low-power 1080p panel** · *Community-tested*  
`Innolux IGZO`  
Swapped in for the 1366 x 768 TN panel. The builder says to avoid BOE and AUO IGZO panels, which ghost.

**Glass trackpad** · *Community-tested*  
`X1 Extreme part`  
From AliExpress. Needs a little adjusting to centre and picks up hairline scratches.

**TrackPoint cap** · *Community-tested*  
`3D-printed, low-profile soft rim`  
Shipping from overseas was slow. The builder says the wait was worth it.

**The dGPU heatsink and fan** · *Community-tested*  
`about US$15`  
Fitted to a machine with no dGPU, with tape over the missing GPU's contact area and Kryonaut on the CPU. It held 3.0 to 3.1 GHz at about 25 W.

#### Kits and tools

**T25 FrankenPad bottom half** · *Kit*  
`S$900 · S$1000 · S$1350`  
T25 keyboard, Wi-Fi 6 and a dual heatpipe fan. i5-8250U with iGPU, with the MX150, or an i7 with iGPU only. Prices in Singapore dollars from XY Tech.

**Panels and cables** · *Kit*  
`S$110 to S$130`  
FHD low-power, FHD 120 Hz, 2K matte, 2K HDR glossy or 4K HDR glossy. Cables are S\$20 for the 30-pin and S\$25 for the 40-pin.

**Lid halves** · *Kit*  
`S$130 to S$160`  
Plastic or magnesium, with an IR camera or a privacy shutter. The panel is extra.

**Spare bottom case** · *Kit*  
`S$30`  
The clips are fragile, so the seller suggests keeping a spare.

**CH341A programmer** · *Tool*  
`S$10`  
For BIOS modding, which needs soldering.

**M.2 2242 to 4-port USB hub** · *Kit*  
`S$10`  
A WWAN-slot USB hub. Somebody needed it.

**Extra 2242 NVMe** · *Kit*  
`S$50 (128 GB) to S$135 (512 GB)`  
For the second storage slot.

**Dual heatpipe fan** · *Kit*  
`S$35`  
The T480 dGPU heatsink and fan, sold on its own.

[↑ Back to top](#top)

---

<a id="undervolt"></a>

## 05 · Undervolt lab: Less voltage. Same speed.

The CPU gets less voltage for the same clocks, so less heat and less throttling. Every chip tolerates a different amount: these are values specific people reported stable on specific machines. Drag the slider and the nearest reports light up.

New to this? Read the four ground rules, pick Windows or Linux, then read the BD PROCHOT card. It is the throttle that most often gets blamed on the wrong thing.

### Offset zones (core + cache)

| Offset | Zone | What it means |
|---|---|---|
| 0 to −55 mV | Gentle | Almost every chip tolerates this. Good starting point for a first test. |
| −60 to −95 mV | Common | Where most of the reports start. Stress test before you trust it. |
| −100 to −125 mV | Sweet spot | Five unrelated reports landed at −105 to −125 on core and cache. |
| −130 to −160 mV | Aggressive | Reported on at least one chip after a week of testing. Many chips will crash here. |
| Beyond −160 mV | Beyond the reports | None of the sources went past −160. You'd be on your own. |

### Reported results

| Gain | Detail |
|---|---|
| **−15 °C** | i5-8250U at −125 mV, per Notebookcheck |
| **−7.5 W** | power draw in the same test |
| **−100 to −125 mV** | core + cache range that turns up in several unrelated reports |
| **≈ +400 MHz** | single-core, i7-8550U with throttled and −105 mV |

| Source | Chip · tool | Values (mV) | Reported |
|---|---|---|---|
| Notebookcheck | i5-8250U · XTU | **Core −125** | Held the full 3.4 GHz through 20 Cinebench loops, about 15 °C cooler, 7.5 W less. |
| dipch, GitHub | i7-8550U · throttled | **Core −105, cache −105** / GPU −85, uncore −85, analog 0 | PL1/PL2 44/29 W. About 3.9 vs 3.5 GHz single-core. Geekbench 4: 5391 / 17265 vs 4672 / 16129. |
| Niklas Zantner, dev.to *(Arch)* | i5-8250U · intel-undervolt | **CPU −125, cache −100** / GPU −80, SA −80, analog 0 | Paired with powertop and frequency caps. He says not to copy his values. |
| Tom's Guide poster | XTU | **Core −120**, iGPU −60 | Idle temperature 40–45 °C down to 30–35 °C. Offsets sometimes reverted after reboots. |

Most of these reports come from the T480s, which has the same 8th-gen chips, so read them as a guide for your T480. What the reports share: core and cache between −100 and −125 mV turn up in several unrelated sources, GPU and uncore sit lower around −60 to −85, and analog I/O stays at 0. The only real test is a stress run on your own chip.

### If it does nothing, the BIOS may have locked it

Plundervolt mitigations arrived in ThinkPad BIOS updates around late 2019 (an X280 thread cites 1.30). T480 owners on BIOS 1.50 and 1.52 asked modders for a BIOS that unhides the Advanced menu. Downgrading and per-machine modded BIOS files are what people tried, and both carry risk.

### Undervolting, step by step.

New to this? Read the four ground rules, pick Windows or Linux, then read the BD PROCHOT card. It is the throttle that most often gets blamed on the wrong thing.

#### 1 · Check it isn't locked

Intel's fix for Plundervolt was a BIOS update that locks voltage to its default settings, so a newer BIOS can make every tool below do nothing.

**Windows:** press Win+R, type `msinfo32` and read **BIOS Version/Date**. Then apply a small offset in ThrottleStop; if the voltage doesn't change, it's locked.

```powershell
msinfo32
```

**Linux:** run `cat /sys/class/dmi/id/bios_version`, then `sudo intel-undervolt apply` and `sudo intel-undervolt read`; if the values don't move, it's locked.

```bash
cat /sys/class/dmi/id/bios_version
```

```bash
sudo intel-undervolt apply
```

```bash
sudo intel-undervolt read
```

#### 2 · Start small

Guides start between −50 and −80 mV on core and cache, then step down 5 to 10 mV at a time. Big jumps hide which change broke things. Treat every number in the table above as someone else's chip.

#### 3 · Core and cache together, nothing else

Give core and cache the same offset. Leave analog I/O, digital I/O and system agent at 0. One T480 tuner warns that an unstable uncore offset can corrupt memory silently, with no error in the logs.

#### 4 · Test like you use it

An undervolt can pass a benchmark and still crash at idle, and the least stable place is on battery. After you find the first crash, back off 15 to 20 mV from the deepest clean step, then live with it for days.

#### Windows

Free, no installer. Follow these in order.

1. **Get ThrottleStop** from TechPowerUp. Unzip it to a folder you'll keep, then run `ThrottleStop.exe` as administrator.

2. **Click FIVR.** Pick **CPU Core**, tick **Unlock Adjustable Voltage**, and choose **Adaptive**.

3. **Set −50 mV** on the Offset slider. Pick **CPU Cache** and set the same −50. Leave everything else at 0, then press **Apply**.

4. **Test for 15 minutes.** Run Cinebench R23 or Prime95 and watch the temperature. No crash or freeze means it's stable.

5. **Go lower in steps of 10 mV** and test again each time. If it crashes, go back up 10 to 20 mV. Many people end up around −100.

6. **Save and autostart.** Press **OK – Save voltages immediately**. Then set ThrottleStop to run at login with Task Scheduler (highest privileges), or the offset is gone after a restart.

**Offset does nothing?** Check the BIOS lock card above. On Windows 11, Memory integrity can also block it. Turning that off lowers a Windows protection, so it's your call.

**Prefer Intel XTU?** Set **Core Voltage Offset** in small steps and use its built-in stress test.

#### Linux

On Linux the offsets are written by a small root daemon at boot. Pick your distro family below for the full install-to-boot steps. If `intel-undervolt read` shows nothing or the offsets never change, suspect the BIOS lock from the first card.

<details>
<summary><b>Arch-based</b></summary>

1. **Install it.** It's in the official repos (Arch, EndeavourOS, Manjaro and friends).
   
   ```bash
   sudo pacman -S intel-undervolt
   ```

2. **Check the kernel lets you.** With Secure Boot on, kernel lockdown blocks the register access. You want `[none]`. If you see `[integrity]`, turn Secure Boot off in the BIOS.
   
   ```bash
   cat /sys/kernel/security/lockdown
   ```

3. **Look at the current values.**
   
   ```bash
   sudo intel-undervolt read
   ```

4. **Write a gentle config.** Edit `/etc/intel-undervolt.conf`. Keep CPU and CPU Cache at the same value and everything else at 0 until you know the chip.
   
   ```conf
   undervolt 0 'CPU' -50
   undervolt 1 'GPU' 0
   undervolt 2 'CPU Cache' -50
   undervolt 3 'System Agent' 0
   undervolt 4 'Analog I/O' 0
   ```

5. **Apply and confirm.**
   
   ```bash
   sudo intel-undervolt apply
   sudo intel-undervolt read
   ```

6. **Stress it.** Run a load and watch the clocks. A bad undervolt shows up as a freeze or a reboot.
   
   ```bash
   sudo pacman -S stress-ng
   stress-ng --cpu 0 --cpu-method matrixprod --timeout 15m
   watch -n1 "grep MHz /proc/cpuinfo"
   ```

7. **Step down by 10 mV.** Edit, apply, stress again. Stop 20 mV short of the first crash. The reports above cluster at −100 to −125 on core and cache.

8. **Make it stick.**
   
   ```bash
   sudo systemctl enable --now intel-undervolt
   ```
   
   If the values drop after suspend, add the daemon service too:
   
   ```bash
   sudo systemctl enable --now intel-undervolt-loop
   ```

</details>

<details>
<summary><b>Ubuntu and Debian-based</b></summary>

1. **Build it.** There's no apt package, so you compile it. It's small and quick.
   
   ```bash
   sudo apt update
   sudo apt install build-essential git
   git clone https://github.com/kitsunyan/intel-undervolt.git
   cd intel-undervolt
   ./configure --enable-systemd
   make
   sudo make install
   ```

2. **Check the kernel lets you.** With Secure Boot on, kernel lockdown blocks the register access. You want `[none]`. If you see `[integrity]`, turn Secure Boot off in the BIOS.
   
   ```bash
   cat /sys/kernel/security/lockdown
   ```

3. **Look at the current values.**
   
   ```bash
   sudo intel-undervolt read
   ```

4. **Write a gentle config.** Edit `/etc/intel-undervolt.conf` with `sudoedit`. Keep CPU and CPU Cache at the same value and everything else at 0 until you know the chip.
   
   ```conf
   undervolt 0 'CPU' -50
   undervolt 1 'GPU' 0
   undervolt 2 'CPU Cache' -50
   undervolt 3 'System Agent' 0
   undervolt 4 'Analog I/O' 0
   ```

5. **Apply and confirm.**
   
   ```bash
   sudo intel-undervolt apply
   sudo intel-undervolt read
   ```

6. **Stress it.**
   
   ```bash
   sudo apt install stress-ng
   stress-ng --cpu 0 --cpu-method matrixprod --timeout 15m
   watch -n1 "grep MHz /proc/cpuinfo"
   ```

7. **Step down by 10 mV.** Edit, apply, stress again. Stop 20 mV short of the first crash. The reports above cluster at −100 to −125 on core and cache.

8. **Make it stick.**
   
   ```bash
   sudo systemctl enable --now intel-undervolt
   ```
   
   If the values drop after suspend, add the daemon service too:
   
   ```bash
   sudo systemctl enable --now intel-undervolt-loop
   ```

9. **Prefer Python?** The `undervolt` tool takes flags instead of a config file. On Ubuntu 23.04 and Debian 12 and newer, pip refuses system-wide installs, so the source build above is the easy route.
   
   ```bash
   sudo undervolt --core -50 --cache -50
   sudo undervolt --read
   ```

</details>

<details>
<summary><b>Fedora-based</b></summary>

1. **Build it.** Compile it from source. It's small and quick.
   
   ```bash
   sudo dnf install gcc make git
   git clone https://github.com/kitsunyan/intel-undervolt.git
   cd intel-undervolt
   ./configure --enable-systemd
   make
   sudo make install
   ```

2. **Check the kernel lets you.** With Secure Boot on, kernel lockdown blocks the register access. You want `[none]`. If you see `[integrity]`, turn Secure Boot off in the BIOS.
   
   ```bash
   cat /sys/kernel/security/lockdown
   ```

3. **Look at the current values.**
   
   ```bash
   sudo intel-undervolt read
   ```

4. **Write a gentle config.** Edit `/etc/intel-undervolt.conf` with `sudoedit`. Keep CPU and CPU Cache at the same value and everything else at 0 until you know the chip.
   
   ```conf
   undervolt 0 'CPU' -50
   undervolt 1 'GPU' 0
   undervolt 2 'CPU Cache' -50
   undervolt 3 'System Agent' 0
   undervolt 4 'Analog I/O' 0
   ```

5. **Apply and confirm.**
   
   ```bash
   sudo intel-undervolt apply
   sudo intel-undervolt read
   ```

6. **Stress it.**
   
   ```bash
   sudo dnf install stress-ng
   stress-ng --cpu 0 --cpu-method matrixprod --timeout 15m
   watch -n1 "grep MHz /proc/cpuinfo"
   ```

7. **Step down by 10 mV.** Edit, apply, stress again. Stop 20 mV short of the first crash. The reports above cluster at −100 to −125 on core and cache.

8. **Make it stick.**
   
   ```bash
   sudo systemctl enable --now intel-undervolt
   ```
   
   If the values drop after suspend, add the daemon service too:
   
   ```bash
   sudo systemctl enable --now intel-undervolt-loop
   ```

</details>

#### The other tool: throttled

throttled began as a workaround for throttling on the T480. It also does undervolting. Install it (Arch: `sudo pacman -S throttled`; Debian and Fedora packages are on its releases page, and it's in Gentoo and Alpine too) and put offsets in the `[UNDERVOLT.AC]` and `[UNDERVOLT.BATTERY]` sections of `/etc/throttled.conf`. Only zero or negative mV values are accepted. Watch it live with `sudo throttled --monitor` and read logs with `journalctl -u throttled.service -b`. If you run TLP too, its CPU energy policy settings should be empty when throttled's HWP mode is on.

```bash
sudo pacman -S throttled
```

```bash
sudo throttled --monitor
```

```bash
journalctl -u throttled.service -b
```

Both tools write model-specific registers that were found by reverse engineering, and intel-undervolt's own README warns that this may damage hardware. Neither can get past a locked voltage interface.

<details>
<summary><b>Must read: BD PROCHOT: the throttle that isn't your undervolt</b></summary>

BD PROCHOT is the CPU's emergency "slow down" line. Normal PROCHOT fires when the CPU hits its maximum temperature. The bi-directional version lets other parts of the laptop pull the same line, so the CPU can be throttled hard even when it is not hot. The classic symptom is the clock stuck near 0.8 GHz. One T480 owner thread is titled "throttles to 200 MHz on all cores when plugged into power".

#### Why it fires

- **A power adapter the laptop doesn't recognise.** Some laptops treat third-party or loose chargers as a reason to throttle. A badly seated plug can do it too.
- **Real heat.** On one 8th-gen i5-8250U ThinkPad the cause was cooling that could not sustain 40 W. The CPU hit its limit and dropped to about 400 MHz.
- **Another component getting hot.** That is what the bi-directional part means.
- **Firmware resetting limits.** throttled exists because the firmware on the T480 family keeps resetting the CPU's power limits and temperature target.

#### How to tell

In ThrottleStop, the Limit Reasons panel lights up for PROCHOT and the BD PROCHOT box. Clock modulation under 100% is another sign. A good undervolt should make the light come on less often.

#### Fix it in this order

1. **Rule out the charger.** Reseat it, then try a genuine adapter of the right wattage. Don't go over what the laptop supports.

2. **Rule out heat.** Clean the fan and heatsink and repaste. It was the first advice in that thread.

3. **Use PROCHOT Offset, not the checkbox.** In ThrottleStop's Options set **PROCHOT Offset** to 5 or 10 so the CPU backs off around 90 to 95 °C instead of 100 °C. If it shows a padlock, the BIOS has locked it.

4. **Only then untick BD PROCHOT.** It stops other components from throttling the CPU. It is also protection: that same owner found the laptop shut down when BD PROCHOT was disabled, because the CPU kept running at 100 °C. One guide says outright that it does not recommend disabling it. On Windows the setting lasts until restart, so it needs the Task Scheduler autostart from the Windows steps.

5. **Linux:** throttled has experimental BD PROCHOT controls, and it restores the power limits the firmware keeps resetting.

</details>

### If something goes wrong

- **Nothing changes.** The BIOS lock, VBS on Windows, or the wrong ThrottleStop profile is highlighted. Run it as administrator.
- **Crash right after applying.** Too aggressive. Lower it by 10 to 20 mV and retest.
- **Stable under load, crashes at idle or on battery.** Lower it again. This is the most common way an undervolt looks fine and isn't.
- **Resets after reboot.** Windows needs the Task Scheduler entry. Linux needs the systemd service enabled.
- **Want to undo it.** Set both offsets back to 0 and apply. Stock (0 mV) is where the guides tell you to return after any freeze or crash.

[↑ Back to top](#top)

---

<a id="catch"></a>

## 06 · The honest part: Known problems, and the fixes.

Every one of these has a documented fix.

<details>
<summary><b>Performance:</b> It throttles long before it's hot</summary>

**What you see**

Clocks sag under load and the CPU sits at a low wattage, sometimes while the chassis is barely warm. One thread's user was throttling below 60 °C.

**Why**

Forum experts blamed firmware: a high PROCHOT offset that trips the thermal brake early, plus power limits lowered on the fly. Ubuntu's bug tracker confirms PL1/PL2 come up wrong, and it persisted on BIOS 1.19.

**The fix**

**Windows:** in ThrottleStop turn on PROCHOT Offset, set it to 3 (some pick 10) and tick Lock, then lock the turbo power limits with the MMIO lock option. Apply the same undervolt to core and cache, since core alone did nothing for the thread's author. Start it from Task Scheduler. **Linux:** run `throttled`, which rewrites the power registers. It doesn't work with Secure Boot on.

*Sources: TechPowerUp thread · Ubuntu bug 1815214*

</details>

<details>
<summary><b>Ports:</b> Thunderbolt and USB-C stop working</summary>

**What you see**

USB-C or Thunderbolt dead, docks not detected, no HDMI over USB-C, charging capped around 15 W or gone, a Thunderbolt error at POST.

**Why**

Lenovo said old Thunderbolt 3 firmware wears out the SPI-ROM chip that stores the controller's firmware. T480 owners describe the same symptoms on the forums.

**The fix**

Install Lenovo's Thunderbolt firmware patch (August 2019, delivered through Lenovo Vantage) before anything else, and don't force-update a controller that's already misbehaving. If the chip is worn, people reflash it with a clip or replace the Winbond SPI chip. Buying used: plug a dock in before you pay.

*Sources: Notebookcheck, Thunderbolt 3 failure · ThinkPads forum*

</details>

<details>
<summary><b>Ports:</b> The dock or monitor gets no signal</summary>

**What you see**

A USB-C dock or display works in one port and does nothing in the other.

**Why**

Only one of the two USB-C ports supports USB 3.1 Gen 2, Power Delivery, DisplayPort and Thunderbolt 3.

**The fix**

Move the cable to the other USB-C port, and use that port when updating the Thunderbolt firmware.

*Sources: CloudsPress T480 upgrade guide*

</details>

<details>
<summary><b>Linux:</b> Undervolt tools do nothing</summary>

**What you see**

intel-undervolt or throttled runs but offsets don't apply, or it errors on MSR access.

**Why**

With Secure Boot on, the kernel enables Lockdown, which blocks the register access these tools need. Thermald can also fight with them.

**The fix**

Turn Secure Boot off (or disable the Lockdown LSM) and check that thermald isn't overriding your limits.

*Sources: dipch's throttling-fix README*

</details>

<details>
<summary><b>Screen:</b> Some panels flicker</summary>

**What you see**

Eye strain or headaches on some configurations. Notebookcheck flagged specific T480 panels for anyone sensitive to flicker.

**Why**

PWM backlight dimming on certain panels. The FrankenPad builder also described a high-pitched noise from the stock FHD panel.

**The fix**

Read the panel part number in the listing before you buy, or swap it. The display connector has four lanes, which is why QHD and 4K panels work. The FrankenPad builder fitted a UHD panel where the PWM frequency could be raised without the whine.

*Sources: Notebookcheck review · kitsunyan's FrankenPad write-up*

</details>

<details>
<summary><b>Input:</b> TrackPoint dies after suspend</summary>

**What you see**

After waking from sleep, the TrackPoint and touchpad don't respond until a cold boot.

**Why**

Reported on a T480 board in a modified T25 chassis, so it may be specific to that build.

**The fix**

That builder found that leaving NFC enabled in the BIOS avoided it. A cold boot is the fallback.

*Sources: kitsunyan's FrankenPad write-up*

</details>

<details>
<summary><b>Heat:</b> The chassis runs hot</summary>

**What you see**

Fans spin up, the palmrest warms and the i7 won't hold its boost clocks.

**Why**

A small heatsink and a slim chassis, plus the firmware limits above.

**The fix**

Fresh paste first, then the dual heatpipe heatsink, a PTM7950 pad, and liquid metal if you accept the risk. The FrankenPad builder measured an i7-8650U holding about 3.4–3.5 GHz in a 15-minute stress test after liquid metal and an undervolt. Some owners also report copper pads.

*Sources: TechPowerUp thread · FrankenPad write-up · Habr*

</details>

<details>
<summary><b>Linux:</b> Everything else: a quick fix list</summary>

**What you see**

Small annoyances that come up again and again on Linux and Windows.

**Why**

Mostly drivers and power management that need one setting.

**The fix**

- **Touchpad feel:** psmouse `synaptics_intertouch=1`.
- **Thunderbolt:** authorise devices and update through fwupd.
- **Battery swap:** shutdown scripts (battery_swap_fix_t480).
- **Fingerprint:** kernel 5.8.1+, libfprint-tod or python-validity.
- **Fibocom L850-GL WWAN:** no Linux driver.
- **Broadcom Wi-Fi:** `bcmwl-kernel-source`.
- **MX150:** proprietary NVIDIA driver.
- **Power:** TLP and thinkfan.
- **Windows undervolt reset:** run ThrottleStop at logon.
- **Battery drains while shut down:** seen with undervolting (Tom's Guide thread).

*Sources: Arch wiki · TLP · Tom's Guide · LinuxVox*

</details>

[↑ Back to top](#top)

---

<a id="linux"></a>

## 07 · Verdict: Run it on Linux.

Arch · Debian · Ubuntu · Fedora · NixOS

The T480 is old enough that every quirk has been found and written down, and Linux is where that knowledge lives. Install it on Arch, Ubuntu or whatever you like, and you get the most support the machine can have.

### A dedicated Arch wiki page

Known issues, firmware and power settings in one place.

### Undervolt and throttle fixes that work

intel-undervolt and throttled, both with active repositories.

### Coreboot, Libreboot and Qubes

Open firmware and a hardened OS are both documented for this board.

### Parts you can still buy

Kits, panels, batteries and keyboards are available years after launch.

*— an intensive ThinkPad user*

[↑ Back to top](#top)

---

<a id="sites"></a>

## 08 · Go deeper: Pages built for the T480.

Guides, docs and threads about this exact machine. Each one opens in a new tab.

| Site | Page | About |
|---|---|---|
| Arch Wiki | [Lenovo ThinkPad T480](https://wiki.archlinux.org/title/Lenovo_ThinkPad_T480) | Known issues, firmware and power settings on Linux. |
| Lenovo Support | [T480 type 20L5 / 20L6](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-t-series-laptops/thinkpad-t480-type-20l5-20l6) | Drivers, BIOS, manuals and parts listings. |
| iFixit | [T480 answers and repair](https://www.ifixit.com/Answers/Device/Lenovo_ThinkPad_T480/All) | Community repair questions for the T480. |
| Notebookcheck | [T480 series and variants](https://www.notebookcheck.net/Lenovo-ThinkPad-T480-Series.299710.0.html) | Every configuration with benchmarks and reviews. |
| coreboot docs | [T480 mainboard](https://doc.coreboot.org/mainboard/lenovo/t480.html) | What works and what doesn't under coreboot. |
| Libreboot | [Install on the T480](https://libreboot.org/docs/install/t480.html) | Flashing guide for Libreboot. |
| Qubes forum | [Lenovo ThinkPad T480 thread](https://forum.qubes-os.org/t/lenovo-thinkpad-t480/3290/67) | Long-running Qubes compatibility discussion. |
| XY Tech | [T25 FrankenPad kit](https://www.xyte.ch/shop/t25-frankenpad-kit/) | Bottom halves, panels and parts for the T480. |
| kitsunyan | [A FrankenPad Story](https://kitsunyan.github.io/blog/frankenpad-story.html) | The T25-body T480 build write-up. |
| GitHub · dipch | [T480 throttling fix for Linux](https://github.com/dipch/Thinkpad-T480-cpu-throttling-fix-linux) | Power-limit and undervolt settings. |
| bios-mods.com | [Lenovo T480 BIOS mod thread](https://www.bios-mods.com/forum/Thread-Lenovo-T480-Bios-Mod) | Modded BIOS requests and discussion. |
| ThinkPads forum | [T480 modding guide](https://youtu.be/dQw4w9WgXcQ) | The forum thread behind the mod wall. |

[↑ Back to top](#top)

---

<details>
<summary>Sources (51)</summary>

- [Arch forum, hot-switching two batteries](https://bbs.archlinux.org/viewtopic.php?id=279930)
- [Arch package, intel-undervolt](https://archlinux.org/packages/extra/x86_64/intel-undervolt/)
- [Arch Wiki, ThinkPad T480](https://wiki.archlinux.org/title/Lenovo_ThinkPad_T480)
- [Benny Istanto, maximizing the T480](https://benny.istan.to/blog/20220501-maximizing-thinkpad-t480)
- [bios-mods.com, Lenovo T480 BIOS mod](https://www.bios-mods.com/forum/Thread-Lenovo-T480-Bios-Mod)
- [CloudsPress, T480 upgrade guide](https://www.cloudspress.com/lenovo-thinkpad-t480-upgrade-guide-what-to-upgrade-what-to-check-and-when-to-replace/)
- [coreboot docs, T480 / T480s](https://doc.coreboot.org/mainboard/lenovo/t480.html)
- [Crucial, T480 memory compatibility](https://www.crucial.in/compatible-upgrade-for/lenovo/thinkpad-t480)
- [dev.to, power saving on a T480s with Arch](https://dev.to/niklaszantner/powersaving-on-a-thinkpad-t480s-running-arch-linux-47p3)
- [eWeek, T480 review](https://www.eweek.com/de/pc-hardware/lenovo-refines-features-performance-in-familiar-thinkpad-t480-design/)
- [gHacks: How to prevent laptop CPU throttling](https://www.ghacks.net/2018/09/12/how-to-prevent-laptop-cpu-throttling/)
- [GitHub, awesome-thinkpad-mods](https://github.com/mxxivcz/awesome-thinkpad-mods)
- [GitHub, dipch's T480 throttling fix for Linux](https://github.com/dipch/Thinkpad-T480-cpu-throttling-fix-linux)
- [GitHub, intel-undervolt](https://github.com/kitsunyan/intel-undervolt)
- [GitHub, throttled](https://github.com/erpalma/throttled)
- [GitHub, undervolt (Python)](https://github.com/georgewhewell/undervolt)
- [GitHub: mangofillet/t480-tuning](https://github.com/mangofillet/t480-tuning)
- [Habr, T480 cooling comparison (Russian)](https://habr.com/ru/amp/publications/737244)
- [HackingPC: ThrottleStop undervolting guide](https://hackingpc.com/pc-optimization/throttlestop-undervolting-guide/)
- [Intel: CPU voltage settings advisory (Plundervolt)](https://www.intel.com/content/www/us/en/support/articles/000055804.html)
- [kitsunyan, A FrankenPad Story](https://kitsunyan.github.io/blog/frankenpad-story.html)
- [Lemmy, T480 battery not supported](https://p.lemmy.world/post/lemmy.world/16410934)
- [Lenovo support, machine types 20L5 / 20L6](https://pcsupport.lenovo.com/us/en/products/laptops-and-netbooks/thinkpad-t-series-laptops/thinkpad-t480-type-20l5-20l6)
- [Libreboot, install on the T480](https://libreboot.org/docs/install/t480.html)
- [Linus Tech Tips: T480 throttles to 200 MHz on power](https://linustechtips.com/topic/918361-thinkpad-t480-throttles-to-200mhz-on-all-cores-when-plugged-into-power/)
- [LinuxVox, ThinkPad T480 with Linux](https://linuxvox.com/blog/thinkpad-t480-linux/)
- [MyFixGuide, T480 keyboard 01HX419](https://www.myfixguide.com/store/keyboard-for-thinkpad-t480-01hx419/)
- [Neowin, T480 review](https://www.neowin.net/news/lenovo-thinkpad-t480-review-its-a-solid-workhorse)
- [Notebookcheck, T480 review](https://www.notebookcheck.net/Lenovo-ThinkPad-T480-i7-8550U-MX150-FHD-Laptop-Review.293682.0.html)
- [Notebookcheck, T480 series and variants](https://www.notebookcheck.net/Lenovo-ThinkPad-T480-Series.299710.0.html)
- [Notebookcheck, the external battery feature](https://www.notebookcheck.net/This-popular-classic-ThinkPad-feature-could-return.1265853.0.html)
- [Notebookcheck, ThinkPad Thunderbolt 3 failure](https://www.notebookcheck.net/ThinkPad-Thunderbolt-3-failure-What-s-happening-why-it-s-happening-and-how-to-fix-it.451207.0.html)
- [Notebookcheck, undervolting the X1 Carbon 2018 and T480s](https://www.notebookcheck.net/More-performance-and-quieter-fans-with-Intel-XTU-Undervolting-the-ThinkPad-X1-Carbon-2018-ThinkPad-T480s.296752.0.html)
- [Notebookcheck: Intel and OEMs have killed undervolting](https://www.notebookcheck.net/Intel-and-OEMs-have-killed-undervolting-and-there-is-little-that-you-can-do-about-it.477330.0.html)
- [Qubes forum, ThinkPad T480 thread](https://forum.qubes-os.org/t/lenovo-thinkpad-t480/3290/67)
- [RistrettoRambles, upgrading the T480](https://www.ristrettorambles.com/upgrading-settling-into-the-thinkpad-t480)
- [SNBForums, Wi-Fi 6 card in a T480](https://www.snbforums.com/threads/compatible-wireless-ax-network-card-for-lenovo-t480.65056/)
- [Techaeris, T480 review](https://techaeris.com/2018/07/09/lenovo-thinkpad-t480-review-powerful-efficient-workhorse-notebook-thunderbolt-3/)
- [TechPowerUp forum: BD PROCHOT throttling with Windows VBS](https://www.techpowerup.com/forums/threads/bd-prochot-throttling-with-windows-vbs.336507)
- [TechPowerUp forum: L380 Yoga throttling, BD PROCHOT](https://www.techpowerup.com/forums/threads/major-throttling-issue-on-core-i5-8250u-lenovo-thinkpad-l380-yoga.297739)
- [TechPowerUp, T480 throttling below 60 °C](https://www.techpowerup.com/forums/threads/lenovo-t480-thermal-throttling-below-60c.270385/)
- [ThinkPad forum, 2 x 32 GB RAM in a T480](https://forum.thinkpads.com/viewtopic.php?p=848528)
- [ThinkPad forum, T480 modding guide](https://www.forum.thinkpads.com/viewtopic.php?p=882202)
- [TLP docs, battery care](https://linrunner.de/tlp/settings/battery.html)
- [Tom's Guide, undervolting the T480s](https://forums.tomsguide.com/threads/undervolting-the-t480s-battery-issue-while-laptop-is-shut-down.439434/)
- [Tom's Hardware forum: BD PROCHOT in ThrottleStop](https://forums.tomshardware.com/threads/bd-prochot-in-throttlestop.3785719)
- [Tom's Hardware, hot-swap batteries (and comments)](https://www.tomshardware.com/laptops/lenovos-hot-swappable-batteries-made-my-colleagues-nostalgic-but-todays-usb-c-solutions-are-better)
- [Ubuntu bug 1815214, T480 power-limit throttling](https://bugs.launchpad.net/ubuntu/+source/linux/+bug/1815214)
- [Ultrabookreview: The ThrottleStop Guide](https://www.ultrabookreview.com/31385-the-throttlestop-guide/)
- [Windows Central, T490 vs T480](https://www.windowscentral.com/lenovo-thinkpad-t490-vs-thinkpad-t480)
- [XY Tech, T25 FrankenPad kit](https://www.xyte.ch/shop/t25-frankenpad-kit/)

</details>

Unofficial fan page for personal, non-commercial use. ThinkPad and Lenovo are trademarks of Lenovo, and this page is not affiliated with or endorsed by them.
