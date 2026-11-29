# Publication du site avec GitHub Pages

Le site est un site statique : HTML et CSS, sans backend ni dépendance à un service propriétaire.

## 1. Créer le dépôt

Dans GitHub, créer un dépôt public nommé `ia-commune` sous le compte ou l'organisation qui portera le projet. Ne pas activer de modèle ou de licence supplémentaire si les fichiers de licence de ce dépôt sont conservés.

## 2. Envoyer les fichiers

Extraire l'archive et envoyer le contenu du dossier `ia-commune/` à la racine du dépôt. Le fichier `index.html` doit être à la racine.

Avec Git en local :

```bash
cd ia-commune
git init
git add .
git commit -m "Initial project website and documentation"
git branch -M main
git remote add origin https://github.com/OWNER/ia-commune.git
git push -u origin main
```

Remplacer `OWNER` par le compte ou l'organisation réellement choisi.

## 3. Activer GitHub Pages

Dans le dépôt : Settings → Pages → Build and deployment → Deploy from a branch → `main` → `/ (root)` → Save.

GitHub affichera l'URL publique du site après le déploiement.

## 4. Avant l'annonce publique

- Remplacer le nom de travail si le collectif en choisit un autre.
- Ajouter un canal de contact réellement géré par le collectif.
- Faire valider le manifeste et les règles de décision collective.
- Faire relire les affirmations juridiques et techniques.
- Vérifier les licences de chaque modèle envisagé.
- Ne pas activer de formulaire de dons avant de disposer d'un cadre légal capable de recevoir et gérer les fonds.
- Vérifier la politique GenAI de chaque financeur. Voir `docs/provenance-ia.html`.
