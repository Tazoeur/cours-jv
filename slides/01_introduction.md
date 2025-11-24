---
marp: true
theme: rose-pine
class:
    - dawn
footer: Guillaume Latour - Condorcet - 2025
paginate: true
math: mathjax
---
<style scoped>
p {
    font-size: 20px;
}
</style>
<style>
  .container {
    display: flex;
  }
  .col {
    flex: 1;
  }
</style>
<!-- header: Introduction -->
<!-- _header: '' -->
<!-- _paginate: false -->
<!-- _class: moon -->
# Introduction à une plateforme de jeux vidéo

![bg right:35% fit](../images/mario.png)
> _"Le développement de jeux vidéo est un mélange de science, d'art et de magie. C'est en expérimentant que l'on découvre ce qui fonctionne."_
> – Mark Cerny

---

## Objectifs

* Apprendre les concepts de base d'une plateforme de création de jeux video
* Gérer la conception de base d'un petit jeu vidéo en 2D
  * gestion des sprites et animation
  * déplacement d'un personnage
  * scrolling
  * création d'une map
  * collisions

---

## Ce que nous allons couvrir

* **Concepts de base** :
  * Introduction aux moteurs de jeu (ex: Unity, Godot, etc.).
  * Comprendre les sprites, les animations, et les tilesets.
  * Manipulation des objets et des scènes.

* **Développement pratique** :
  * Création d'un personnage et gestion de ses mouvements.
  * Mise en place d'un système de scrolling.
  * Création d'une map simple.
  * Gestion des collisions basiques.

---

## Ce que nous ne couvrirons pas

<div class="container">
  <div class="col">

