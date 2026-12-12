# Les écrits de Cheikh Ahmadou Bamba

Bibliothèque en ligne des **xassida** et **xam-xam**, à lire et à télécharger.
Le site est publié avec GitHub Actions sur GitHub Pages.

## Structure

```
.
├── .github/workflows/deploy.yml   # publication automatique
├── index.html                     # le site et son design
├── documents.js                   # la liste des PDF
├── photo.jpg                      # la photo (à ajouter)
└── README.md
```

## Mise en ligne

1. Crée sur GitHub un dépôt public vide, par exemple `ecrits-serigne-touba`.
2. Dans le dépôt : **Settings → Pages → Source : GitHub Actions**.
3. Ajoute `photo.jpg` dans le dossier du projet.
4. Dans le terminal, depuis ce dossier :

```bash
git init
git add .
git commit -m "Première version du site"
git branch -M main
git remote add origin https://github.com/TON-NOM/ecrits-serigne-touba.git
git push -u origin main
```

5. Suis la publication dans l'onglet **Actions**. L'adresse du site sera
   `https://TON-NOM.github.io/ecrits-serigne-touba/`.

## Ajouter un document

1. Dans Google Drive, partage le PDF : « Tous les utilisateurs disposant du lien », rôle **Lecteur**.
2. Copie le lien et ajoute une ligne dans `documents.js` :

```js
{ titre: "Titre du document", categorie: "xassida", lien: "https://drive.google.com/file/d/XXXX/view" },
```

La catégorie est `xassida` ou `xam-xam`. Supprime les deux lignes d'exemple.

3. Publie la modification :

```bash
git add documents.js
git commit -m "Ajout d'un document"
git push
```

## Essayer en local

Ouvre `index.html` dans ton navigateur.
