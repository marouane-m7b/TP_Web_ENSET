# TP Google - Clone de la Page d'Accueil

## Description
Ce projet est un exercice pratique de CSS qui reproduit l'interface de la page d'accueil de Google.

## Fichiers du Projet
- `index.html` - Structure HTML de la page
- `style.css` - Styles CSS pour la mise en forme
- `google.png` - Logo Google
- `musashi.jpg` - Image de profil d'exemple

## Fonctionnalités
- Barre de navigation supérieure avec liens Gmail et Images
- Logo Google centré
- Barre de recherche avec icônes (recherche, micro, caméra)
- Boutons "Google Search" et "I'm Feeling Lucky"
- Pied de page avec liens informatifs

## Technologies Utilisées
- HTML5
- CSS3
- Google Material Icons

## Explication du Code

### Structure HTML
- **`.top-bar`** : Barre de navigation supérieure contenant les liens Gmail/Images, l'icône apps et la photo de profil
- **`.main`** : Section centrale avec le logo Google, la barre de recherche et les boutons
- **`.search-box-inner`** : Conteneur de la barre de recherche avec input et icônes
- **`.footer`** : Pied de page divisé en deux sections (gauche et droite) pour les liens

### Techniques CSS Principales
- **Flexbox** : Utilisé pour aligner et espacer les éléments (`.top-bar`, `.search-box-inner`)
- **Positionnement** : Centrage vertical et horizontal des éléments principaux
- **Effets hover** : Transitions douces sur les liens, icônes et images
- **Border-radius** : Coins arrondis pour la photo de profil et la barre de recherche
- **Box-shadow** : Ombres pour donner de la profondeur lors du focus

### Points Clés
- Les icônes utilisent la bibliothèque Material Symbols de Google
- La barre de recherche change d'apparence au focus (`:focus-within`)
- Tous les éléments interactifs ont des effets de survol pour améliorer l'UX

## Comment Utiliser
1. Ouvrez le fichier `index.html` dans votre navigateur web
2. La page d'accueil Google s'affichera

## Auteur
Projet réalisé dans le cadre du cours Web à l'ENSET
