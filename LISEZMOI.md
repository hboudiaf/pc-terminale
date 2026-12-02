# Mettre les quiz en ligne avec GitHub Pages (≈ 15 minutes, une seule fois)

## 1. Créer le compte
1. Aller sur https://github.com et cliquer sur **Sign up**.
2. Choisir un **identifiant** court et définitif (il apparaîtra dans l'adresse imprimée dans le livre), par exemple `sinamed`.

## 2. Créer le dépôt
1. Une fois connecté, cliquer sur **+** (en haut à droite) → **New repository**.
2. *Repository name* : `pc-terminale` (exactement ce nom, en minuscules).
3. Cocher **Public**, puis **Create repository**.

## 3. Déposer les fichiers
1. Sur la page du dépôt, cliquer sur **uploading an existing file**.
2. Glisser-déposer **tous les fichiers** de ce dossier (`index.html`, `ch01.html` … `ch21.html`, `.nojekyll`).
   Le fichier `.nojekyll` est parfois masqué par l'ordinateur : ce n'est pas grave s'il manque.
3. En bas, cliquer sur **Commit changes**.

## 4. Activer le site
1. Dans le dépôt : **Settings** → **Pages** (menu de gauche).
2. *Source* : **Deploy from a branch** ; *Branch* : **main**, dossier **/ (root)** → **Save**.
3. Attendre 1 à 2 minutes : l'adresse du site s'affiche en haut de la page, du type
   `https://hboudiaf.github.io/pc-terminale/`.

## 5. Vérifier
Ouvrir `https://hboudiaf.github.io/pc-terminale/ch01.html` sur un téléphone.

## 6. Modifier un quiz plus tard
Dans le dépôt, cliquer sur le fichier (ex. `ch04.html`) → icône crayon pour éditer, ou **Add file → Upload files** pour remplacer le fichier.
L'adresse ne change pas : les QR codes imprimés restent valables.

## 7. Dans le livre
Dans `styleB.tex`, remplacer `VOTRE-hboudiaf` par votre identifiant GitHub (deux lignes), puis recompiler :
les 21 QR codes sont régénérés automatiquement.
