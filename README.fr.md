<div align="center">

# 🏠 Home

**Des lumières qui suivent les gens, pièce par pièce, pilotées par Home Assistant.**

![Home Assistant](https://img.shields.io/badge/Home_Assistant-18BCF2?style=for-the-badge&logo=homeassistant&logoColor=white)
![ESPHome](https://img.shields.io/badge/ESPHome-000000?style=for-the-badge&logo=esphome&logoColor=white)

[English](README.md) · **Français**

<img src="docs/img/overview.png" width="880" alt="L'appartement vu de dessus, capteurs numérotés de 1 à 8, chaque pièce teintée de la couleur de sa zone Home Assistant">

</div>

Mon appartement, équipé de capteurs de présence dans chaque pièce pour que les lumières s'allument et s'éteignent toutes seules. Cette page présente l'ensemble : quel capteur est où, et dans quel dépôt se trouve chaque partie.

**Tu veux reproduire quelque chose ?** Va directement dans le [dépôt concerné](#-les-dépôts).

## 📍 Pièce par pièce

| # | Pièce | Capteur | En service |
|---|---|---|---|
| 1 | Entrée du couloir | radar LD2450 au-dessus de la porte d'entrée | ✅ |
| 2 | WC | radar LD2410C à côté de la porte | ✅ |
| 3 | Salle de bain | radar LD2410C à côté de la porte | ✅ |
| 4 | Fond de couloir | radar LD2450 dans l'angle du plafond | imprimé, à monter |
| 5, 6 | Chambres | radar LD2410C dans un angle du plafond | imprimé, à monter |
| 7 | Salon | Aqara FP2 sous ESPHome | ✅ |
| 8 | Cuisine | Aqara FP2 sous ESPHome | ✅ |

Tout passe par ESPHome et reste en local : aucune appli ni cloud de fabricant.

## 📦 Les dépôts

| Dépôt | Ce que tu y trouves |
|---|---|
| [mmwave-presence-enclosures](https://github.com/hess0ul/mmwave-presence-enclosures/blob/main/README.fr.md) | les boîtiers à imprimer des capteurs 1 à 6, leurs guides de montage et leurs fichiers ESPHome |
| [aqara-fp2-esphome](https://github.com/hess0ul/aqara-fp2-esphome/blob/main/README.fr.md) | les deux Aqara FP2 (7 et 8) flashés en ESPHome |
| [home-assistant-config](https://github.com/hess0ul/home-assistant-config/blob/main/README.fr.md) | la carte du plan et les automatisations de lumière |

## ⚠️ Limites connues

- **Le WC et la salle de bain se confondent.** Leurs radars voient à travers la cloison. C'est le défaut principal de l'installation.
- **Un radar voit à travers les cloisons fines et les portes ouvertes.** Chaque pièce demande un réglage, et il ne suffit pas toujours.
- **Les FP2 voient des reflets** dans la baie vitrée et sur le métal.
- **Le plafonnier Zigbee du couloir décroche du réseau** plusieurs fois par jour, sans cause trouvée.
- **Trois capteurs sur huit ne sont pas encore posés** : le fond du couloir et les deux chambres.

Chaque dépôt détaille ses propres limites et ce qui pourrait les corriger.

## 🔬 Pour aller plus loin

<details>
<summary><b>Comment tout s'assemble</b></summary>

```mermaid
flowchart LR
  R["Radars LD2410C / LD2450<br/>boîtiers imprimés"] -- ESPHome --> HA["Home Assistant"]
  F["Aqara FP2"] -- ESPHome --> HA
  HA -- "automatisations par pièce" --> L["💡 Lumières"]
  HA -- "carte du plan" --> U["Tableau de bord"]
```
</details>

<details>
<summary><b>Les choix valables partout</b></summary>

- **Des radars plutôt que des détecteurs de mouvement.** Un radar voit aussi quelqu'un d'assis sans bouger.
- **Le bon radar au bon endroit.** LD2410C là où l'on reste immobile, LD2450 dans les passages, FP2 pour la grande pièce ouverte.
- **L'électronique là où il y a une prise.** En hauteur, un boîtier ne porte que le radar, relié par un câble à une carte posée plus bas.
- **Chaque réglage dans Home Assistant.** Seuils et zones se règlent sans reflasher.
</details>

<details>
<summary><b>La suite</b></summary>

- Monter le fond de couloir et les deux chambres.
- Déplacer le capteur de la salle de bain pour qu'il ne voie plus le WC.
</details>
