# Cours 2

Cours complet - Introduction à TouchDesigner et à la programmation nodale

Basé sur le contenu de Traitement_video_cours2.pptx.

1. Introduction à TouchDesigner

TouchDesigner est un environnement de programmation visuelle utilisé pour créer :

des installations interactives ;
des œuvres audiovisuelles ;
des projections vidéo ;
des interfaces interactives ;
des expériences immersives ;
des applications multimédias temps réel.

Contrairement à la programmation traditionnelle, TouchDesigner repose sur la programmation nodale, où l'on construit des réseaux d'opérateurs reliés entre eux.

2. Les deux types de flux

L'idée fondamentale de TouchDesigner est la circulation de deux types de flux dans un réseau :

Flux visuel

Le flux visuel transporte des images :

images fixes ;
vidéos ;
textures ;
rendus 3D.
Le pixel

Toute image est composée de pixels.

Chaque pixel contient 4 valeurs :

Canal	FonctionRouge (R)	Intensité du rouge
Vert (G)	Intensité du vert
Bleu (B)	Intensité du bleu
Alpha (A)	Transparence

Ces valeurs sont stockées sous forme numérique.

Flux de données

Un flux de données est constitué d'une ou plusieurs séries de nombres appelées canaux.

Ces valeurs peuvent représenter :

la position de la souris ;
les valeurs d'un capteur ;
un signal audio ;
des informations MIDI ;
la date et l'heure ;
des données provenant d'Internet.
3. La programmation nodale
Réseau

Un projet TouchDesigner est construit sous forme d'un réseau.

Un réseau est composé de :

nœuds ;
connexions ;
flux d'information.
Nœud

Un nœud est une boîte qui effectue une opération.

Dans TouchDesigner :

Un nœud = un opérateur.

Entrées et sorties

Chaque opérateur possède :

une ou plusieurs entrées ;
une ou plusieurs sorties.

Le principe est similaire à un système audio :

Source → Traitement → Résultat


ou

Oscillateur → Filtre → Haut-parleur


Dans TouchDesigner :

Movie File In → Displace → Out

4. Les familles d'opérateurs

Les familles regroupent des opérateurs compatibles entre eux.

5. TOP (Texture Operator)
Définition

Les TOP manipulent les images.

Ils utilisent principalement le GPU.

Principales fonctions
Importer des images
JPG
PNG
TIFF
Importer des vidéos
MP4
MOV
AVI
Générer des visuels
texte ;
formes ;
motifs procéduraux.
Fusionner des images

Comme dans Photoshop :

Composite TOP
Over
Add
Multiply.
Exemples de TOP
Text TOP

Création de texte dynamique.

Transform TOP

Permet :

translation ;
rotation ;
mise à l'échelle.
Composite TOP

Fusion de plusieurs images.

6. CHOP (Channel Operator)
Définition

Les CHOP traitent des séquences de valeurs numériques.

CHOP signifie :

CHannel OPerator.

Canal

Un canal est une série d'échantillons numériques.

Exemples :

Canal	Informationtx	Position X
ty	Position Y
scale	Échelle
volume	Niveau sonore
Exemples de CHOP
Mouse In CHOP

Capture :

position X ;
position Y ;
clics de souris.
LFO CHOP

Produit une oscillation périodique.

Peut servir à :

animer ;
faire clignoter ;
créer des mouvements répétitifs.
Noise CHOP

Génère un signal aléatoire fluide.

Utilisations :

mouvement organique ;
animation procédurale ;
déformations.
Math CHOP

Permet :

changer une plage de valeurs ;
additionner ;
multiplier ;
normaliser.

Exemple :

0 → 1
↓
0 → 360


pour contrôler une rotation.

7. Relier des CHOP et des TOP

Les connexions directes possibles :

TOP → TOP
CHOP → CHOP

Contrôle de paramètres

Bien qu'on ne relie pas directement :

CHOP → TOP


on peut utiliser les valeurs d'un CHOP pour contrôler les paramètres d'un TOP.

