---
layout: default
title: Conception
parent: Transformation finale
nav_order: 1
---

# Conception du mini-transpalette

Pour transformer notre fraiseuse CNC VEVOR 3018 en mini-transpalette, nous avons conçu un nouvel élément mécanique sur la machine. L'objectif était de créer un système capable de se déplacer sur les trois axes de la fraiseuse et de transporter de petits objets.

<iframe src="{{ '/assets/models/fraiseuse-fourche-3d.html' | relative_url }}"
  title="Fraiseuse CNC équipée d’un porte-crayon"
  style="width:100%;height:600px;border:0;border-radius:12px"
  loading="lazy"></iframe>
  <p style="margin-top: -8px;">
<i>Généré grace à Claude ai, version : Sonnet 5.5</i>
</p>

## Modélisation sur Fusion 360

Nous avons commencé par réaliser la conception des différentes pièces en 3D à l'aide de Fusion 360.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Les pièces réalisées
  </p>

  <p style="margin: 0;">
    - Le module de déplacement
  </p>
  <p style="margin: 0;">
  - La palette
  </p>
</div>

Nous avons adapté les dimensions du module afin qu'il puisse être monté sur la fraiseuse VEVOR 3018.

Voici le plan et le modèle 3D du module :

![Plan fourche](../assets/images/Planfourche.png)
<iframe
    src="https://a360.co/3Wt5SrQ"
    width="100%"
    height="500"
    allowfullscreen
    frameborder="0">
</iframe>

Voici le plan et le modèle 3D de la palette :

![Plan palette](../assets/images/Planpalette.png)
<iframe
    src="https://a360.co/4jPOZzb"
    width="100%"
    height="500"
    allowfullscreen
    frameborder="0">
</iframe>

## Fabrication par impression 3D

Une fois les modèles terminés, nous avons exporté les pièces pour les imprimer zn 3D.

Le module de déplacement et la palette ont ensuite été imprimés séparément. Cette méthode nous a permis de fabriquer des éléments adaptés à notre projet, tout en pouvant les modifier facilement si des ajustements étaient nécessaires.

## Assemblage des éléments

Après l'impression, nous avons assemmonté le module sur la fraiseuse.

La palette est elle, posée sur le support afin d'être déplacée.

<img src="../assets/images/Transpaletteassemble.jpeg"
     alt="Mesures"
     style="width: 500px;">

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Préparation à l'utilisation
  </p>

  <p style="margin: 0;">
    Une fois la partie mécanique conçue et assemblée, nous avons préparé la commande de la machine. Pour cela, nous avons utilisé Kiri:Moto afin de créer le programme G-code.
  </p>
</div>