* **[Game Design](https://www.youtube.com/playlist?list=PLc38fcMFcV_vToz9Nvc_YQTNH8hkIQ2uC)** :
  * Conception des mécaniques de jeu.
  * Équilibrage du gameplay.
  * Rédaction d'un _Game Design Document_.

* **Création artistique** :
  * Dessin et création de sprites.
  * Création d'assets audio.

</div><div class="col">

* **Aspects techniques avancés** :
  * Spatialisation du son.
  * Optimisation pour différentes plateformes.

* **Marketing et publication** :
  * Stratégies de vente et de distribution.
  * Gestion de communauté.

    </div>

</div>

---

## Evaluation

* Un projet qui respecte les objectifs définis plus tôt, avec
  * une démo _playtest_
  * une présentation axée sur la technique
* Seul ou avec un camarade
* Pas d'examen

---

## Ressources

* <https://develop.games/>
* <https://docs.godotengine.org/en/stable/getting_started/first_2d_game/index.html>
* <https://docs.godotengine.org/en/latest/community/tutorials.html>
* <https://github.com/godotengine/awesome-godot>
* <https://www.youtube.com/channel/UCxboW7x0jZqFdvMdCFKTMsQ/playlists>

---

Ce cours est une **introduction** au développement de jeux vidéo 2D.
Nous allons nous concentrer sur les **bases techniques** nécessaires pour créer un jeu **simple**, mais il est important de comprendre que la création d'un jeu complet implique bien plus que ce que nous verrons ici.

Prêt à commencer l'aventure ?

---
<!-- _paginate: false -->
<!-- _class: moon -->
<!-- _header: '' -->

# [develop.games](https://develop.games/#nav-game)

### **Quelles compétences dois-je avoir?**

---

### Pas obligé d'être un artiste

![bg right:40% fit](../images/thomas_was_alone.jpg)

[Thomas Was Alone](https://store.steampowered.com/app/220780/Thomas_Was_Alone/) est fait de rectangles.
Tout est fait de rectangles. Et pourtant, ce jeu pourrait bien vous faire pleurer.

Thomas Was Alone est une masterclass en art minimaliste et en narration vocale fantastique.

Vous pouvez créer des formes simples. Vous pouvez apprendre à faire des particules à partir de formes simples.

Vous pouvez créer un jeu.

---

### Pas obligé d'être un artiste

![bg left:40% fit](../images/west_of_loathing.png)
[West of Loathing](https://store.steampowered.com/app/597220/West_of_Loathing/) est le glorieux successeur de Kingdom of Loathing.

Il est également entièrement composé de personnages en bâtons et d'un humour déjanté. Les figures simplistes et cartoonish renforcent parfaitement l'histoire et les blagues, rendant le tout encore plus hilarant.

Vous pouvez dessiner un bonhomme en bâton.

Vous pouvez créer un jeu.

---

### Pas obligé d'être un musicien

![bg right:40% ](../images/hidden_folks_cropped.png)

[Hidden Folks](https://store.steampowered.com/app/435400/Hidden_Folks/) est un genre de "Où est Charlie ?".

Ce qui le distingue, c'est son audio. Tout... et je dis bien tout, est fait de sons de bouche. La musique, les effets, tout.

Vous avez une bouche.

Vous pouvez créer un jeu.

---

### Pas obligé d'être un développeur

![bg left:40%](../images/undertale-sans.jpg)

[Undertale](https://store.steampowered.com/app/391540/Undertale/) est un jeu incroyable. Il propose un style de combat unique et une histoire géniale.
Toby Fox était un programmeur très inexpérimenté, et la _code base_ détient des véritables horreurs. Est-ce que ça a de l'importance ? Est-ce que le jeu est moins amusant pour autant ?

Vous pouvez apprendre la programmation en chemin.

Vous pouvez créer un jeu.

---

<!-- _paginate: false -->
<!-- _class: moon -->
<!-- _header: '' -->

# [develop.games](https://develop.games/#nav-game)

### **À quoi va ressembler mon premier jeu?**

---

### Le rêve du jeu parfait 🎮

**Tout le monde veut créer le jeu le plus impressionnant qu'il ait jamais vu.**  
On veut l'exhiber pour la gloire et l'admiration des autres. On veut créer quelque chose qui mérite des éloges. Beaucoup d'entre nous veulent réaliser leur jeu de rêve dès le départ et impressionner tout le monde par leur talent.  

:x: **Ne faites pas ça.**
Ne faites pas ce jeu comme premier projet.

---

### Le rêve du jeu parfait

Créer son jeu de rêve dès le début, **c'est comme affronter le boss au niveau 1.** ⚔️

Il faut faire des petites itérations avant de se lancer dans un projet plus grand.

* Vous devez apprendre quel type de développeur vous êtes.
* Vous devez découvrir quels types de jeux vous aimez créer, pas seulement ceux que vous aimez jouer.
* Vous devez trouver votre style et vous faire une place dans le monde du développement de jeux.

---

### Apprendre en créant et en partageant

* Développez quelque chose de petit et publiez-le sur [itch.io](https://itch.io)
* Jouez à _Donjons et Dragons_ et maîtrisez quelques parties dans un monde que vous avez créé.
* Faites un jeu d'arcade, lancez-le, et recueillez les avis des joueurs.
* Participez à des _Game Jams_ pour découvrir comment vous aimez travailler en équipe.

##### **Grandissez pour pouvoir créer de grands jeux.**

---
<!-- _paginate: false -->
<!-- _class: moon -->
<!-- _header: '' -->

# [develop.games](https://develop.games/#nav-game)

### **Quels outils choisir ?**

---

# Outils

* Moteur
  * (language)
* Graphisme
* Musique
* (Productivité)

---

# 💸 Le prix ne définit pas la valeur

* Les outils ne perdent pas de valeur parce qu'ils sont gratuits ou peu coûteux.  
* Des centaines de moteurs sont disponibles. Explorez vos options !  
* **Exemples :**  
  * _Doki Doki Literature Club_ a été créé avec Ren'Py (gratuit).  
  * _Risk of Rain_ a été fait avec GameMaker et MS Paint. Oui, MS Paint !  

---

# 🎮 Qu'est-ce qu'un moteur de jeu (_Game Engine_) ?

## Définition

* Un **moteur de jeu** est un ensemble d'outils et de technologies qui permet de créer et de faire fonctionner un jeu vidéo.  
* C'est le "cœur" technique qui gère les graphismes, la physique, les sons, les entrées utilisateur, et bien plus encore.  

---

## Responsabilités d'un _Game Engine_

* 🖼️ **Gestion des graphismes** : Affichage des images, animations, effets visuels.  
* 🎵 **Gestion du son** : Musique, effets sonores, spatialisation.  
* ⚙️ **Physique et collisions** : Simulation des mouvements et des interactions entre objets.  
* 🕹️ **Gestion des entrées** : Clavier, souris, manette, écran tactile.  
* 🧩 **Scripting et logique** : Programmation des règles du jeu et des comportements.  

---

## Exemples de moteurs populaires

![bg right fit](../images/unity_logo.png)
![bg right fit](../images/unreal_logo.png)
![bg right fit](../images/godot_logo.png)
![bg right fit](../images/renpy_logo.jpeg)
![bg right:30% fit](../images/gamemaker_logo.png)

* **Unity** : Polyvalent, adapté aux jeux 2D et 3D.  
* **Unreal Engine** : Puissant, idéal pour les jeux 3D haute qualité.  
* **Godot** : Open source, léger et flexible.  
* **Ren'Py** : Spécialisé dans les visual novels.  
* **Game Maker Studio** : Permet de faire un jeu 2D sans bases de programmation.

---

## Pourquoi utiliser un moteur de jeu ?

* 🚀 **Gain de temps** : Pas besoin de tout coder à partir de zéro.  
* 🛠️ **Outils intégrés** : Éditeurs visuels, débogueurs, gestion des assets.  
* 🌍 **Communauté active** : Tutoriels, forums, ressources partagées.  

---

# 🛠️ Choisissez un moteur adapté à VOTRE jeu

* Choisissez un moteur qui correspond à votre style de jeu et à votre situation financière.  
* Ne choisissez pas un moteur simplement parce que c'est le "meilleur" selon les autres.  
* **Il n'y a pas de "meilleur" moteur.** Il y a des moteurs adaptés à différents types de jeux.  

---

# 🎨 Outils graphiques pour le développement de jeux

## Des outils pour chaque besoin

* Créer des assets visuels est essentiel pour un jeu. Voici quelques outils populaires, gratuits ou payants, adaptés à différents styles et budgets.  

---

## 🖼️ GIMP

![bg right:30% fit](../images/gimp_logo.jpeg)

* **Type :** Édition d'images 2D.  
* **Utilisation :** Création et retouche de textures, interfaces utilisateur, sprites.  
* **Avantages :** Gratuit, open source, puissant et flexible.  
* **Idéal pour :** Les débutants et les professionnels cherchant une alternative à Photoshop.  

---

## 🖌️ Krita

![bg right:30% fit](../images/krita_logo.jpeg)

* **Type :** Dessin et peinture numérique.  
* **Utilisation :** Création d'illustrations, de concepts artistiques, de sprites et de textures.  
* **Avantages :** Gratuit, open source, optimisé pour les artistes.  
* **Idéal pour :** Les artistes 2D et les illustrateurs.  

---

## 🎮 Aseprite

![bg right:30% fit](../images/asperite_logo.png)

* **Type :** Édition de sprites et pixel art.  
* **Utilisation :** Création d'animations, de tilesets et de sprites pour les jeux rétro ou pixel art.  
* **Avantages :** Spécialisé, intuitif, léger.  
* **Idéal pour :** Les développeurs de jeux 2D et les amateurs de pixel art.  

---

## 🖥️ Blender

![bg right:30% fit](../images/blender_logo.png)

* **Type :** Modélisation 3D et animation.  
* **Utilisation :** Création de modèles 3D, d'animations, de textures et même de rendus cinématiques.  
* **Avantages :** Gratuit, open source, complet (modélisation, sculpture, animation, etc.).  
* **Idéal pour :** Les jeux 3D et les projets nécessitant des assets 3D de qualité.  

---

## Choisissez selon vos besoins

* **2D ou 3D ?** Chaque outil a ses forces.  
* **Budget ?** Beaucoup d'outils sont gratuits ou peu coûteux.  
* **Style ?** Pixel art, illustrations, modèles 3D... Trouvez l'outil qui correspond à votre vision.  

---

## Des ressources existantes

![bg right](../images/itchio_assets.png)

* Beaucoup d'_assets_ sont déjà prêts à être utilisés!
* Gratuits ou payants
* Pleins de _store_ existent, ici on voit [itch.io](https://itch.io/game-assets)

---

<!-- _paginate: false -->
<!-- _class: moon -->
<!-- _header: '' -->

# [develop.games](https://develop.games/#nav-game)

### **Quand se lancer ?**

---

### 🕹️ Le meilleur moment pour créer un jeu, c'est MAINTENANT

#### **Des outils accessibles et abordables**

* Les outils sont plus faciles à utiliser que jamais.  
* Des versions gratuites ou peu coûteuses sont disponibles pour presque toutes les disciplines (moteurs de jeu, logiciels de graphisme, outils audio, etc.).  
* **Exemples :** Unity, Godot, Blender, GIMP, Audacity, etc.

---

### 🌍 Travailler ensemble, peu importe où l'on se trouve

* Les programmes sociaux comme Discord permettent de collaborer efficacement, même à distance.  
* Créez des serveurs, organisez des réunions, partagez des idées et travaillez en équipe sans limites géographiques.  
* La communication est fluide et instantanée.

---

### ☁️ Partage et stockage simplifiés

* Avec des solutions de stockage comme Google Drive et GitHub, partager des fichiers et collaborer sur du code n'a jamais été aussi simple.  
* Plus besoin d'investir des sommes astronomiques dans des infrastructures complexes.  
* Travaillez en temps réel, sauvegardez vos projets et gardez tout organisé.

---

### 💡 Pourquoi est-ce le meilleur moment ?

* Les barrières techniques et financières ont considérablement diminué.  
* Les communautés en ligne sont actives et prêtes à aider.  
* Vous pouvez vous concentrer sur la création plutôt que sur les obstacles logistiques.

---

### 🚀 Alors, prêt à créer votre jeu ?

* Il n'y a jamais eu de meilleur moment pour se lancer.  
* Les outils sont là.  
* Les communautés sont là.  
* Alors, qu'attendez-vous ?

---

<!-- _paginate: false -->
<!-- _class: moon -->
<!-- _header: '' -->

# Go develop your game
