---
layout: home
nav_order: 1
title: Accueil
permalink: /
---

# Projet Fraise

## Bienvenue sur notre projet !

Nous sommes une équipe de 5 étudiants en Bachelor Agritec. Dans le cadre de notre formation, nous participons à une semaine de projet au MakerSpace Amiens, aux côtés d'étudiants en Bachelor de UniLaSalle.

<div style="border: 1px solid #f0d66b; border-left: 5px solid #e5b900; border-radius: 6px; padding: 15px; margin: 20px 0; background-color: #fff;">

  <p style="color: #c9a500; font-weight: bold; margin: 0 0 8px 0;">
    Objectif global
  </p>

  <p style="margin: 0;">
    Durant cette semaine, nous travaillons autour de la fabrication numérique et de la programmation d'une fraiseuse à commande numérique (CNC).
    </p>
    <p style="margin: 0;">
    Notre mission est de découvrir le fonctionnement de cette machine, d'apprendre à la maîtriser et de concevoir une nouvelle application en détournant son utilisation initiale.
  </p>

</div>

À travers ce projet, nous mettons en commun nos compétences, nos idées et notre créativité pour concevoir un prototype fonctionnel.

Sur cette page, vous pourrez suivre notre démarche, découvrir nos objectifs, notre équipe, les différentes étapes de réalisation ainsi que le résultat final.

[Notre dépôt GitHub]({{ site.gh_edit_repository }}){: .btn .btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[Les consignes et étapes du projet](https://doc.makerspace-amiens.fr/workshops/machine-week/){: .btn .fs-5 .mb-4 .mb-md-0 }




## Le projet en 3D

<iframe src="{{ '/assets/models/fraiseuse-traceuse-3d.html' | relative_url }}"
  title="Fraiseuse CNC équipée d’un porte-crayon"
  style="width:100%;height:600px;border:0;border-radius:12px"
  loading="lazy"></iframe>

<iframe src="{{ '/assets/models/fraiseuse-accueil-3d.html' | relative_url }}"
  title="Fraiseuse CNC équipée d’un porte-crayon"
  style="width:100%;height:600px;border:0;border-radius:12px"
  loading="lazy"></iframe>

{% include model3d.html src="assets/models/Otto.glb" alt="Modèle 3D du robot Otto" %}

{: .a_modifier }
> Exportez votre assemblage au format **GLB** (glTF binaire) depuis Onshape
> (clic droit sur l'onglet de l'assemblage > Exporter), placez-le dans `docs/assets/models/`,
> remplacez `Otto.glb` ci-dessus par le nom de votre fichier, puis supprimez `Otto.glb`.
> Gardez le fichier sous **25 Mo**.

## Poster

![Poster du projet](assets/images/poster.jpg)

{: .a_modifier }
> Remplacez `docs/assets/images/poster.jpg` par votre poster (image de moins de **2 Mo**).

## Vidéo

<video src="assets/images/intro_amiens.mp4" controls title="Présentation du projet" style="width: 100%;"></video>

{: .a_modifier }
> Remplacez `docs/assets/images/intro_amiens.mp4` par votre vidéo :
> - 1 min 30 au format vertical ;
> - présentation du projet, fonctionnement, vues du prototype, conclusion ;
> - moins de **25 Mo** (exportez en 720p, par exemple avec HandBrake).
>
> Voir [Créer le poster et la vidéo de présentation](https://doc.makerspace-amiens.fr/workshops/methodologie-de-projet/tutorials/poster-video-presentation/).


[Les consignes et étapes du projet](LIEN_ONSHAPE){: .btn .fs-5 .mb-4 .mb-md-0 }