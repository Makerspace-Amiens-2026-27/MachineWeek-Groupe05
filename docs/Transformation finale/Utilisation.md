---
layout: default
title: Utilisation
parent: Transformation finale
nav_order: 2
---

# Utilisation du mini-transpalette

Après avoir conçu et imprimé les différentes pièces du mini-transpalette, nous sommes passés à la programmation de ses déplacements. Pour cela, nous avons utilisé le G-code, un langage permettant de transmettre des instructions de mouvement à la fraiseuse CNC VEVOR 3018.

## Programme

Afin de commander le mini-transpalette, nous avons préparé un programme G-code avec Kiri:Moto.

Le programme complet utilisé pour commander le mini-transpalette est disponible ci-dessous :

<pre style="background-color: #999494;
            color: #000000;
            padding: 15px;
            border-radius: 8px;
            overflow-x: auto;">
<code>
; PRISE ET DEPOSE DE 2 PALETTES PAR LE DESSOUS (fourche)
; Zero XY au milieu, Z0 = point le plus haut
; LIMITES : Z de 0 a -34.6 | X de -126 a 127 | Y de 100 a -80
; Z0 = fourche en haut (vide ou palette soulevee) | Z-34.6 = bas (sous la palette, sur la table)
; Z-27 = niveau de pose de la palette 2 sur la palette 1

; Initialisation
G21 ; mm
G90 ; absolu
G17 ; plan XY

; Depart en haut
G1 Z0 F300
G1 X0 Y0 F8000

; --- PRISE PALETTE 1 ---
; Fourche vide : on reste en haut et on passe cote +Y
G1 Y90 F8000
G1 X-100 F8000

; Descendre sous la palette
G1 Z-34.6 F300

; Entrer sous la palette : de +Y vers -Y (lent)
G1 Y60 F300

; Soulever la palette au maximum, pour qu'elle ne traine pas
G1 Z0 F200

; --- DEPLACEMENT en X, palette soulevee ---
G1 X100 F1000

; --- DEPOSE PALETTE 1 (sur la table) ---
G1 Z-34.6 F200

; Sortir de sous la palette : de -Y vers +Y (lent)
G1 Y90 F300

; Fourche vide : remonter tout en haut
G1 Z0 F300

; --- PRISE PALETTE 2 ---
; Fourche vide : on revient en X par le cote +Y, en haut,
; sans passer au-dessus de la palette 1 posee
G1 X-100 F8000
G1 Y60 F8000

; Descendre sous la palette 2
G1 Z-34.6 F300

; Entrer sous la palette 2 : de +Y vers -Y (lent)
G1 Y20 F300

; Soulever la palette au maximum, pour qu'elle ne traine pas
G1 Z0 F200

; --- DEPLACEMENT en X, palette soulevee ---
G1 Y80 F1000
G1 X100 F1000

; --- DEPOSE PALETTE 2 (sur la palette 1) ---
G1 Z-27 F200

; Sortir de sous la palette : de -Y vers +Y (lent)
G1 Y90 F300

; Fourche vide : remonter tout en haut
G1 Z0 F300

; Retour au centre
G1 X0 F8000
G1 X0 Y0 F8000
</code>
</pre>


<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Bilan
  </p>

  <p style="margin: 0;">
    Nous avons ainsi détourné l'utilisation initiale de la fraiseuse CNC pour en faire un mini-transpalette commandé par G-code. Ce travail nous a permis de comprendre comment associer la conception 3D, l'impression 3D et la programmation pour réaliser un système mécanique fonctionnel.
  </p>
</div>