Exemple :

Mouse In CHOP
      ↓
Position d'un texte

8. SOP (Surface Operator)
Définition

Les SOP manipulent la géométrie 3D.

Les SOP utilisent principalement le CPU.

Types d'objets
cubes ;
sphères ;
lignes ;
particules ;
courbes ;
surfaces NURBS.
Exemples
Sphere SOP

Création d'une sphère.

Box SOP

Création d'un cube.

Attribute Create SOP

Ajout de nouvelles propriétés aux sommets et surfaces.

9. MAT (Material Operator)
Définition

Les MAT permettent de définir l'apparence des objets 3D.

Ils sont calculés par le GPU.

Fonctions

Un matériau peut définir :

la couleur ;
la réflexion ;
la brillance ;
les textures ;
les reliefs.
Constant MAT

Matériau simple avec couleur uniforme.

Phong MAT

Le matériau le plus fréquemment utilisé.

Permet :

éclairage ;
spéculaire ;
textures ;
normal maps.
Normal Map

Une image utilisée pour simuler du relief sans ajouter de polygones.

Height Map

Une texture utilisée pour déformer une surface.

10. DAT (Data Operator)
Définition

Les DAT servent à manipuler du texte et des données.

Types de données
Texte

Chaînes de caractères :

Bonjour
TouchDesigner

Tableaux

Données sous forme tabulaire :

Nom	ValeurTempérature	23
Humidité	55
Applications

Les DAT permettent :

d'écrire du Python ;
de lire du XML ;
de recevoir des informations réseau ;
de communiquer avec Arduino ;
d'accéder à des API Web.
11. Python dans TouchDesigner

TouchDesigner intègre Python.

On peut :

créer des canaux ;
modifier des paramètres ;
automatiser un réseau ;
traiter des données externes.

Exemple :

op('constant1').par.value0 = 10

12. Données provenant d'Internet

TouchDesigner peut interroger des API.

Exemple montré dans le cours :

récupération de données météo ;
format XML ;
traitement avec des DAT.

Flux typique :

API Web
   ↓
Web DAT
   ↓
XML DAT
   ↓
Table DAT
   ↓
Visualisation

13. COMP (Component)
Définition

Les COMP permettent de regrouper plusieurs opérateurs dans un seul bloc logique.

Pourquoi utiliser les COMP
mieux organiser un projet ;
créer des modules réutilisables ;
construire une hiérarchie ;
encapsuler la complexité.
Types de COMP
Objets 3D
Interface utilisateur
Composants généraux
Composants dynamiques (physique)
14. Générateurs et filtres
Générateurs

Créent des données.

Exemples :

Noise
LFO
Text
Constant

Ils n'ont généralement pas d'entrée.

Filtres

Reçoivent un flux et le modifient.

Exemples :

Transform
Math
Composite
Blur
15. Interface de TouchDesigner

L'interface comprend trois grandes zones.

Zone supérieure
menus ;
outils ;
statistiques ;
mode performance.
Éditeur de réseaux

Zone principale où l'on construit les réseaux d'opérateurs.

Timeline

Contrôle :

lecture ;
arrêt ;
temps ;
animation.
16. Temps réel et performance
FPS

FPS signifie :

Frames Per Second

Nombre d'images affichées par seconde.

Valeur standard :

60 FPS

Temps par image

À 60 FPS :

1000 ms ÷ 60
=
16,6 ms

Frame Drop

Si le calcul d'une image dure plus de 16,6 ms :

certaines images sont perdues ;
l'animation devient saccadée.
Cooking

Le « Cooking » représente l'exécution des calculs du réseau.

17. Projet type TouchDesigner

Exemple complet :

Movie File In TOP
        ↓
Displace TOP
        ↓
Out TOP


Le Displace utilise :

Noise CHOP
        ↓
CHOP To TOP
        ↓
Texture de déplacement


Ce réseau produit une vidéo déformée de façon dynamique grâce à un signal aléatoire.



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
