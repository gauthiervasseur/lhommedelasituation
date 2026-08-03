# L'Homme de la Situation

Site vitrine du film, en HTML/CSS statique, pensé pour être servi directement par GitHub Pages.

## Structure

```
index.html            Accueil
notre-projet.html      Notre projet
comite-impact.html     Comité d'impact
contribuer.html         Contribuer
contact.html            Nous contacter
assets/css/style.css     Styles partagés
assets/js/script.js       Menu mobile
assets/img/                Images
```

Chaque page partage le même header/footer ; il n'y a pas de build step, pas de dépendance.

## Aperçu local

```
python3 -m http.server 8000
```
puis ouvrir http://localhost:8000

## Publier sur GitHub Pages

Dans les paramètres du dépôt GitHub : Settings → Pages → Source → Deploy from a branch → `main` / `/ (root)`.

## Mettre à jour le site

Le contenu et le design peuvent être modifiés directement dans les fichiers HTML/CSS ci-dessus.
