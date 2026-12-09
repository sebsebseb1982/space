# Trou noir 🕳️

Page HTML autonome affichant un trou noir animé en temps réel (WebGL), inspiré de la vidéo
`o55a5zqngj6i1.mp4` : disque d'accrétion orangé en rotation différentielle, effet Doppler,
lentille gravitationnelle, anneau de photons et champ d'étoiles en arrière-plan.

Aucune dépendance externe — un seul fichier : `index.html`.

## Aperçu

- **Rendu** : ray-marching « pseudo-géodésique » dans un shader GLSL (courbure de la lumière
  autour de l'horizon, disque d'accrétion incliné, image lenticulée de la face éloignée du
  disque au-dessus de l'ombre).
- **Disque** : rotation képlérienne (plus rapide au centre), turbulence procédurale,
  dégradé de température blanc → orange → rouge, boost Doppler (le côté qui s'approche
  est plus lumineux).
- **Ambiance** : champ d'étoiles scintillant, nébulosité chaude, brume ambiante, grain
  filmique, vignette, tonemapping ACES.
- **Performance** : résolution adaptive (baisse automatiquement la définition si les images
  ne suivent pas), pause quand l'onglet est masqué, gestion de la perte de contexte WebGL.

## Publication sur GitHub Pages

1. Poussez le dépôt sur GitHub (la branche `main` contient `index.html` à la racine) :

   ```bash
   git add index.html README.md
   git commit -m "Ajout de la page trou noir"
   git push origin main
   ```

2. Sur GitHub : **Settings** → **Pages** → sous *Build and deployment*, choisissez
   **Deploy from a branch**, branche `main`, dossier `/ (racine)` → **Save**.

3. La page est disponible quelques secondes/miutes après à l'adresse :

   ```
   https/<votre-utilisateur>.github.io/black-hole/
   ```

## Développement local

Ouvrez simplement `index.html` dans un navigateur récent (Chrome, Firefox, Edge, Safari),
ou servez le dossier :

```bash
python -m http.server 8000
# puis http://localhost:8000
```
