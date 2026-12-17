---
layout: default
nav_order: 7
title: Transformation finale
has_children: true
---

# Transformation finale

Après les premiers essais de détournement de la fraiseuse CNC, nous avons poursuivi notre projet en développant un système capable de déplacer et de transporter des objets. Notre idée était de transformer la fraiseuse VEVOR 3018 en un mini transpalette, en exploitant ses trois axes de déplacement.

Pour réaliser cette transformation, nous avons conçu et imprimé en 3D les différents éléments mécaniques, notamment le module de déplacement et la palette. Nous avons ensuite préparé le programme G-code permettant de commander les mouvements de la machine.

Voici l'architecture globale :

```mermaid
graph LR
    A["Programme de déplacement"] -->|Câble| B["Mini-transpalette"]
    C["Support / Châssis"] --> B
    B --> D["Déplacement sur les axes"]
    B --> E["Transport d'objet"]
```
