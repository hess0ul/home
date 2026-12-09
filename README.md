<div align="center">

# 🏠 Home

**Lights that follow people, room by room, driven by Home Assistant.**

![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)
![ESPHome](https://img.shields.io/badge/ESPHome-000000?style=for-the-badge&logo=esphome&logoColor=white)

**English** · [Français](README.fr.md)

<img src="docs/img/overview.png" width="880" alt="The flat seen from above, sensors numbered 1 to 8, each room tinted with the colour of its Home Assistant area">

</div>

My flat, with presence sensors in every room so that the lights turn on and off by themselves. This page shows the whole setup: which sensor is where, and which repository holds each part.

**Want to reproduce something?** Go straight to the [repository in question](#-the-repositories).

## 📍 Room by room

| # | Room | Sensor | In use |
|---|---|---|---|
| 1 | Hallway entrance | LD2450 radar above the front door | ✅ |
| 2 | WC | LD2410C radar next to the door | ✅ |
| 3 | Bathroom | LD2410C radar next to the door | ✅ |
| 4 | End of the hallway | LD2450 radar in the ceiling corner | printed, to assemble |
| 5, 6 | Bedrooms | LD2410C radar in a ceiling corner | printed, to assemble |
| 7 | Living room | Aqara FP2 on ESPHome | ✅ |
| 8 | Kitchen | Aqara FP2 on ESPHome | ✅ |

Everything goes through ESPHome and stays local: no manufacturer app or cloud.

## 📦 The repositories

| Repository | What you will find |
|---|---|
| [mmwave-presence-enclosures](https://github.com/hess0ul/mmwave-presence-enclosures) | the printable enclosures of sensors 1 to 6, their assembly guides and their ESPHome files |
| [aqara-fp2-esphome](https://github.com/hess0ul/aqara-fp2-esphome) | the two Aqara FP2 (7 and 8) flashed with ESPHome |
| [home-assistant-config](https://github.com/hess0ul/home-assistant-config) | the floor plan card and the light automations |

## ⚠️ Known limits

- **The WC and the bathroom get mixed up.** Their radars see through the partition. It is the main flaw of the setup.
- **A radar sees through thin partitions and open doors.** Each room needs tuning, and tuning is not always enough.
- **The FP2 see reflections** in the glass door and on metal.
- **The Zigbee ceiling light of the hallway drops off the network** several times a day, with no cause found.
- **Three sensors out of eight are not installed yet**: the end of the hallway and the two bedrooms.

Each repository details its own limits and what could fix them.

## 🔬 Going further

<details>
<summary><b>How it all fits together</b></summary>

```mermaid
flowchart LR
  R["LD2410C / LD2450 radars<br/>printed enclosures"] -- ESPHome --> HA["Home Assistant"]
  F["Aqara FP2"] -- ESPHome --> HA
  HA -- "automations per room" --> L["💡 Lights"]
  HA -- "floor plan card" --> U["Dashboard"]
```
</details>

<details>
<summary><b>Choices that apply everywhere</b></summary>

- **Radars rather than motion detectors.** A radar also sees someone sitting still.
- **The right radar in the right place.** LD2410C where people stay still, LD2450 in passages, FP2 for the large open room.
- **Electronics where there is a socket.** High up, an enclosure only holds the radar, wired to a board placed lower.
- **Every setting in Home Assistant.** Thresholds and zones are tuned without flashing again.
</details>

<details>
<summary><b>What comes next</b></summary>

- Assemble the end of the hallway and the two bedrooms.
- Move the bathroom sensor so that it no longer sees the WC.
- Add photos of the builds to the guides.
</details>
