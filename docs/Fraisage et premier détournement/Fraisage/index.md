---
layout: default
title: Fraisage de la mousse
parent: Fraisage et premier détournement
has_children: true
---

# Fraisage de la mousse

Après avoir découvert la conception 3D et les différentes techniques de fabrication numérique, nous avons fraisé un morceau de mousse.

Pour mettre en pratique les connaissances, nous avons réalisé deux exercices de fraisage dans un morceau de mousse. Ces premières manipulations nous ont permis de découvrir les possibilités de la machine et de mieux comprendre les différentes étapes nécessaires à la fabrication d'une pièce.

## Le fraisage d'un cœur dans la mousse

Pour notre premier exercice pratique, nous avons réalisé un cœur dans un morceau de mousse.

L'objectif était de découvrir concrètement le fonctionnement de la fraiseuse et de comprendre comment elle pouvait suivre un parcours programmé pour donner une forme précise à un matériau.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
Différentes étapes
</p>

<p style="margin: 0;">
Nous avons donc décider de représenter un cœurn de 28x28mm. Pour cela, nous avons du réaliser plusieurs codes en G-Code. Au bout de plusieurs tentatives, nous avons trouvé un code fonctionnant.
</p>

</div>

**Voici le G-code réalisés et fonctionnant :**

<pre style="background-color: #999494;
            color: #000000;
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;">
<code>
; Position de depart
G0 Z0
G0 X-20 Y10

; Descendre
G1 Z-9.9 F150

; Partie gauche du coeur
G1 X-27 Y17 F600
G1 X-27 Y21
G1 X-25 Y24
G1 X-22 Y26
G1 X-18 Y26
G1 X-14 Y24
G1 X-10 Y20

; Partie droite du coeur
G1 X-6 Y24
G1 X-2 Y26
G1 X2 Y26
G1 X5 Y24
G1 X7 Y21
G1 X7 Y17
G1 X5 Y13

; Partie basse
G1 X0 Y7
G1 X-10 Y-3
G1 X-20 Y7
G1 X-27 Y17

; Remonter
G0 Z0
G0 X0 Y0
</code>
</pre>

Voici la vidéo de la création :
<video controls src="../../assets/videos/Coeur.mp4" title="Fraisage du coeur"></video>

## La création d'un dôme dans la mousse

Nous avons commencé par concevoir notre dôme sur Fusion 360. Cette étape nous a permis de définir précisément sa géométrie et ses dimensions.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">Caractéristiques</p>

<p style="margin: 0;">
- Diamètre à la base : 30 mm.
</p>
<p style="margin: 0;">
- Hauteur : 15 mm.
</p>

</div>

![alt text](../../assets/images/Plandome.png)

<iframe
    src="https://a360.co/4jUIdsc"
    width="100%"
    height="500"
    allowfullscreen
    frameborder="0">
</iframe>

Une fois le modèle 3D terminé, nous l'avons importé dans Kiri:Moto afin de générer le G-Code pour son usinage sur la fraiseuse CNC VEVOR 3018.

**Voici la méthode utilisée pour importer le modèle, configurer les paramètres d'usinage**

*[Insérer ici les captures d'écran et les explications des différentes étapes de génération du G-code avec Kiri:Moto.]*

Le programme G-code généré pour réaliser le dôme est disponible ci-dessous au format PDF.

<details>
<summary style="cursor: pointer; font-weight: bold; color: #0e8a30;">
    Consulter les lignes de G-code
</summary>
<br>
<iframe
    src="../../assets/data/Programme.pdf"
    width="100%"
    height="600px"
    style="border: 1px solid #ddd; border-radius: 6px;">
</iframe>
</details>

Voici ensuite la simulation puis la réalisation de ce dôme :

<video controls src="../../assets/videos/Enregistrementdecran.mp4" title="Simulation"></video>
<video controls src="../../assets/videos/Realisationdome.mp4" title="Réalisation du dôme"></video>

## Bilan de cette initiation

Ces deux exercices nous ont permis de découvrir concrètement le fonctionnement d'une fraiseuse CNC et de mettre en pratique les premières connaissances acquises sur la machine.

La réalisation du cœur nous a permis de nous familiariser avec le principe du fraisage, tandis que la création du dôme nous a permis d'aborder l'usinage de formes en volume.

Nous avons ainsi pu comprendre les différentes étapes qui permettent de passer d'un modèle numérique à une pièce physique, en utilisant une machine pilotée par G-code.

Cette initiation constitue une étape importante pour la suite de notre projet. En effet, nous souhaitons détourner cette même fraiseuse de son utilisation initiale afin de la transformer en manipulateur d'objets.

La connaissance de ses déplacements, de son fonctionnement et de ses possibilités mécaniques sera donc essentielle pour concevoir et programmer notre futur système.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">À retenir</p>

<p style="margin: 0;">Cette initiation nous a permis de prendre en main la fraiseuse CNC VEVOR 3018 à travers deux réalisations : un cœur et un dôme usinés dans de la mousse. Ces exercices nous ont donné les premières bases nécessaires pour comprendre et exploiter les déplacements de la machine dans le cadre de notre projet de manipulateur d'objets.</p>

</div>
