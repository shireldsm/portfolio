# Portfolio – Shirel Desmelliers

## Description

Portfolio personnel réalisé en HTML et CSS dans le cadre du BTS CIEL (Cybersécurité, Informatique, Réseau et Électronique).
Il présente mon parcours, mon CV, les travaux pratiques réalisés en cours (formulaires, Flexbox, Media Queries) ainsi qu'une vidéo tutoriel, et propose un moyen de me contacter.

## Liste des pages

| Page | Fichier | Contenu |
|------|---------|---------|
| Accueil | [index.html](index.html) | Présentation, formation, objectifs et centres d'intérêt |
| CV | [cv.html](cv.html) | Curriculum vitae |
| Réalisations | [realisations.html](realisations.html) | Travaux pratiques et vidéo tech réalisée |
| Contact | [contact.html](contact.html) | Formulaire / informations de contact |
| Mentions légales | [reglementations/mentionslegales.html](reglementations/mentionslegales.html) | Mentions légales du site |

### Travaux pratiques

| TP | Fichier | Description |
|----|---------|-------------|
| Formulaires | [tp/formulaire/inscription.html](tp/formulaire/inscription.html) | Page d'inscription avec formulaire HTML accessible et validation affichée en CSS |
| Flexbox | [tp/flexbox/tp_flexbox.html](tp/flexbox/tp_flexbox.html) | Galerie de cartes responsive réalisée avec Flexbox |
| Media Queries | [tp/media-queries/tp_media-queries.html](tp/media-queries/tp_media-queries.html) | Page responsive en Mobile First adaptée à la taille et à l'orientation de l'écran |

## Design et inspiration

Le site s'inspire de l'univers **terminal / cyberpunk** : un fond bleu nuit, des accents rose néon et des clins d'œil à la ligne de commande (`> whoami`, `> cat cv.txt`, `./contact.sh`…).

- **Couleurs :** bleu nuit `#0d1224`, rose néon `#ff2e88`, blanc et gris clair `#a9afc4`
- **Police :** Share Tech Mono (Google Fonts)
- **Effet néon :** `text-shadow` sur les éléments en rose, fines bordures roses entre les sections
- **Responsive :** conçu en Mobile First, avec une media query à partir de 768 px (menu horizontal, contenu centré, cartes en plusieurs colonnes)

## Technologies

- HTML5
- CSS3 (Flexbox, media queries)
- Git et GitHub Pages pour l'hébergement

## Arborescence

```
├── index.html
├── cv.html
├── realisations.html
├── contact.html
├── reglementations/
│   └── mentionslegales.html
├── css/
│   └── style.css
├── img/
└── tp/
    ├── flexbox/
    ├── formulaire/
    └── media-queries/
```

## Site en ligne

👉 [https://shireldsm.github.io/portfolio/](https://shireldsm.github.io/portfolio/)
