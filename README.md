 **MysteryMap**
 
 <img width="180" height="180" alt="image" src="https://github.com/user-attachments/assets/8a1bfbfd-bedc-46a5-b5c6-d3f9053c3888" />
 
[🇫🇷 Version Française](#-version-française) | [🇬🇧 English Version](#-english-version)




---

## 🇫🇷 Version Française

**MysteryMap** est un jeu web interactif basé sur la cartographie choroplèthe. Une carte des **96 départements de France métropolitaine** apparaît colorée **sans titre ni légende** : saurez-vous deviner ce qu'elle représente grâce aux contrastes géographiques et à votre intuition ?

### 🎮 Comment jouer ?
1. Observez la répartition des couleurs sur les 96 départements métropolitains (palettes neutres **Plasma**, **Cividis** ou **Bordeaux/Sable** pour ne pas donner d'indice visuel).
2. Choisissez la bonne réponse parmi les **4 propositions** (QCM).
3. Besoin d'aide ? Utilisez le bouton **Indice** pour révéler le département #1 et les valeurs min/max (divise les points de la manche par 2).
4. Enchaînez les **5 manches**, faites monter votre score et découvrez le **Top 5** ainsi que les valeurs exactes au survol de chaque département lors de la révélation.

### ✨ Fonctionnalités
- **60 thèmes OpenStreetMap** variés (gastronomie, patrimoine, mobilité, sport, nature, services…).
- **100 % autonome** : un seul fichier `index.html` prêt pour **GitHub Pages** (Leaflet.js).
- **Flux automatisés** : script Node.js (`scripts/update-osm.js`) et workflow **GitHub Actions** (`.github/workflows/update.yml`) inclus pour interroger l'**Overpass API** et mettre à jour les données automatiquement.
- **Mode Live** : possibilité de tester des requêtes Overpass API en direct depuis l'interface.

### 🚀 Déploiement sur GitHub Pages
1. Déposez `index.html` (et votre logo `logo.png`) à la racine de ce dépôt.
2. Allez dans **Settings → Pages**.
3. Sélectionnez la branche `main` et le dossier `/ (root)`, puis enregistrez.
4. *(Optionnel)* Ajoutez `scripts/update-osm.js` et `.github/workflows/update.yml` pour activer la mise à jour automatique des données OSM.

### 🙏 Remerciements
Un immense merci à **[OpenStreetMap](https://www.openstreetmap.org/)** et à tous ses contributeurs à travers le monde pour la richesse et l'ouverture de leurs données géographiques (`© les contributeurs d’OpenStreetMap`, licence ODbL).

Merci également à l'**Overpass API**, **Leaflet.js** et **geo.api.gouv.fr** qui rendent ce projet possible.

---

## 🇬🇧 English Version

**MysteryMap** is an interactive web game based on choropleth mapping. A map of the **96 departments of metropolitan France** is displayed **without any title or legend**: can you guess what data it represents using only geographic patterns and your intuition?

### 🎮 How to play?
1. Look closely at the color distribution across the 96 French departments (using neutral color palettes like **Plasma**, **Cividis**, or **Bordeaux/Sand** to avoid giving visual hints).
2. Pick the right answer among the **4 multiple-choice options**.
3. Need a clue? Click the **Hint** button to reveal the #1 department and min/max values (cuts the round's points in half).
4. Complete the **5 rounds**, build your streak, and explore the **Top 5** departments and exact values on hover during the reveal screen.

### ✨ Features
- **60 OpenStreetMap themes** across food, heritage, mobility, sports, nature, and public services.
- **Zero backend required**: a single `index.html` file ready for **GitHub Pages** (powered by Leaflet.js).
- **Automated data pipeline**: includes a Node.js script (`scripts/update-osm.js`) and a **GitHub Actions** workflow (`.github/workflows/update.yml`) to query the **Overpass API** and refresh data automatically.
- **Live mode**: test live Overpass API queries directly from the game interface.

### 🚀 Deploy on GitHub Pages
1. Place `index.html` (and your `logo.png`) at the root of this repository.
2. Go to **Settings → Pages**.
3. Select the `main` branch and `/ (root)` folder, then save.
4. *(Optional)* Add `scripts/update-osm.js` and `.github/workflows/update.yml` to enable automatic OSM data updates.

### 🙏 Acknowledgements
A huge thank you to **[OpenStreetMap](https://www.openstreetmap.org/)** and all its contributors worldwide for providing open, rich, and community-driven geographic data (`© OpenStreetMap contributors`, ODbL license).

Thanks also to **Overpass API**, **Leaflet.js**, and **geo.api.gouv.fr** for making this project possible.
