# Site de l'Espace Phénix

Site vitrine de l'Espace Phénix, 7 place du Villers, 29400 Lampaul-Guimiliau : https://espace-phenix.fr

Site statique (HTML, CSS, un peu de JS), sans build : le dossier `site/` est publié tel quel
sur GitHub Pages à chaque push sur `main` (`.github/workflows/site.yml`).

## Voir en local

```
python -m http.server 8080 --directory site
```

puis http://localhost:8080

## Organisation

- `site/*.html` : les 14 pages (+ `404.html`). Les styles de la maquette sont restés en ligne dans chaque page.
- `site/assets/site.css` : polices, focus, menu téléphone, barre « Prendre rendez-vous » et ajustements petits écrans.
- `site/assets/site.js` : ouverture / fermeture du menu téléphone.
- `site/assets/fonts/` : Montserrat et Bodoni Moda (SIL Open Font License), hébergées ici pour ne rien charger chez Google.
  Bodoni Moda remplace provisoirement la police Butler.
- `site/images/` : photos en WebP (moins de 130 Ko chacune) ; `*-mini.webp` pour les vignettes.
  `carte.webp` : plan fixe © les contributeurs d'OpenStreetMap.

## Règles de contenu

Ne pas modifier les textes sans l'accord de Marie-Aude. Aucune promesse de guérison, aucun tarif,
aucun avis ou chiffre inventé. Les mentions `[À FOURNIR]` / `[À CONFIRMER]` doivent disparaître avant l'annonce du site.

## Ajouter une photo

Exporter en WebP, 1200 px maximum sur le grand côté, qualité 70 à 80, et renseigner `width`, `height` et `alt`.
