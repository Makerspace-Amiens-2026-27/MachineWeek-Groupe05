---
layout: default
nav_order: 8
title: Tests et résultats
---

# Tests et résultats

Après la conception des pièces sur Fusion 360, leur fabrication par impression 3D et la préparation du programme G-code avec Kiri:Moto, nous sommes passés à la phase de tests du mini-transpalette.

## Vérification du montage

Avant de lancer le programme, nous avons vérifié l'assemblage des différentes pièces imprimées en 3D.

Nous avons notamment contrôlé :
- La fixation du module de déplacement sur la machine.
- Le bon positionnement de la palette.
- La stabilité de l'ensemble.
- L'absence de gêne dans les déplacements de la machine.

<img src="assets/images/Transpaletteassemble.jpeg"
     alt="Mesures"
     style="width: 500px;">

## Tests des déplacements

Nous avons ensuite testé les déplacements du mini-transpalette à partir du programme G-code.

Les essais avaient pour objectif de vérifier les différentes directions de déplacement prévues dans notre diagramme FAST :

- **Avant / arrière :** vérifier le déplacement longitudinal.
- **Gauche / droite :** vérifier le déplacement latéral.
- **Déplacement combiné :** vérifier la coordination des mouvements sur plusieurs axes, si nécessaire.

Ces tests permettent de contrôler que les instructions du G-code correspondent bien aux mouvements attendus.

<video
    controls
    src="assets/videos/Videomarche.mp4"
    title="Vidéo des déplacements"
    style="width: 100%; max-width: 700px; height: auto; display: block; margin: auto;">
</video>

## Test du transport d'objet

Une fois les déplacements vérifiés, nous avons étudié la capacité du mini-transpalette à transporter un objet posé sur sa palette.

Ce test permet d'évaluer la stabilité de la charge pendant les déplacements et de vérifier que la conception mécanique répond à l'objectif initial du projet.

## Résultats et observations

Les différents essais nous ont permis d'observer le comportement du système et d'identifier les éventuels points à améliorer.

Les principaux critères d'évaluation étaient :
- Le bon fonctionnement des déplacements.
- La précision des mouvements commandés par le G-code.
- La stabilité du module et de la palette.
- La capacité à déplacer un objet sans le faire tomber.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Bilan
  </p>

  <p style="margin: 0;">
    La transformation de la fraiseuse CNC VEVOR 3018 en mini-transpalette nous a permis de détourner une machine initialement conçue pour l'usinage afin de lui donner une nouvelle fonction.
    
    Ce projet nous a fait travailler sur plusieurs domaines complémentaires : la conception 3D avec Fusion 360, la fabrication additive par impression 3D, la préparation du G-code avec Kiri:Moto et la commande des déplacements d'une machine CNC.
    
    Au-delà du résultat final, cette réalisation nous a permis de comprendre comment associer la conception mécanique et la programmation pour créer un système répondant à un objectif précis.
  </p>
</div>
