---
layout: default
nav_order: 2
title: Objectifs du projet
---

# Objectifs du projet

## Le contexte

Dans le cadre de notre Bachelor Agritec, nous participons à une semaine de projet collaboratif au MakerSpace Amiens. Cette semaine nous permet de travailler avec les étudiants de cette structure autour d'un projet commun faisant appel à différentes compétences techniques.

L'objectif de cette expérience est de nous faire découvrir les outils de fabrication numérique et de nous confronter à un projet concret mêlant conception mécanique, électronique, programmation et fabrication.

Nous avons choisi de détourner l'utilisation initiale d'une fraiseuse CNC afin de lui donner une nouvelle fonction : la transformer en manipulateur d'objets capable de saisir, déplacer et déposer des éléments à différents endroits.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">Machine utilisée</p>

<p style="margin: 0;">
Nous travaillons sur une fraiseuse CNC VEVOR 3018. Cette machine dispose de trois axes de déplacement (X, Y et Z), initialement conçus pour déplacer une broche de fraisage et réaliser des opérations d'usinage à partir d'instructions informatiques appelées G-code.
<img src="assets/images/Fraiseorigine.jpeg" alt="Axe" style="width: 500px;">
</p>

</div>

Notre idée consiste à exploiter les capacités de déplacement de cette machine pour réaliser des opérations de manipulation, en remplaçant son outil de fraisage par un système de préhension adapté.

<iframe src="{{ '/assets/models/fraiseuse-fourche-3d.html' | relative_url }}"
  title="Fraiseuse CNC équipée d’un porte-crayon"
  style="width:100%;height:600px;border:0;border-radius:12px"
  loading="lazy"></iframe>
  <p style="margin-top: -8px;">
<i>Généré grace à Claude ai, version : Sonnet 5.5</i>
</p>

## Nos objectifs

Notre travail se déroule en plusieurs étapes :

- **Découvrir la machine :** identifier ses différents composants, comprendre son fonctionnement et étudier ses caractéristiques techniques.
- **Prendre en main la fraiseuse :** apprendre à piloter ses axes, définir le point zéro et utiliser les commandes G-code.
- **Réaliser une première fabrication :** concevoir une pièce et la fraiser dans de la mousse afin de vérifier notre maîtrise de la machine.
- **Imaginer un détournement :** étudier les possibilités de transformation de la fraiseuse en manipulateur d'objets.
- **Concevoir le système de préhension :** imaginer et fabriquer un dispositif capable de saisir et de relâcher des objets, pouvant être installé sur l'axe Z.
- **Adapter la commande de la machine :** exploiter les déplacements des axes X, Y et Z pour positionner le système de préhension.
- **Développer une programmation adaptée :** utiliser Python pour générer les instructions G-code permettant de réaliser les déplacements et organiser les différentes étapes de manipulation.
- **Tester et améliorer le prototype :** vérifier la capacité du système à saisir, déplacer et déposer des objets, puis corriger les éventuels problèmes rencontrés.
- **Présenter le résultat :** réaliser une démonstration du manipulateur et documenter les différentes étapes de sa conception.

## Le cahier des charges

### 1. Présentation du besoin

Le projet consiste à transformer une fraiseuse CNC VEVOR 3018 en un manipulateur d'objets à trois axes.

La machine devra être capable de se déplacer dans son espace de travail afin de récupérer un objet à un emplacement défini, de le transporter et de le déposer à un autre emplacement.

Pour cela, la broche de fraisage sera remplacée par un dispositif de préhension adapté à la manipulation d'objets.

### 2. Les fonctions principales

Le système devra répondre aux fonctions suivantes :

| Référence | Fonction attendue |
|---|---|
| FP1 | Se déplacer sur les trois axes X, Y et Z. |
| FP2 | Atteindre une position de prise définie. |
| FP3 | Saisir un objet à l'aide d'un dispositif de préhension. |
| FP4 | Maintenir l'objet pendant son déplacement. |
| FP5 | Transporter l'objet vers une position définie. |
| FP6 | Reposer l'objet à son emplacement de destination. |
| FP7 | Répéter une séquence de manipulation programmée. |

