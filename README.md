# ![Logo OhMyFood](./assets/images/logo/ohmyfood@2x.svg)

OhMyFood est un site vitrine permettant de réserver le menu qui convient parmi une sélection de restaurants gastronomiques. Ce README fournit un aperçu du projet, des instructions d'installation et des directives d'utilisation.

## Table des matières

1. [Aperçu du projet](#aperçu-du-projet)
2. [Fonctionnalités](#fonctionnalités)
3. [Technologies](#technologies)
4. [Installation](#installation)
5. [Utilisation](#utilisation)
6. [Structure du projet](#structure-du-projet)
7. [Compilation Sass](#compilation-sass)
8. [Déploiement](#déploiement)

## Aperçu du projet

OhMyFood permet aux utilisateurs de découvrir une sélection de restaurants à Paris, Belleville, et de consulter le détail de chaque établissement (menu par catégories, favoris, description). Le site est entièrement statique, sans backend ni base de données.

## Fonctionnalités

- Page d'accueil présentant le fonctionnement du service et la liste des restaurants disponibles
- Page de détail par restaurant avec menu organisé en catégories (entrées, plats, desserts)
- Ajout d'un plat aux favoris (icône cœur animée)
- Bandeau de localisation (Paris, Belleville)
- Écran de chargement animé au démarrage
- Interface responsive adaptée mobile, tablette et desktop

## Technologies

- HTML5
- Sass / SCSS
- CSS3 (animations, Flexbox, Grid)
- Font Awesome (icônes)
- Google Fonts (Roboto, Shrikhand)

## Installation

Pour configurer le projet localement, suivez ces étapes :

1. Clonez le dépôt :
```bash
git clone https://github.com/Farid83300/ohmyfood
```
2. Accédez au répertoire du projet :
```bash
cd ohmyfood
```

Aucune dépendance à installer : le site est statique et ne nécessite ni Node.js, ni serveur backend.

## Utilisation

Ouvrez simplement le fichier `index.html` dans votre navigateur, ou servez le dossier avec un petit serveur local (recommandé pour éviter les problèmes de chemins relatifs) :

```bash
npx serve .
```

Ouvrez votre navigateur et accédez à l'URL affichée (par défaut [http://localhost:3000](http://localhost:3000)) pour voir l'application.

## Structure du projet

```
ohmyfood/
├── index.html                  # Page d'accueil
├── restaurants/                # Pages de détail des restaurants
│   ├── a-la-francaise.html
│   ├── la-note-enchantee.html
│   ├── la-palette-du-gout.html
│   └── le-delice-des-sens.html
├── assets/
│   ├── css/style.css           # CSS compilé (utilisé par les pages HTML)
│   └── images/                 # Logo et photos des restaurants
└── scss/                       # Sources Sass (partiels par composant)
    ├── _base.scss
    ├── _header.scss
    ├── _footer.scss
    ├── _buttons.scss
    ├── _heart.scss
    ├── _home.scss
    ├── _restaurant.scss
    ├── _loader.scss
    ├── _animations.scss
    ├── _variables.scss
    └── style.scss
```

## Compilation Sass

Les fichiers HTML chargent `assets/css/style.css`, généré à partir des sources Sass du dossier `scss/`. Pour modifier les styles, éditez les partiels dans `scss/` puis recompilez :

```bash
sass scss/style.scss assets/css/style.css --style compressed
```

> Le dossier `sass/` contient une version antérieure/alternative du style et n'est pas utilisé par les pages HTML actuelles.

## Déploiement

Le projet est un site statique : il peut être déployé tel quel sur Vercel, Netlify, GitHub Pages ou tout hébergeur de fichiers statiques, sans configuration de build ni variable d'environnement.
