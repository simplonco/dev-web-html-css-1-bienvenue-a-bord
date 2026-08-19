---
title: "HTML & CSS 1 : Bienvenue à bord"
description: "Intégrer la maquette d'une page d'accueil basique en version mobile et ordinateur."
show_toc: true
---

## Objectifs

- Réaliser l'intégration HTML/CSS de la maquette d'une page basique
- Découvrir et mettre en application les notions suivantes :
  - **Sémantique HTML**
  - Le _**box model**_
  - Les _**display flex et grid**_
  - Le _**responsive design**_
  - Les **variables CSS**

## Introduction

Une de tes missions en tant que développeur web sera l'assemblage de code HTML et CSS pour réaliser la mise en page web d'une maquette. C'est ce que tu peux appeler « réaliser l'intégration front-end ». C'est le sujet de cette première ressource.

## Bienvenue à bord !


Si tu démarres ton apprentissage des langages HTML et CSS, tu dois penser à la lecture des objectifs que ta mission ne va pas être une mince affaire. Rassure-toi : tu as à ta disposition un ensemble de ressources, d'explications et de conseils disponibles dans des ressources complémentaires. Tu trouveras les liens et leur utilisation au gré de ce contenu.
Ainsi, en suivant ces ressources "ressources", tu trouveras des exercices corrigés très utiles pour le challenge de cette ressource principale. Tu peux bien évidemment te lancer directement dans la réalisation du challenge si tu t'en sens capable.

Pour être au plus proche des conditions réelles que tu rencontreras dans tes missions quotidiennes, le challenge de cette ressource t'est proposé sous forme de « brief web-design ». 

Le voici.


## Le brief

> Hello,
> 
> La journée démarre avec une bonne nouvelle : le client vient de valider la maquette de son projet web ! 
> Tu peux démarrer l'intégration de la page d'accueil pendant que nous finalisons les autres planches.
> Pour rappel, comme discuté lors de la dernière réunion, le client souhaiterait que son mini site s'adapte correctement sur mobile et sur écran d'ordinateur standard.
> Voici la maquette en question.

![Maquette Welcome on board](images/maquette.jpg)

