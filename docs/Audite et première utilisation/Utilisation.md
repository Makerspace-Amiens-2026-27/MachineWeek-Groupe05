---
layout: default
title: "Utilisation"
parent: Audite et première utilisation
nav_order: 2
---

# Première utilisation de la fraiseuse CNC

## Description générale

Après l'inspection et la remise en état de la machine, nous avons commencé à prendre en main la fraiseuse CNC.

Cette machine fonctionne grâce à trois axes de déplacement, appelés X, Y et Z. Ces trois axes permettent de positionner la fraise avec précision afin de réaliser différentes opérations.

<iframe src="{{ '/assets/models/fraiseuse-accueil-3d.html' | relative_url }}"
  title="Fraiseuse CNC équipée d’un porte-crayon"
  style="width:100%;height:600px;border:0;border-radius:12px"
  loading="lazy"></iframe>
  <p style="margin-top: -8px;">
<i>Généré grace à Claude ai, version : Sonnet 5.5</i>
</p>

## Principe de fonctionnement des trois axes

La fraiseuse possède trois axes de déplacement :

- **Axe X (gauche / droite) :** il permet de déplacer la fraise horizontalement de gauche à droite.
- **Axe Y (avant / arrière) :** il permet de déplacer le plateau vers l'avant et vers l'arrière.
- **Axe Z (haut / bas) :** il permet de déplacer la fraise verticalement, afin de régler sa hauteur par rapport à la pièce à travailler.

Chaque axe est entraîné par un moteur rotatif qui actionne une vis sans fin. Ce système transforme le mouvement de rotation du moteur en déplacement linéaire.

La fraise elle-même est entraînée en rotation par un petit moteur situé au-dessus de celle-ci. C'est cette rotation qui permet de réaliser l'usinage de la matière.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Caractéristiques techniques
  </p>

  <p style="margin: 0;">
  - Longueur du plateau : 30 cm.
  </p>
  <p style="margin: 0;">
  - Largeur du plateau : 18 cm.
  </p>
  <p style="margin: 0;">
  - Course de l'axe Z : 3,5 cm.
  </p>

</div>

## Commande et programmation

Lors de la première utilisation, nous avons utilisé la fraiseuse avec la télécommande.

Ensuite, nous avons utilisé la fraiseuse à l'aide d'instructions informatiques appelées G-code. Pour coder, nous avons utilisé Kiri:Moto

Ce langage permet de transmettre à la machine les déplacements à effectuer sur les axes X, Y et Z, ainsi que les différentes commandes nécessaires à son fonctionnement.

Lors de nos premiers essais, nous avons commencé à utiliser ce langage pour comprendre comment programmer les déplacements de la fraise et réaliser nos premières manipulations.

Cette prise en main constitue une étape indispensable pour la suite du projet, notamment pour concevoir et programmer notre futur détournement de la machine.

**Voici un des premiers G-code réalisés :**

<pre style="background-color: #999494;
            color: #000000;
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;">
<code>
G21 ; millimeters
G90 ; absolute coordinate
G17 ; XY plane
G94 ; units per minute feed rate mode
M3 S1000 ; Turning on spindle

; Go to safety height
G0 Z5

; Go to zero location
G0 X0 Y0
G0 Z0

; Create rectangle
G1 X0 Y0 F1000
G1 Y10
G1 X10
G1 Y0
G1 X0

; Turning off spindle
M5
</code>
</pre>

<video controls src="../assets/videos/utilisation.mp4" title="Première utilisation" style="width: 100%; max-width: 700px; height: auto;"></video>


<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Bilan
  </p>

  <p style="margin: 0;">
  Cette première utilisation nous a permis de découvrir le fonctionnement mécanique de la fraiseuse, de comprendre le rôle de ses trois axes et de nous familiariser avec la programmation en G-code.
  </p>
</div>