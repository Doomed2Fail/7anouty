# 7anouty : TP 1 Nuxt 3

**Application en ligne (Netlify) :** https://7anoutyy.netlify.app/  
**Catalogue des produits :** https://7anoutyy.netlify.app/products

Application boutique réalisée par **ER-RAFIY Taha Amine** et **SAADEDDINE Zineb** avec **Nuxt 3**, **Vue 3** et **Tailwind CSS**, consommant l'API publique [Fake Store API](https://fakestoreapi.com/products).

## Aperçu

### Page d'accueil (`/`)
![Page d'accueil 7anouty](screenshots/home.jpg)

### Catalogue des produits (`/products`)
![Catalogue des produits 7anouty](screenshots/products.jpg)

### Détail d'un produit (`/products/:id`)
![Détail d'un produit 7anouty](screenshots/product-details.jpg)

## Structure du projet

```text
7anouty/
├── nuxt.config.ts              # Configuration Nuxt 3 & module Tailwind CSS
├── assets/
│   └── css/
│       └── tailwind.css        # Directives Tailwind & thème Windows XP
├── layouts/
│   ├── default.vue             # Layout par défaut (Home, About)
│   └── products.vue            # Layout personnalisé pour les pages produits
├── pages/
│   ├── index.vue               # Route /
│   ├── about.vue               # Route /about
│   └── products/
│       ├── index.vue           # Route /products
│       └── [id].vue            # Route dynamique /products/:id
└── components/
    ├── ProductCard.vue         # Carte produit auto-importée
    └── ProductDetails.vue      # Fiche détail produit auto-importée
```

## Notions couvertes

- Routage automatique basé sur le dossier `pages/` et routes dynamiques `[id].vue` (`useRoute().params`)
- Mises en page réutilisables avec `layouts/default.vue` et `layouts/products.vue` (`definePageMeta`)
- Auto-import des composants dans `components/`
- Récupération des données produits via `useFetch()`
- Styling avec `@nuxtjs/tailwindcss` et `assets/css/tailwind.css`

## Installation & lancement

```bash
npm install
npm run dev
```

Application accessible sur `http://localhost:3000`.

## Auteurs 
- ER-RAFIY TAHA AMINE
- SAADEDDINE ZINEB