> Quelques précisions si besoin.
> - **La couleur principale** : le client aura sans doute besoin de pouvoir la changer facilement pour l'adapter à sa charte graphique. Actuellement c'est un violet dont le code hex est : **#A306B6**.
> - La page est sur fond blanc et les articles sur fond gris dont le code hex : **#D9D9D9**.
> - Cela ne se voit pas forcément bien au premier coup d'œil, mais pour les deux versions, le `header` sur fond violet (qui contient la barre de navigation et le titre « Welcome on board! ») prend la moitié de la fenêtre en hauteur. Essaie de le respecter si tu peux 😉.
> - **Pour la typo** : ont été validées les deux *Google fonts* suivantes :
>   - Titres de niveau 1, 2 et 3 : **Montserrat**
>   - Paragraphes et liens de navigation : **Source sans 3**
> - Pour les deux tailles d'écran, tu peux utiliser **992px** comme point de rupture, ça fera l'affaire !
> 
> Tu trouveras les images utilisées ainsi que les deux versions de la maquette en pièce jointe.
> Bon courage et bonne journée 🙂,
> 
> L'équipe design.
> [Télécharger les images ⬇](https://github.com/WildCodeSchool/quest-material-html-css-1/raw/main/html-css-quest-welcome-on-board-material.zip)

## Le debrief

Garde ce message sous la main, il contient des informations précieuses. 
Regardons maintenant ce dont nous avons besoin et comment réaliser cette mission.


### Préparer ton environnement de travail

> Tu es libre de faire à ta manière, cette section n'est qu'une proposition.
> Mais accordons-nous sur un point. À chaque fois que tu vas travailler sur un projet (une ressource, un atelier ou un vrai projet), tu dois ranger tes fichiers dans des dossiers séparés pour ne pas te mélanger. Le but étant de pouvoir les retrouver facilement (pour toi et les personnes avec qui tu travailles). 

Voici quelques étapes basiques pour t'organiser.
- Crée un dossier _**ressource-bienvenue-à-bord**_ (ou tout autre nom de ton choix)  que tu retrouveras facilement dans l'arborescence de tes documents.
- Télécharges-y les images fournies dans le brief (qu'il faudra décompresser).
- Au même emplacement, crée un autre dossier _**integration-welcome-on-board**_ (par exemple). C'est dans ce dossier que résideront les fichiers HTML et CSS du mini-site.
- Enfin, **ouvre ton IDE sur ce dernier dossier**.


Voici une première ressource à suivre si tu n'as jamais utilisé d'éditeur de code (IDE).
[Installer et utiliser Visual Studio Code](https://github.com/simplonco/dev-web-installer-et-utiliser-visual-studio-code)

### Les bases pour démarrer

Pour t'assurer d'avoir les bonnes bases, tu peux te pencher sur les ressources traitant du HTML et notamment celle présentant comment structurer correctement une page grâce aux balises sémantiques.
- [HTML - Chapitre 1 \| Introduction au HTML](https://github.com/simplonco/dev-web-html-chapitre-1-introduction-au-html)
- [HTML - Chapitre 2 \| What's in your `<head>` ?](https://github.com/simplonco/dev-web-html-chapitre-2-whats-in-your-head)
- [HTML - Chapitre 3 \| L'écrit sous toutes ses formes](https://github.com/simplonco/dev-web-html-chapitre-3-lecrit-sous-toutes-ses-formes)
- [HTML - Chapitre 4 \| Les liens hypertexte](https://github.com/simplonco/dev-web-html-chapitre-4-les-liens-hypertexte)
- [HTML - Chapitre 5 \| Structure et sémantique](https://github.com/simplonco/dev-web-html-chapitre-5-structure-et-semantique)

Tu peux ensuite faire de même en découvrant les fondamentaux du CSS grâce à la ressource suivante.

- [CSS 1 : Introduction](https://github.com/simplonco/dev-web-css-1-introduction)

Enfin, après ton **IDE**, le deuxième outil indispensable pour intégrer correctement et confortablement une page web est logé dans ton navigateur. C'est l'inspecteur.

- [CSS 2 : Inspecteur](https://github.com/simplonco/dev-web-css-2-inspecteur)



### Boîtes, alignements, grilles et tailles d'écran

Bien, revenons à notre projet et entrons un peu plus dans le vif du sujet.
Voici les premières questions que tu peux te poser en regardant la maquette :
1. Quels différents blocs composent la page ?
2. Avec quelles balises HTML je vais délimiter et identifier ces blocs ? 
3. Quelles propriétés CSS me permettront de positionner facilement ces différents éléments ?

Tu te rendras vite compte qu'il existe souvent plusieurs réponses à ces questions et donc autant de solutions pour intégrer une maquette. Chaque piste et solution aura des qualités et probablement des défauts. C'est avec l'expérience que le développeur bonifie ses intégrations et favorise certains choix. Cependant, certaines règles sont communes à toutes les bonnes solutions :
- Respecter les bonnes pratiques d'utilisation des balises HTML.
- Écrire un code facilement lisible et modifiable par d'autres développeurs.


#### About

Réalise d'abord la section « **About** » : c'est la plus "simple". 
Tu peux apprendre dans la ressource suivante, entre autres, les rôles des propriétés CSS _**margin**_, _**padding**_ et les rudiments des affichages _**bloc**_ et _**inline**_. Cela t'aidera à réaliser cette partie.

- [CSS 3 : Box model](https://github.com/simplonco/dev-web-css-3-box-model)

#### Header et barre de navigation

Poursuis tes lectures en découvrant l'affichage _**flex**_ grâce à la ressource du même nom qui t'aidera de monter la partie _**header**_.

- [CSS 4 : Flexbox](https://github.com/simplonco/dev-web-css-4-flexbox)

#### Les articles

Passons à la section des articles. 
C'est l'occasion d'apprendre un type affichage un peu plus compliqué mais très puissant : le _**display grid**_.


- [CSS 5 : Grid](https://github.com/simplonco/dev-web-css-5-grid)

#### Le responsive

Tu te souviens du brief. Le client souhaite que son site s'affiche correctement sur mobile et sur ordinateur. Pour gérer cette contrainte devenue obligatoire pour tous les sites modernes, tu peux t'appuyer sur la ressource traitant du _**Responsive design**_ et découvrir les _**media queries**_.

- [CSS 6 : Responsive Design & Media queries](https://github.com/simplonco/dev-web-css-6-responsive-design-media-queries)

#### Lectures complémentaires

Pour finir, voici quelques ressources supplémentaires qui complèteront toutes ces premières notions. 


- [CSS 7 : Les variables](https://github.com/simplonco/dev-web-css-7-les-variables)
- [CSS 8 : Animations](https://github.com/simplonco/dev-web-css-8-animations)
- [CSS 5 : Grid](https://github.com/simplonco/dev-web-css-5-grid)

La ressource traitant des variables CSS te permettra très certainement de remplir une autre demande du client : « *pouvoir changer facilement la couleur principale pour l'adapter à sa charte graphique* ».


## Challenge

Publie ta solution sur [https://codesandbox.io](https://codesandbox.io/) dans un sandbox "simple", et partage le lien en guise de solution au challenge.
![Create a Sandbox](images/codesandbox.png)

<div class="alert-info" markdown="1">

### Les outils du développeur : conseils et tutoriels

Des ressources pour découvrir comment fonctionne la plateforme [Codesandbox.io](https://codesandbox.io/).
- Créer un Sandbox
- Faire un **Fork**
- Publier et partager un Sandbox

</div>


### Critères de validation

- [ ] La mise en page est conforme à la maquette et au brief donné.
- [ ] Un point de rupture permet de distinguer la version mobile de la version ordinateur.

---

[Voir la solution](solution){:.alert-info}
