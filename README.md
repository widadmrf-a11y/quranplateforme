# NOOR — Quranic Journey

Plateforme web de lecture, recherche, favoris et mémorisation du Coran.

## Fonctionnalités
- Liste des sourates via AlQuran Cloud
- Lecture arabe et traduction française / anglaise
- Recherche de mots dans le Coran
- Mémorisation avec masquage/révélation
- Favoris et progression enregistrés dans LocalStorage
- Lecture audio des ayat (récitateur Mishary Alafasy)
- Interface responsive, arabe RTL et français

## Lancer en local
Ouvrir `index.html` dans un navigateur. Pour un meilleur fonctionnement, utiliser un serveur local :
- VS Code : extension Live Server → clic droit `index.html` → Open with Live Server
- ou `python -m http.server 5500` puis ouvrir `http://localhost:5500`

## Déployer sur Render
1. Créer un repository GitHub et y téléverser `index.html`, `style.css`, `app.js`.
2. Render → New → Static Site.
3. Connecter le repository.
4. Build command : laisser vide.
5. Publish directory : `.` (point).
6. Create Static Site.

## API
AlQuran Cloud : https://alquran.cloud/api

Note : le site utilise une API publique externe. Une connexion Internet est nécessaire. Les favoris et la progression sont stockés dans le navigateur de l'utilisateur et ne sont pas synchronisés entre appareils.
