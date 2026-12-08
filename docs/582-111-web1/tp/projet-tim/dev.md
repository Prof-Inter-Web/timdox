# Développement

## Fichiers

- [ ] Mettre en place la structure de projet suivante :

```text
📁 nomdefamille-prenom-tp2
│
├─ 📁 nom du projet
│  │
│  ├─ 📁 assets
│  │  ├─ 📁 img
│  │  ├─ 📁 video (au besoin)
│  │  └─ 📁 audio (au besoin)
│  │
│  ├─ 📁 src
│  │  └─ 📁 css
│  │     └─ 📄 styles.css
│  │
│  ├─ 📄 index.html (page d’accueil)
│  ├─ 📄 [...].html (scène 1)
│  ├─ 📄 [...].html (scène 2)
│  ├─ 📄 [...].html (scène 3)
│  ├─ 📄 [...].html (scène 4)
│  ├─ 📄 [...].html (scène 5)
│  ├─ 📄 [...].html (scène 6)
│  └─ 📄 [...].html (page victoire)
│
└─ 📄 conception.docx
```

## Design et programmation

Au cours de cette étape, vous devrez développer les styles CSS en même temps que la structure en HTML. Allez-y une étape à la fois.

- [ ] Programmer en HTML/CSS la première énigme
  - Structure HTML
  - Styles CSS
  - Contenus
- [ ] Programmer en HTML/CSS les autres énigmes avec le même modèle que la première
- [ ] Programmer en HTML/CSS l'accueil avec un lien qui pointe vers la première énigme
- [ ] Programmer en HTML/CSS la page victoire (devrait être la réponse de la dernière énigme)

## Finaliser

- [ ] Indenter correctement tous les fichiers HTML et CSS avec l'extension Prettier
- [ ] Tester toutes les énigmes pour s'assurer que les liens fonctionnent

## Github

![Github](./github.png)

### 1. Préparer l'envoi dans VS Code

* **Ouvrir le panneau Git.** Cliquez sur l'icône de branche (Contrôle de code source) dans la barre latérale gauche, ou utilisez le raccourci `Ctrl + Shift + G` (Windows/Linux) ou `Cmd + Shift + G` (Mac).
* **Lancer la publication.** Cliquez sur le bouton bleu **Publish to GitHub**.
* **Autoriser l'accès.** Si c'est votre première fois, une fenêtre contextuelle vous demandera l'autorisation de vous connecter à GitHub via votre navigateur. Cliquez sur **Allow** et validez la connexion sur la page web qui s'ouvre.

### 2. Configurer le dépôt en ligne

Une fois connecté, une liste déroulante apparaît tout en haut de la fenêtre VS Code :

* **Nommer le dépôt.** Par défaut, VS Code reprend le nom de votre dossier local. Vous pouvez le modifier à cette étape si nécessaire.
* **Choisir la visibilité.** Sélectionnez **Publish to GitHub private repository** (recommandé pour vos projets personnels ou en cours) ou **Publish to GitHub public repository** (visible par tous).

### 3. Sélectionner les fichiers à envoyer

* **Cocher les fichiers.** VS Code affiche la liste des fichiers présents dans votre dossier. Par défaut, ils sont tous cochés. Décochez ceux que vous ne voulez pas envoyer (comme des fichiers temporaires ou des mots de passe).
* **Valider.** Cliquez sur **OK** (ou appuyez sur `Entrée`).

---

### 4. Activer GitHub Pages

Une fois vos fichiers envoyés en ligne, il reste à activer la mise en ligne du site.

* **Ouvrir les paramètres du dépôt.** Rendez-vous sur la page de votre nouveau dépôt sur GitHub et cliquez sur l'onglet **Settings** en haut.
* **Accéder à la section Pages.** Dans le menu latéral gauche, cliquez sur **Pages**.
* **Choisir la branche source.** Sous la section *Build and deployment* > *Source*, laissez **Deploy from a branch**. Sous *Branch*, sélectionnez **main** (et le dossier `/ (root)`), puis cliquez sur **Save**.
* **Récupérer le lien du site.** Patientez une à deux minutes puis actualisez la page. L'adresse publique de votre site (au format `https://github.io`) apparaîtra en haut de cette section.

---

### 5. Mettre à jour le site par la suite

Chaque modification future suivra ce cycle rapide directement dans VS Code :

* **Enregistrer les modifications.** Sauvegardez vos fichiers modifiés dans l'éditeur (`Ctrl + S`).
* **Valider et synchroniser.** Retournez dans l'onglet Contrôle de code source, entrez un message de mise à jour, cliquez sur **Valider** (*Commit*), puis cliquez sur **Synchroniser les modifications** (*Sync Changes*) pour mettre à jour le site en ligne automatiquement.

