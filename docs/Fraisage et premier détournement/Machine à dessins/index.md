---
layout: default
title: Machine à dessins
parent: Fraisage et premier détournement
has_children: true
---

# Détournement de la fraiseuse : du fraisage au dessin

Après avoir découvert le fonctionnement de la fraiseuse CNC et réalisé nos premiers exercices de fraisage dans de la mousse, notre objectif était de détourner la fraiseuse de sa fonction initiale d'usinage pour lui permettre de réaliser des dessins sur une feuille de papier :

<iframe src="{{ '/assets/models/fraiseuse-traceuse-3d.html' | relative_url }}"
  title="Fraiseuse CNC équipée d’un porte-crayon"
  style="width:100%;height:600px;border:0;border-radius:12px"
  loading="lazy"></iframe>
  <p style="margin-top: -8px;">
<i>Généré grace à Claude ai, version : Sonnet 5.5</i> </p>

## Conception du support de stylo sur Fusion 360

Pour cela, nous avons imaginé un système permettant de remplacer la fraise par un stylo, tout en conservant les déplacements des trois axes de la machine. La première étape a consisté à concevoir un support permettant d'installer un stylo à la place de la fraise. Nous avons utilisé Fusion 360 pour modéliser une pièce cylindrique adaptée au support de la machine.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
Le principe
</p>

<p style="margin: 0;">
- Créer un cylindre aux dimensions adaptées à l'emplacement de la fraise.
</p>
<p style="margin: 0;">
- Réaliser un trou central permettant d'insérer le stylo.
</p>
<p style="margin: 0;">
- Prévoir des dimensions permettant de maintenir correctement le stylo.
</p>
<p style="margin: 0;">
- Adapter la géométrie de la pièce pour qu'elle puisse être installée sur la machine.
</p>
</div>

Voici la pièce réalisée :

![alt text](../../assets/images/Portestylo.png)
<iframe
    src="https://a360.co/4g9jLC6"
    width="100%"
    height="500"
    allowfullscreen
    frameborder="0">
</iframe>

## Fabrication et adaptation de la machine

Une fois le modèle 3D terminé, nous avons procédé à sa fabrication grâce à une imprimante 3D. Après fabrication, nous avons pu insérer le stylo dans le trou central et installer l'ensemble à la place de la fraise.

<img src="../../assets/images/Machinedessin.png"
     alt="Fixation"
     style="width: 500px;">

Nous avons ensuite positionné une feuille de papier sur la zone de travail de la machine.

## Premiers essais : dessin d'un carré et d'un cœur

Après l'installation du support, nous avons réalisé nos premiers essais de dessin.

Nous avons commencé par tracer un carré (de 30x30mm) afin de vérifier le bon fonctionnement du dispositif et la précision des déplacements.

**Voici le code pour le carré :**

<pre style="background-color: #999494;
            color: #000000;
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;">
<code>
Carré : 
G21
G90
G17
G94

; Aller au point de depart
G0 Z5
G0 X10 Y10

; Descendre le stylo
G1 Z0 F100

; Tracer le carre
G1 X40 Y10 F300
G1 X40 Y40
G1 X10 Y40
G1 X10 Y10

; Remonter le stylo
G0 Z5
</code>
</pre>

<video controls src="../../assets/videos/Carré.mp4" title="Title"></video>

Une fois ce premier essai réalisé, nous avons effectué un deuxième dessin : un cœur de 28x28mm.

Cette deuxième forme nous a permis de tester des trajectoires plus complexes, avec des changements de direction et des courbes.

**Voici le code pour le cœur :**

<pre style="background-color: #999494;
            color: #000000;
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;">
<code>
; Position de depart
G0 Z0
G0 X-20 Y10

; Descendre la mine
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

; Pointe du coeur
G1 X0 Y7
G1 X-10 Y-3
G1 X-20 Y7
G1 X-27 Y17

; Remonter la mine
G0 Z0
G0 X0 Y0

</code>
</pre>

<video controls src="../../assets/videos/dessincoeur.mp4" title="Title"></video>

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
Bilan
</p>

<p style="margin: 0;">
Cette première transformation de la fraiseuse nous a permis de passer d'une machine destinée à l'usinage à une machine capable de dessiner. Elle nous a montré qu'il était possible de remplacer son outil initial par un dispositif conçu spécialement pour une nouvelle fonction.
</p>
</div>