# Calendrier de l'Avent

Un calendrier de l'Avent en ligne : 24 portes, une par jour du 1er au 24 décembre. Derrière chaque porte, il y a un charm en 3D, un petit mot, et parfois une photo, une vidéo ou une musique.

## Contenu du dossier

```
index.html   le site (tout le code est dans ce fichier)
photos/      photos et images des cases
videos/      vidéos des cases
musique/     chansons des cases (MP3) et pochettes
.nojekyll    fichier vide, nécessaire pour GitHub Pages
```

## Mettre le site en ligne avec GitHub Pages

1. Sur github.com, clique sur **New** pour créer un dépôt, par exemple `calendrier`. Il doit être **Public** avec un compte gratuit.
2. Dans le dépôt vide, clique sur **uploading an existing file**.
3. Glisse-dépose **tout le contenu** du dossier : `index.html`, `README.md`, `.nojekyll` et les dossiers `photos`, `videos` et `musique`. Puis clique sur **Commit changes**.
   - Le fichier `.nojekyll` est caché sur Mac. Appuie sur Cmd + Maj + . pour l'afficher, ou crée-le directement sur GitHub avec **Add file → Create new file**, nommé `.nojekyll` et laissé vide.
4. Va dans **Settings → Pages**. Sous « Build and deployment », choisis **Deploy from a branch**, puis la branche `main` et le dossier `/ (root)`. Clique sur **Save**.
5. Attends une ou deux minutes, puis recharge la page. L'adresse du site s'affiche en haut, du genre `https://ton-pseudo.github.io/calendrier/`.

## À l'ouverture

- Il faut entrer le **code secret** pour accéder au calendrier. Le navigateur s'en souvient ensuite.
- Chaque case s'ouvre à partir de son jour de décembre. Les jours passés s'affichent ouverts automatiquement.

## Tester avant décembre

- Ajoute `#apercu` à la fin de l'adresse, ou tape 5 fois rapidement sur le titre « Make Love Make Noël ». Toutes les cases s'ouvrent, uniquement sur ton appareil.
- En mode aperçu, le bouton **Tout refermer** remet les cases et le bracelet à zéro.
- Pour revoir l'écran du code, ouvre le site en navigation privée.

## Modifier un texte

Ouvre `index.html` dans un éditeur de texte. Cherche le bloc `À PERSONNALISER` : il y a une ligne par jour, du 1er au 24. Sur chaque ligne, `t` est le titre de la case, `m` le message et `c` un bonus facultatif.

Tu peux aussi modifier le fichier directement sur GitHub : clique sur `index.html`, puis sur l'icône crayon, et enfin sur **Commit changes**. Le site se met à jour en une minute environ.

## Bon à savoir

Un dépôt public peut être consulté par n'importe qui qui le trouve, avec ses photos, ses vidéos et ses musiques. Donne-lui un nom discret. Si tu veux un dépôt privé, il faut un compte GitHub Pro.
