# Carte Produit Stylisée

Projet intermédiaire HTML/CSS (Akieni Academy — Phase 2).

L’idée est simple : reproduire une carte produit type e-commerce (Jumia, Amazon), avec un rendu propre et une palette sombre.

## Contenu

Trois cartes de montres (300×400 px) :

| Produit | Prix | Badge |
| --- | --- | --- |
| Hamilton Frogman | 850 000 FCFA | Promo |
| Hamilton Pilot | 640 000 FCFA | En stock |
| Mido Jubilee | 750 000 FCFA | Promo |

Chaque carte contient :

- l’image du produit
- le nom et une courte description
- le prix en FCFA
- les étoiles de notation
- un badge (Promo ou En stock)
- un bouton favoris
- un bouton « Ajouter au panier »

## Techniques utilisées

- `box-shadow` et `border` sur les cartes
- effets au survol (`:hover`) : agrandissement et ombre plus marquée
- variations entre les cartes avec `:nth-child`
- police **Poppins** (Google Fonts)
- fond sombre avec de légères lueurs dorées

## Fichiers

```
├── products.html
├── styles.css
├── images/
│   ├── product1.png
│   ├── product2.png
│   └── product3.png
└── README.md
```

## Lancer le projet

Ouvrir `products.html` dans le navigateur. Aucune installation n’est nécessaire.
