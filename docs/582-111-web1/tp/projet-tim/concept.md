# Comprendre le concept

Un jeu d'évasion web (ou escape game virtuel) est une expérience interactive en ligne où les joueurs doivent résoudre des énigmes, fouiller un décor numérique et décoder des indices pour accomplir une mission ou « s'échapper » dans un temps imparti


Les piliers du concept

• La trame narrative : Un scénario immersif qui donne un but (ex. : s'échapper d'un laboratoire abandonné, désamorcer une cyber-attaque, résoudre une enquête policière).

• L’interface visuelle : Une page web, une image interactive ou une présentation enrichie contenant des zones cliquables, des objets à ramasser et un inventaire.

• La progression par énigmes : Un enchaînement de codes, de cadenas numériques, de jeux de logique, de mathématiques ou de rébus pour déverrouiller de nouvelles étapes.

![](../../assets/images/projet-tim.png){data-zoom-image}

Exemples en ligne : 

* <https://prof-inter-web.github.io/Escape-Game/index.html> (par votre humble enseignant)

!!! warning "Fichiers du site"
   
    [Télécharger les fichiers :fontawesome-solid-download:](./Escape-Game.zip){ .md-button download}

!!! note "Checkbox Hack"

      On place l’`<input>` tout en haut pour utiliser le **Checkbox Hack**, une astuce CSS qui permet de créer des interactions sans JavaScript.

      ### 1. Pourquoi tout en haut ?
      En CSS, le sélecteur `~` ne peut cibler que les éléments **qui suivent** au même niveau dans le code. En mettant `#interrupteur` au début du `<body>`, il peut contrôler à la fois `.arriere-plan` et `.terminal` qui viennent après lui :
      
      ```css
      /* Éclaire l'arrière-plan quand la case est cochée */
      #interrupteur:checked ~ .arriere-plan {
          filter: brightness(1.5);
      }
      
      /* Révèle un élément dans le terminal */
      #interrupteur:checked ~ .terminal .indice-cache {
          opacity: 1;
      }
      ```
      *(S'il était dans `.terminal`, il ne pourrait pas modifier `.arriere-plan`).*
      
      ### 2. Pourquoi le `<label>` est ailleurs ?
      Comme l’`<input>` est caché tout en haut, le `<label for="interrupteur">` sert de **télécommande**. Il permet de placer le bouton cliquable n'importe où dans la page (ici, dans le terminal) tout en activant la case à cocher à distance.
      


## Types d’énigmes

### Devinette

<div class="grid grid-1-2" markdown>
![](./exemples/sleep.jpg){data-zoom-image}

<section markdown>
**Texte d'accompagnement** : Je suis pris avant de dormir et parfois après un bon repas

**Indice** : Camellia sinensis

**✅ Réponse** : <span class="spoiler">`the.html`</span>
</section>
</div>
 
### Charade
  
<div class="grid grid-1-2" markdown>
![](./exemples/130212_valentines1-600x399.jpg){data-zoom-image}

<div markdown>
**Texte d'accompagnement** :

> Mon premier miaule.<br>
> Mon deuxième est essentiel à la vie.<br>
> Mon tout est un abri.

**Indice** : On se croirait à _Disney Land_

**✅ Réponse** : <span class="spoiler">`chateau.html` (chat + eau)</span>
</div>
</div>

### Anagramme

[Anagramme](https://www.alloprof.qc.ca/fr/eleves/bv/francais/l-anagramme-f1646) | Jeu de lettres consistant à réorganiser les lettres d'un mot ou d'une phrase pour en former un autre.

<div class="grid grid-1-2" markdown>
![](./exemples/veto.png){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : _aucun_

**Indice** : En France, Anna pèse les grammes du Che Guevara

**✅ Réponse** : <span class="spoiler">`revolution-francaise.html` (« un veto corse la finira » est un anagramme de « révolution française »)</span>
</div>
</div>

### Rébus

[Rébus](https://fr.wikipedia.org/wiki/R%C3%A9bus) | Énigme où des images, symboles ou sons représentent des syllabes ou des mots à combiner pour former une expression.

<div class="grid grid-1-2" markdown>
![](./exemples/coincoin.png){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : _aucun_

**Indice** : Ornithorynque n'est pas une onomatopée

**✅ Réponse** : <span class="spoiler">`canard.html` (le canard fait coin coin)</span>
</div>
</div> 


### Formule mathématique

<div class="grid grid-1-2" markdown>
![](./exemples/math.png){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : Les mathématiques sont partout, même en nature

**Indice** : 💧

**✅ Réponse** : <span class="spoiler">`1.html` (Cachée dans l'image, on peut voir la formule `(4 x 6 - 4) / 5 - 3`)</span>
</div>
</div>

### Codes 

<div class="grid grid-1-2" markdown>
![](./exemples/love.png){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : _aucun_

**Indice** : Ah ! Ce que l'amour peut faire

**✅ Réponse** : <span class="spoiler">`aveugle.html` (Le trait du losange est écrit en code morse. Il est inscrit : « Je ne vois rien »)</span>
</div>
</div>

Un code peut être l'[alphabet phonétique](https://fr.wikipedia.org/wiki/Alphabet_phon%C3%A9tique_international), le [code morse](https://fr.wikipedia.org/wiki/Code_Morse_international), les [chiffres romains](https://fr.wikipedia.org/wiki/Num%C3%A9ration_romaine), le langage [leet](https://fr.wikipedia.org/wiki/Leet_speak), etc.

### Dégradations lisibles

<div class="grid grid-1-2" markdown>
![](./exemples/cambridge.jpg){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : Les gnes me rocnensnaseit suroutt gcrâe à ma clèérbe mamxie « Je pnese, dnoc je sius »

**Indice** : La philo c'est la vie

**✅ Réponse** : <span class="spoiler">`descartes.html`</span>
</div>
</div>

[Générateur de dégradation](https://unsceptiqueaubureau.com/coffee-break/selon-une-etude-de-cambridge/)

### Logique

<div class="grid grid-1-2" markdown>
![](./exemples/2exG0IdGs.jpg){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : Je suis la plus jeune à faire partie du **club**.

**Indice** : Chanteuse, auteur-compositeur, interprète britannique

**✅ Réponse** : <span class="spoiler">`winehouse.html` (L'image donne 27. [Club des 27](https://fr.wikipedia.org/wiki/Club_des_27))</span>
</div>
</div>

### Déduction

<div class="grid grid-1-2" markdown>
![](./exemples/OO9PSa0Rs.webp){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : _aucun_

**Indice** : C'est juste une question de somme

**✅ Réponse** : <span class="spoiler">`5.html` (La somme de chaque ligne est le double de la précédente)</span>
</div>
</div>

[Tests de QI](https://www.buzzfeed.com/spenceralthouse/best-iq-test-online)

### Truquage technique

<div class="grid grid-1-2" markdown>
![](./exemples/cle.jpg){data-zoom-image}

<div markdown>
**Texte d'accompagnement** : Il faut que je trouve le moyen d'entrer !

**Indice** : Les serrures de porte sont faciles à trafiquer. Il suffit d'utiliser le bon outil.

**✅ Réponse** : `xxxx.html` (L'outil est la souris. Il faut simplement cliquer sur la poignée de porte)
</div>
</div>

#### Variantes

* Énigme vague, mais la réponse est carrément écrite dans le code du site, dans le texte alternatif d'une image ou dans le titre de l'onglet !

* **Indices cachés**
  * Exemple 1 : texte de la même couleur que la couleur de fond. 
  * Exemple 2 : hover sur une image pour la faire disparaître en CSS et en arrière se trouve le mot recherché.
* **Énigme audio**
* **Énigme dans une image**
  * Exemple : un montage de photos affiche plusieurs images avec un même objet. Le nom de l'objet est la réponse.

