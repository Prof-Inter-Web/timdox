# Cours 2

## 1. Qu'est-ce que TouchDesigner ?
![](https://i.ytimg.com/vi/8QmV_NNwZxs/maxresdefault.jpg){.w-100 data-zoom-image}

**TouchDesigner** est un logiciel de programmation visuelle permettant de créer des projets multimédias interactifs en temps réel.

Applications courantes :

- Installations interactives
- Art numérique
- Mapping vidéo
- Interfaces interactives
- Performances audiovisuelles
- Réalité virtuelle et immersive

Contrairement à la programmation traditionnelle basée sur l'écriture de code, TouchDesigner repose principalement sur une approche appelée **programmation nodale**.

<br>

## 2. Les deux types de flux

### Flux visuel

Le flux visuel représente les informations graphiques :

- Images
- Vidéos
- Textures
- Rendus 3D

#### Le pixel

Une image numérique est composée de pixels.

Chaque pixel contient généralement quatre canaux :

| Canal | Description |
|---------|---------|
| R | Rouge |
| G | Vert |
| B | Bleu |
| A | Alpha (transparence) |

L'ensemble de ces valeurs constitue les informations visuelles d'une image.



### Flux de données

Le flux de données représente des valeurs numériques.

Exemples :

- Position de la souris
- Données audio
- Contrôleurs MIDI
- Capteurs
- Horloge système
- Données provenant d'Internet

Ces données peuvent ensuite être utilisées pour contrôler des éléments visuels.

Exemple :

```text
Position souris → Déplacement d'une image
Volume audio → Taille d'un cercle
```
<br>

## 3. La programmation nodale

![](https://forum.derivative.ca/uploads/default/original/2X/4/4a77776b71f75ae74ae7b476393d5739a9bbc2a3.jpeg){.w-100 data-zoom-image}

### Le principe

Dans TouchDesigner, un programme est construit sous forme de réseau.

Un réseau est composé de :

- Nœuds
- Connexions
- Flux d'information

Chaque nœud effectue une opération précise.

```text
Source → Traitement → Résultat
```

Exemple :

```text
Vidéo → Transformation → Affichage
```



### Les connexions

Les connexions permettent de faire circuler l'information entre les opérateurs.

```text
Operator A
     │
     ▼
Operator B
     │
     ▼
Operator C
```

Chaque opérateur reçoit des données, les transforme puis transmet le résultat.

<br>

## 4. Les familles d'opérateurs

![](https://blog-imgs-166.fc2.com/k/a/z/kazufumi1984engineer/20231117TD_Fig02.png){.w-100 data-zoom-image}

TouchDesigner organise les opérateurs en plusieurs familles spécialisées.

| Famille | Utilisation |
|-----------|-------------|
| TOP | Images et vidéos |
| CHOP | Données et signaux |
| SOP | Géométrie 3D |
| MAT | Matériaux |
| DAT | Texte et données |
| COMP | Organisation des réseaux |


!!! Tip

	=== "TOP"
	
	    <br>
	    
	    # Les TOP (Texture Operators)
	
	    ## Définition
	
	    Les TOP servent à manipuler des images.
	
	    Ils fonctionnent principalement avec le GPU, ce qui permet un traitement rapide des images.
	
	
	
	    ## Principales utilisations
	
	    ### Importer des médias
	
	    - Images JPG
	    - Images PNG
	    - Vidéos MP4
	    - Vidéos MOV
	
	    ### Générer du contenu
	
	    - Texte
	    - Formes
	    - Motifs procéduraux
	
	    ### Transformer une image
	
	    - Rotation
	    - Déplacement
	    - Zoom
	    - Distorsion
	
	    ### Combiner plusieurs images
	
	    - Fusion
	    - Addition
	    - Multiplication
	    - Superposition
	
	
	    ## TOP courants
	
	    ### Movie File In TOP
	
	    - Importe un fichier vidéo.
	
	    ### Text TOP
	
	    - Génère du texte comme image.
	
	    ### Transform TOP
	
	    Permet :
	
	    - rotation
	    - translation
	    - mise à l'échelle
	
	    ### Composite TOP
	
	    Combine plusieurs images.
	
	=== "CHOP"

		<br>
	
		# Les CHOP (Channel Operators)
		 
		## Définition
		 
		Les CHOP manipulent des données numériques organisées en canaux.
		 
		Un canal est une série de valeurs.
		 
		Exemple :
		 
		| Canal | Valeur |
		|---------|---------|
		| tx | 0.5 |
		| ty | 0.2 |
		| scale | 1.2 |
		 
	
		 
		## Utilisations fréquentes
		 
		- Animation
		- Contrôle de paramètres
		- Audio
		- Capteurs
		- MIDI
		- Interaction utilisateur
		 
	
		 
		## Mouse In CHOP
		 
		Capture :
		 
		- Position X
		- Position Y
		- Clics souris
		 
		Exemple :
		 
		```text
		Mouse In CHOP
		   ↓
		Position d'un objet
		 ```
		 
		
		 
		## LFO CHOP
		 
		Produit une oscillation périodique.
		 
		Applications :
		 
		- Mouvement répétitif
		- Pulsation
		- Clignotement
		 
		```text
		LFO
		 ↓
		Rotation
		```
		 
		
		 
		## Noise CHOP
		 
		Produit un signal aléatoire fluide.
		 
		Applications :
		 
		- Mouvement organique
		- Tremblement
		- Effets naturels
		 
	
		 
		## Math CHOP
		 
		Permet de modifier les valeurs :
		 
		- Addition
		- Multiplication
		- Conversion d'échelle
		- Normalisation
		 
		Exemple :
		 
		```text
		0 → 1
		```
		 
		vers
		 
		```text
		0 → 360
		```
		 
		pour contrôler un angle de rotation.
		 
		<br>
		 
		# Contrôle entre opérateurs
		 
		Il n'est généralement pas possible de connecter directement certains types d'opérateurs.
		Cependant, les données d'un CHOP peuvent contrôler les paramètres d'autres opérateurs.
		 
		Exemple :
		 
		```text
		Mouse In CHOP
			   ↓
		Transform TOP
		 ```
		     
		La position de la souris déplace l'image.
	
	=== "SOP"
	
		<br>
		
		# Les SOP (Surface Operators)
		
		## Définition
		
		Les SOP servent à créer et modifier la géométrie 3D.
		
		Ils manipulent :
		
		- Points
		- Sommets
		- Arêtes
		- Polygones
		
		
		
		## Géométries courantes
		
		### Box SOP
		
		Crée un cube.
		
		### Sphere SOP
		
		Crée une sphère.
		
		### Grid SOP
		
		Crée une grille.
		
		### Line SOP
		
		Crée une ligne.
		
	
		
		## Applications
		
		- Modélisation
		- Animation 3D
		- Particules
		- Visualisation de données
	
	=== "MAT"
	
		<br>
		
		# Les MAT (Material Operators)
		
		## Définition
		
		Les MAT déterminent l'apparence visuelle d'un objet 3D.
		
		Ils contrôlent :
		
		- Couleur
		- Réflexion
		- Brillance
		- Transparence
		- Textures
		
		
		
		## Constant MAT
		
		Matériau simple.
		
		Caractéristiques :
		
		- Couleur uniforme
		- Aucun éclairage complexe
		
		
		
		## Phong MAT
		
		Matériau plus réaliste.
		
		Fonctions :
		
		- Éclairage
		- Reflets
		- Textures
		- Effets spéculaires
		
		
		
		## Normal Map
		
		Permet de simuler du relief sans ajouter de géométrie.
		
		Avantages :
		
		- Plus réaliste
		- Très performant
		
		
		
		## Height Map
		
		Utilise une image pour déformer une surface.
		
		Applications :
		
		- Terrains
		- Eau
		- Reliefs
	
	=== "DAT"
	
		<br>
		
		# Les DAT (Data Operators)
		
		## Définition
		
		Les DAT servent à travailler avec du texte et des données structurées.
		
		
		
		## Types de DAT
		
		### Text DAT
		
		Contient du texte.
		
		Exemple :
		
		```text
		Bonjour TouchDesigner
		```
		
		### Table DAT
		
		Contient des tableaux.
		
		| Nom | Valeur |
		|------|----------|
		| Température | 21 |
		| Humidité | 55 |
		
		
		
		## Utilisations
		
		- Scripts Python
		- Communications réseau
		- Fichiers XML
		- Fichiers CSV
		- APIs Web
		- Arduino
		<br>
		
		# Python dans TouchDesigner
		
		TouchDesigner intègre Python pour automatiser le comportement des projets.
		
		Exemple :
		
		```python
		op('constant1').par.value0 = 10
		```
		
		Cette ligne modifie la valeur d'un opérateur.
		
		
		
		## Applications
		
		- Contrôle des paramètres
		- Automatisation
		- Création dynamique de contenu
		- Traitement de données externes
		
		<br>
		
		# Utiliser des données provenant d'Internet
		
		TouchDesigner peut récupérer des données à partir d'APIs Web.
		
		Exemple :
		
		```text
		API météo
		    ↓
		Web DAT
		    ↓
		XML DAT
		    ↓
		Table DAT
		    ↓
		Visualisation graphique
		```
		
		Applications :
		
		- Données météorologiques
		- Données financières
		- Réseaux sociaux
		- Objets connectés
	
	=== "COMP"
	
		<br>
		
		# Les COMP (Components)
		
		## Définition
		
		Les COMP servent à organiser les projets.
		
		Ils regroupent plusieurs opérateurs dans un seul composant.
		
		
		
		## Pourquoi utiliser les COMP ?
		
		### Organisation
		
		Un grand projet devient plus facile à gérer.
		
		### Réutilisation
		
		Un composant peut être réutilisé dans plusieurs projets.
		
		### Encapsulation
		
		On peut cacher la complexité interne.
		
		
		
		## Exemple
		
		```text
		Projet
		│
		├── Interface COMP
		├── Audio COMP
		├── Vidéo COMP
		└── Contrôle COMP
		```
<br>

## 5. Générateurs et filtres

### Générateurs

Créent des données ou des images.

Exemples :

- Noise CHOP
- LFO CHOP
- Constant CHOP
- Text TOP

Ils produisent de l'information sans nécessairement recevoir d'entrée.



### Filtres

Modifient une entrée existante.

Exemples :

- Transform TOP
- Blur TOP
- Composite TOP
- Math CHOP

```text
Entrée
  ↓
Filtre
  ↓
Résultat
```
	
<br>

## 6. Interface de TouchDesigner

![](https://forum.derivative.ca/uploads/default/original/3X/4/7/47533ac27293a43c3770522b4e6ba25e054d94bb.jpeg){.w-100 data-zoom-image}

### Éditeur de réseaux

Zone principale de travail.

Permet :

- Créer des opérateurs
- Connecter les opérateurs
- Organiser les réseaux

---

### Fenêtre des paramètres

![](https://derivative.ca/sites/default/files/field/image/td_modoparametros_1.gif){.w-100 data-zoom-image}

Affiche les propriétés de l'opérateur sélectionné.

Exemples :

- Taille
- Position
- Couleur
- Rotation

---

### Timeline


![](https://forum.derivative.ca/uploads/default/original/4X/9/b/c/9bcdd995ff24572a3fc878d37e1c4d2fc00916e1.png){.w-100 data-zoom-image}

Permet :

- Lecture
- Arrêt
- Contrôle du temps
- Animation

---

### Palette

![](https://docs.derivative.ca/images/2/2b/Palette.2.jpg){.w-100 data-zoom-image}

Bibliothèque d'opérateurs et de composants.

<br>

# 16. Temps réel et performance

## FPS

![](https://interactiveimmersive.io/wp-content/uploads/2022/01/02-Changing-Project-FPS.gif){.w-100 data-zoom-image}

FPS signifie :

**Frames Per Second**

Nombre d'images affichées chaque seconde.

Objectif habituel :

```text
60 FPS
```



### Temps disponible par image

À 60 FPS :

```text
1000 ms ÷ 60
=
16,6 ms
```

Chaque image doit être calculée en moins de 16,6 ms.



### Frame Drop

Lorsque le calcul prend trop de temps :

- certaines images sont perdues ;
- l'animation devient moins fluide.



### Cooking

Le « cooking » représente le calcul effectué par les opérateurs.

Plus un réseau est complexe, plus le temps de cuisson augmente.
<br>

## 7. Exemple de projet complet

Créer une vidéo déformée par un bruit procédural.

```text
Movie File In TOP
        │
        ▼
Displace TOP
        │
        ▼
Out TOP
```

Le déplacement est généré par :

```text
Noise CHOP
       │
       ▼
CHOP To TOP
       │
       ▼
Displace TOP
```

Résultat :

- La vidéo se déforme continuellement.
- Le mouvement est fluide et organique.
- Aucun calcul manuel n'est nécessaire.





```slides
title: 4 Slide Deck
url_stub: unique-url-id
nav:
        - slides/pptx-cours02/slide1.md
        - slides/pptx-cours02/slide2.md
        - slides/pptx-cours02/slide3.md
        - slides/pptx-cours02/slide4.md
        - slides/pptx-cours02/slide5.md
        - slides/pptx-cours02/slide6.md
        - slides/pptx-cours02/slide7.md
        - slides/pptx-cours02/slide8.md
        - slides/pptx-cours02/slide9.md
        - slides/pptx-cours02/slide10.md
        - slides/pptx-cours02/slide11.md
        - slides/pptx-cours02/slide12.md
        - slides/pptx-cours02/slide13.md
        - slides/pptx-cours02/slide14.md
        - slides/pptx-cours02/slide15.md
        - slides/pptx-cours02/slide16.md
        - slides/pptx-cours02/slide17.md
        - slides/pptx-cours02/slide18.md
        - slides/pptx-cours02/slide19.md
        - slides/pptx-cours02/slide20.md
        - slides/pptx-cours02/slide21.md
        - slides/pptx-cours02/slide22.md
        - slides/pptx-cours02/slide23.md
        - slides/pptx-cours02/slide24.md
        - slides/pptx-cours02/slide25.md
        - slides/pptx-cours02/slide26.md
        - slides/pptx-cours02/slide27.md
        - slides/pptx-cours02/slide28.md
        - slides/pptx-cours02/slide29.md
        - slides/pptx-cours02/slide30.md
        - slides/pptx-cours02/slide31.md
        - slides/pptx-cours02/slide32.md
        - slides/pptx-cours02/slide33.md
        - slides/pptx-cours02/slide34.md
        - slides/pptx-cours02/slide35.md
        - slides/pptx-cours02/slide36.md
        - slides/pptx-cours02/slide37.md
        - slides/pptx-cours02/slide38.md
        - slides/pptx-cours02/slide39.md
        - slides/pptx-cours02/slide40.md
        - slides/pptx-cours02/slide41.md
        - slides/pptx-cours02/slide42.md
        - slides/pptx-cours02/slide43.md
        - slides/pptx-cours02/slide44.md
        - slides/pptx-cours02/slide45.md
        - slides/pptx-cours02/slide46.md
        - slides/pptx-cours02/slide47.md
        - slides/pptx-cours02/slide48.md
        - slides/pptx-cours02/slide49.md
        - slides/pptx-cours02/slide50.md
        - slides/pptx-cours02/slide51.md
        - slides/pptx-cours02/slide52.md
        - slides/pptx-cours02/slide53.md
        - slides/pptx-cours02/slide54.md
        - slides/pptx-cours02/slide55.md
        - slides/pptx-cours02/slide56.md
        - slides/pptx-cours02/slide57.md
        - slides/pptx-cours02/slide58.md
        - slides/pptx-cours02/slide59.md
        - slides/pptx-cours02/slide60.md
        - slides/pptx-cours02/slide61.md
        - slides/pptx-cours02/slide62.md
        - slides/pptx-cours02/slide63.md
        - slides/pptx-cours02/slide64.md
        - slides/pptx-cours02/slide65.md
        - slides/pptx-cours02/slide66.md
        - slides/pptx-cours02/slide67.md
        - slides/pptx-cours02/slide68.md
        - slides/pptx-cours02/slide69.md
        - slides/pptx-cours02/slide70.md
        - slides/pptx-cours02/slide71.md
        - slides/pptx-cours02/slide72.md



```