### 3. Les contraintes techniques

Le développement du manipulateur doit respecter plusieurs contraintes :

**Contraintes mécaniques :**
- Conserver la structure d'origine de la fraiseuse CNC.
- Utiliser les déplacements existants des axes X, Y et Z.
- Concevoir un système de préhension compatible avec le support de la broche.
- Limiter le poids du dispositif afin de ne pas surcharger les axes.
- Assurer une fixation suffisamment rigide pour éviter les mouvements parasites.

**Contraintes électroniques :**
- Réutiliser autant que possible l'électronique de commande existante.
- Assurer le pilotage du dispositif de préhension.
- Garantir une alimentation électrique adaptée aux différents composants.
- Éviter les modifications qui pourraient endommager la machine.

**Contraintes informatiques :**
- Utiliser le G-code pour commander les déplacements de la machine.
- Développer un programme Python permettant de générer ou d'organiser les instructions nécessaires.
- Définir des positions de prise et de dépose.
- Assurer un enchaînement cohérent des différentes étapes de manipulation.

**Contraintes de sécurité :**
- Éviter les collisions entre le système de préhension, la machine et les objets.
- Limiter les risques de chute des objets pendant leur transport.
- Prévoir un moyen d'arrêter la machine en cas de problème.
- Effectuer les premiers essais à vitesse réduite et dans un environnement dégagé.

### 4. Les critères de réussite

Le prototype sera considéré comme fonctionnel s'il est capable de :

- Se déplacer correctement sur les trois axes.
- Atteindre des positions de manipulation définies.
- Saisir un objet sans le détériorer.
- Maintenir l'objet pendant son déplacement.
- Le transporter jusqu'à une nouvelle position.
- Le déposer sans intervention manuelle.
- Réaliser une séquence complète de manipulation à partir d'un programme informatique.

### 5. Les limites du projet

Le projet étant réalisé sur une durée limitée à une semaine, nous cherchons avant tout à obtenir un prototype fonctionnel permettant de démontrer le principe de manipulation.

Nous ne cherchons pas à développer un robot industriel, mais à montrer qu'une machine de fabrication numérique peut être détournée de son utilisation initiale pour répondre à un nouveau besoin.

Le choix des objets manipulés, leur poids, leurs dimensions et le type de préhenseur dépendront des capacités réelles de la machine et des essais réalisés.

### 6. Diagramme Fast

```mermaid
graph LR
    A["Commander le déplacement"] --> B["Déplacer le mini-transpalette"]
    B --> C["Se déplacer en avant / arrière"]
    B --> D["Se déplacer à gauche / droite"]
    B --> E["Transporter une charge"]
```

## Le résultat attendu

À la fin de cette semaine, nous souhaitons disposer d'un prototype fonctionnel de manipulateur d'objets basé sur la fraiseuse CNC VEVOR 3018.

Ce prototype devra démontrer qu'il est possible de détourner une machine initialement destinée à l'usinage pour effectuer des opérations simples de manutention.

Nous devrons également être capables d'expliquer les choix techniques réalisés, de présenter le fonctionnement mécanique et électronique du système, d'expliquer le programme utilisé et de documenter notre démarche afin de permettre à d'autres personnes de comprendre et éventuellement de reproduire notre projet.

<div style="border: 1px solid #f06b6b; border-left: 5px solid #e50000; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

<p style="color: #c90000; font-weight: bold; margin: 0 0 8px 0;">Pour résumer</p>

<p style="margin: 0;">Notre objectif est de transformer une fraiseuse CNC en un manipulateur d'objets capable de saisir, déplacer et déposer des éléments grâce à ses trois axes de déplacement et à un système de préhension conçu par nos soins. Ce projet nous permet de mettre en pratique des compétences en mécanique, électronique, programmation et fabrication numérique, tout en expérimentant le détournement d'une machine existante.</p>

</div>