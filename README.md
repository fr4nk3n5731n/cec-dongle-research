# Devices/Dongles Tested

## Table of Content

* [Legend](#legend) : explanation of special symbols used in the table
* [Test Devices](#test_devices) : devices used for testing functionality
* [USB-C to HDMI](#usbctohdmi) : USB-C to HDMI dongles
* [USB-C Dock](#usbcdock) : USB-C to multiple different downstream ports, commonly referred to as "docks" or "hubs"
* [DP to HDMI adapters](#cableadapter) : DisplayPort (DP) to HDMI adapters/adapter cables
* [Contributing and Credits](#contributing_and_credits) : Information on how to contribute and credits for those who helped the project

> [!TIP]
>
> <a id="legend"></a>
> **Legend**
>
> <a id="legend_tbd"></a>
> `TBD` = "To be done", a dataset that still has to be added, and can be done so with little to no effort or is just
> waiting for a sample to arrive
>
> <a id="legend_qst"></a>
> `?` = "Unknown", a dataset which is unknown and requires more effort to retrieve
>
> <a id="legend_dnt"></a>
> `DNT` = "did not test", CEC didn't work, so I didn't bother testing the rest
>
> **Legend** - datatypes
>
> ❌ = `U+274C` - false
>
> 🟢 = `U+1F7E2` - true

---

<a id="test_device_deck"></a>

## Test devices

**Steam Deck**

* Variants: LCD, OLED (unless specified otherwise)

<a id="test_device_framework"></a>
**Framework 14 AMD**

* OS: Arch Linux
* USB: USB4
* CPU: AMD Ryzen 5 7640U
* GPU: AMD Radeon 760M

<a id="test_device_usb4_dock_ab"></a>
**Amazon Basics Thunderbolt 4/USB 4 Pro Docking Station**

* Uplink: 40Gb/s USB-C 4.0
* Downstream USB-C: 2x USB-C 40Gb/s
* NIC: 1x 2.5Gb/s LAN
* USB-A: 3x USB 10Gb/s
* HDMI: HDMI 2.1
* Does **not** support CEC on its own, but can be used to test and verify the functionality of external USB-C to HDMI adapters

<a id="test_device_lenovo_m720q"></a>
**Lenovo ThinkCentre M720q**

* OS: Arch Linux

---

## USB-C Dongles

<a id="usbctohdmi"></a>

### USB-C to HDMI - working

| Manufacturer | Name                                                  | Model            | IC                                             | Host Connection | Downstream Connections | Supports CEC | Picture                                                             | Max Res & Hz                                      | Notes                                                                                                                                                                                                    |
|--------------|-------------------------------------------------------|------------------|------------------------------------------------|-----------------|------------------------|--------------|---------------------------------------------------------------------|---------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| CLUB3D       | USB 3.1 Type C to HDMI 2.0 UHD 4K 60HZ Active Adapter | CAC-2504         | [?](#legend_qst)                               | USB-C           | HDMI 2.0               | 🟢*          | ![club3d_cac-2504](images/club3d_cac-2504.jpeg)                     | 4k120 Framework 14 AMD, 1080p120; 4k30 Steam Deck | *A new version `rev a` does NOT support CEC while retaining the exact same model name and product code                                                                                                   |
| StarTech     | USB-C to HDMI Adapter                                 | 112B-USBC-HDMI21 | VL103 (USB-DP_with_Aux), PS196 (CEC Tunneling) | USB-C           | HDMI 2.1               | 🟢           | ![startech_112B-USBC-HDMI21](images/startech_112B-USBC-HDMI21.jpeg) | 4k120 Steam Deck, Framework 14 AMD                | -                                                                                                                                                                                                        |
| Apple        | USB-C Digital AV Multiport Adapter                    | A2119                | -                                              | USB-C           | HDMI 2.0               | 🟢           | ![apple_a2119](images/apple_a2119.jpeg)                             | 4k60 Steam Deck, Framework 14 AMD                 | There are reports of charging issues with HDR enabled (could not confirm during testing) and issues when having other CEC playback devices (could not verify due to lack of HDMI holes/playback devices). |
| -            | -                                                     | -                | -                                              | USB-C           | -                      | 🟢           | -                                                                   | -                                                 | -                                                                                                                                                                                                        |

### USB-C to HDMI - non-working

| Manufacturer  | Name                                                                              | Model                | IC                                                                 | Host Connection | Downstream Connections                         | Supports CEC | Picture                                                                     | Max Res & Hz                       | Notes                                                                                                                       |
|---------------|-----------------------------------------------------------------------------------|----------------------|--------------------------------------------------------------------|-----------------|------------------------------------------------|--------------|-----------------------------------------------------------------------------|------------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| TUTUO         | N/A                                                                               | N/A                  | [?](#legend_qst)                                                   | USB-C           | USB-C PD IN, HDMI, USB-A 3.0                   | ❌            | ![tutuo_3in1](images/tutuo_3in1.jpeg)                                       | [?](#legend_qst)                   | -                                                                                                                           |
| Anker         | PowerExpand 6-in-1-USB-C PD Ehternet Hub                                          | A8365                | [?](#legend_qst)                                                   | USB-C           | USB-C PD IN, HDMI, USB-C 5Gb/s, 2x USB-A 5Gb/s | ❌            | ![A8365](images/anker_a8365.jpeg)                                           | [TBD](#legend_tbd)                 | -                                                                                                                           |
| Anker         | PowerExpand+ 5-in-1 USB C Ethernet Hub                                            | A8338                | [?](#legend_qst)                                                   | USB-C           | HDMI, 3x USB-A, 1Gb/s RJ45                     | ❌            | ![A8338](images/anker_not-a8312.jpeg)                                       | [TBD](#legend_tbd)                 | -                                                                                                                           |
| Anker         | PowerExpand+ USB-C to HDMI Adapter                                                | A8312                | [?](#legend_qst)                                                   | USB-C           | HDMI                                           | ❌            | ![A8312](images/anker_a8312.jpeg)                                           | [TBD](#legend_tbd)                 | -                                                                                                                           |
| Cable Matters | 48Gpbs USB C to HDMI 2.1 Adapter (USB C HDMI Adapter) for 4K 120Hz and 8K 60Hz HDR | 201388               | [?](#legend_qst)                                                   | USB-C           | HDMI 2.1                                       | ❌            | ![cablematters_201388](images/cablematters_201388.jpeg)                     | 4k120 Steam Deck, Framework 14 AMD | -                                                                                                                           |
| Belkin        | USB-C to HDMI + Charge Adapter                                                    | AVC002               | [?](#legend_qst)                                                   | USB-C           | HDMI, USB-C PD IN                              | ❌            | ![belkin_avc002](images/belkin_avc002.jpeg)                                 | 4k60 Steam Deck, Framework 14 AMD  | registers a CEC device but fails to send/receive commands, likely due to a missing trace for HDMI pin 13                    |
| StarTech      | USB-C to HDMI Adapter with Charge Port                                            | CDP2HDUCPW           | Parade PS176 (DP to HDMI), VIA/VLI VL100 (USB-C DP-alt)            | USB-C           | HDMI 2.0, USB-C PD IN                          | ❌            | ![startech_cdp2hducpw](images/startech_cdp2hducpw.jpeg)                     | 4k60 Framework 14 AMD              | registers a CEC device but fails to send/receive commands                                                                   |
| StarTech      | USB-C HDMI 4K / VGA Adapter                                                       | 122-USBC-HDMI-4K-VGA | ITE IT6564FN (DP to HDMI and VGA), VIA/VLI VL103-Q4 (USB-C DP-alt) | USB-C           | HDMI 2.0, VGA, 3.5mm Audio, USB-C PD IN        | ❌            | ![startech_122-usbc-hdmi-4k-vga](images/startech_122-usbc-hdmi-4k-vga.jpeg) | 4k60 Framework 14 AMD              | -                                                                                                                           |
| StarTech      | USB-C to HDMI Adapter                                                             | USBC-HDMI-CDP2HD4K60 | analogix ANX7517                                                          | USB-C           | HDMI 2.0                                       | ❌            | ![startech_usbc-hdmi-cdp2hd4k60](images/startech_usbc-hdmi-cdp2hd4k60.jpeg) | 4k60 Framework 14 AMD              | registers a CEC device but fails to send/receive commands. There appears to be an older variant with the same model number. |
| CLUB3D        | USB‑C® to HDMI™ 2.1 Adapter 8K60Hz                                                | CAC-2505             | VMM7100                                                            | USB-C           | HDMI 2.1                                       | ❌            | ![club3d_cac-2505](images/club3d_cac-2505.jpeg)                             | [?](#legend_qst)                   | product page says "CEC capability can be enabled through a firmware update". Need to reach out to <support@club-3d.com> to get the firmware update. On firmware 7.01.124, Linux shows a `/dev/cec*` device, but it doesn't work. On firmware 7.02.116, Linux prints a [warning in `typec_altmode_update_active`](https://git.kernel.org/pub/scm/linux/kernel/git/stable/linux.git/tree/drivers/usb/typec/class.c?h=v6.18.66#n311), and no `/dev/cec*` device is created. |
| -             | -                                                                                 | -                    | -                                                                  | -               | -                                              | ❌            | -                                                                           | -                                  | -                                                                                                                           |

---
<a id="cableadapter"></a>

## DP to HDMI adapters

### DP to HDMI adapters - working

| Manufacturer | Name                                       | Model | IC                                             | Host Connection | Downstream Connections | Supports CEC       | Picture                                      | Max Res & Hz       | Notes                                                                                                                             |
|--------------|--------------------------------------------|-------|------------------------------------------------|-----------------|------------------------|--------------------|----------------------------------------------|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| UGREEN       | UGREEN 8K 60Hz Displayport to HDMI Adapter | DP134 | [?](#legend_qst)     | DP 1.4          | HDMI 2.1               | 🟢 | ![sabrent_ds-sd6p](images/ugreen_dp134.jpeg) | [TBD](#legend_tbd) | Seems to crash or at least freeze the GPU driver on the Framework when using the Framework DP gen 2 module. Works fine with M720q |
| -            | -                                          | -     | [?](#legend_qst)     | -               | -                      | 🟢 | -                                            | -                  | -                                                                                                                                 |

### DP to HDMI adapters - non-working

| Manufacturer | Name | Model | IC | Host Connection | Downstream Connections | Supports CEC | Picture | Max Res & Hz | Notes |
|--------------|------|-------|----|-----------------|------------------------|--------------|---------|--------------|-------|
| -            | -    | -     | -  | -               | -                      | -            | -       | -            | -     |

---
<a id="usbcdock"></a>

## USB-C Docks

### USB-C Dock - working

| Manufacturer | Name                       | Model | IC                  | Host Connection | Downstream Connections                                           | Supports CEC    | Picture                         | Max Res & Hz    | Notes                                        |
|--------------|----------------------------|-------|---------------------|-----------------|------------------------------------------------------------------|-----------------|---------------------------------|-----------------|----------------------------------------------|
| Valve        | Steam Deck Docking Station | 2001  | [TBD](#legend_tbd)  | USB-C | HDMI 2.0, Displayport 1.4, USB-C PD In, 3x USB-A 3.1, 1Gb/s RJ45 | 🟢* (HDMI only) | ![2001](images/valve_2001.jpeg) | 4k60 Steam Deck | *=HDMI only, DP + `UGREEN DP134` didn't work |
| -            | -                          | -     | [?](#legend_qst) | - | -                                                                | 🟢 | -                               | -               | -                                            |

### USB-C Dock - non-working

| Manufacturer  | Name                                                                                            | Model                 | IC                | Host Connection | Downstream Connections                                                                                                                                                             | Supports CEC          | Picture                                                               | Max Res & Hz                          | Notes                                                                                                                                           |
|---------------|-------------------------------------------------------------------------------------------------|-----------------------|-------------------|-----------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|-----------------------|-----------------------------------------------------------------------|---------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Amazon Basics | Thunderbolt 4/USB 4 Pro Docking Station                                                         | B0CPT929ZH / DBD1336  | [TBD](#legend_tbd) | USB-C 40Gb/s    | HDMI 2.1, 3x USB-A 10Gb/s, 2x USB-C 40Gb/s, 1Gb/s RJ45                                                                                                                             | ❌                     | ![DBD1336](images/amazonbasics_dbd1336.jpeg)                          | 4k120 Framework 14 AMD, Steam Deck    | -                                                                                                                                               |
| iVANKY        | Docking Station for Steam Deck HDMI 2.1 4k144, 1Gbps Ethernet, 3*USB-A 3.0, 100W USB-C Charging | docking_station_4k144 | [?](#legend_qst)  | USB-C           | HDMI 2.1, 3x USB-A 5Gb/s, USB-C PD IN 100W, 1Gb/s RJ45                                                                                                                             | ❌                     | ![ivanky_stem_deck_dock_8in1](images/ivanky_stem_deck_dock_8in1.jpeg) | 4k120 Steam Deck, Framework 14 AMD    | -                                                                                                                                               |
| Sabrent       | 6-Port Docking Station for Steam Deck and USB C Devices                                         | DS-SD6P               | [?](#legend_qst)  | USB-C           | HDMI 2.0 (DP-Alt), 3x USB-A 3.0, 1x USB-C 3.0, USB-C PD IN 95W                                                                                                                     | ❌                     | ![sabrent_ds-sd6p](images/sabrent_ds-sd6p.jpeg)                       | 4k60 Steam Deck LCD                   | Dock firmware update required to be OLED compatible. Updater is windows only. Official download link is dead, support sent a google-drive link. |
| UGREEN        | Steam Deck Docking Station (6-in-1, 4K@120Hz, 100W PD)                                          | 75126                 | [?](#legend_qst)  | USB-C           | HDMI 2.1?, 1x USB-C 5Gb/s, 2x USB-A 5Gb/s, 1x 1Gb/s RJ45, 1x USB-C PD in                                                                                                           | ❌                     | ![ugreen_75126](images/ugreen_75126.jpeg)                             | [DNT](#legend_dnt)                    | -                                                                                                                                               |
| Cable Matter  | 8-in-1 Portable 40Gb/s USB4 Hub (USB 4 Dock) with Dual Displayport                              | 201308                | [?](#legend_qst)  | USB-C           | 2x DP 1.4, 1x USB-C PD-in 100W, 1x USB-C 10Gb/s, 2x USB-A 10Gb/s, 1x USB-A 480Mb/s                                                                                                 | ❌                     | ![cablematters_201308](images/cablematters_201308.jpeg)               | [DNT](#legend_dnt)                    | Used in conjunction with `UGREEN DP134` DP-to-HDMI Adapter                                                                                      |
| WAVLINK       | 6-in-1 Dock Station for Steam Deck and More                                                     | WL-UHP3426            | [?](#legend_qst)  | USB-C           | HDMI, USB-C PD-in, 2x USB-A 10Gb/s, 1x USB-C 10Gb/s, 1x 1Gb/s RJ45                                                                                                                 | ❌                     | ![wavlink_wl-uhp3426](images/wavlink_wl-uhp3426.jpeg)                 | [DNT](#legend_dnt)                    | -                                                                                                                                               |
| JSAUX         | 6-in-1 Multifunctional Docking Station                                                          | HB0609                | [?](#legend_qst)  | USB-C           | HDMI 2.1, 1x USB-C PD-in 100W, 2x USB-A 5Gb/s, 1x USB-C 5Gb/s, 1x 1Gb/s RJ45                                                                                                       | ❌                     | ![jsaux_hb0609](images/jsaux_hb0609.jpeg)                             | [DNT](#legend_dnt)                    | -                                                                                                                                               |
| Baseus        | GamerX 6 Ports USB-C Steam Deck Docking Station                                                 | B00052900811-00       | [?](#legend_qst)  | USB-C           | HDMI, 1x USB-C PD-in 100W, 3x USB-A 5Gb/s, 1x 1Gb/s RJ45                                                                                                                           | ❌                     | ![baseus_B00052900811-00](images/baseus_B00052900811-00.jpeg)         | [DNT](#legend_dnt)                    | -                                                                                                                                               |
| JSAUX         | 12-in-1 Multifunctional Docking Station                                                         | HB1201S               | [?](#legend_qst)  | USB-C           | HDMI 2.1, DisplayPort 1.4 (non-functioning), 1x USB-C PD-in 100W, 2x USB-A 10Gb/s, 1x USB-C 10Gb/s, 1x USB-A 480Mb/s, 1x 1Gb/s RJ45, 3.5mm jack, 1x MicroSD 480Mb/s, 1x SD 480Mb/s | ❌                     | ![jsaux_hb1201s](images/jsaux_hb1201s.jpeg)                           | 4k120 (HDMI) Steam Deck, Framework 14 | Could not get any output from the DisplayPort connection using "known good" `UGREEN DP134` DP-to-HDMI Adapter                                   |
| MINIX         | MINIX P4K PD 60W 4K HDMI GaN Charger                                                            | P4K                   | [?](#legend_qst) | USB-C           | HDMI, 2x USB-A 10Gb/s                                                                                                                                                              | ❌ | ![minix_p4k](images/minix_p4k.jpeg)                                   | 4k30 Steam Deck, Framework 14         | - |
| -             | -                                                                                               | -                     | [?](#legend_qst) | USB-C           | -                                                                                                                                                                                  | ❌ | -                                                                     | -                                     | - |

### USB-C Dock - untested (for docks I plan on testing)

| Manufacturer  | Name                                                               | Model                | IC               | Host Connection | Downstream Connections                                                             | Supports CEC                                                             | Picture                                               | Max Res & Hz                       | Notes                                                                                                                                                            |
|---------------|--------------------------------------------------------------------|----------------------|------------------|-----------------|------------------------------------------------------------------------------------|--------------------------------------------------------------------------|-------------------------------------------------------|------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------|

---

<a id="contributing_and_credits"></a>

## Contributing and Credits

If you want to contribute, please refer to [CONTRIBUTING.md](CONTRIBUTING.md) for a rough guideline on how to do it.
Feel free to ask for help if there is something you don't understand or if you need help with your contribution!

If you don't want to be credited here, just say so in your issue/pull request.

A great many thanks to the glorious folks who aided in expansion of the dataset!

* [jfly](https://github.com/jfly) (github) - contributing results for `CLUB3D CAC-2505` and `CLUB3D CAC-2504 rev a`
