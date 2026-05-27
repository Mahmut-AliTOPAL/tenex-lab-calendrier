# Arborescence de l'application

Une arborescence claire facilite la maintenance du projet.

Vous ne devez pas créer tous les fichiers dès le premier jour. La documentation
vous fera créer les fichiers progressivement.

## Arborescence minimale au démarrage

Au début du projet, créez seulement les fichiers nécessaires pour lancer un
serveur, préparer la connexion à la base et afficher une première page.

```text
tenex-lab-calendrier/
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── app.js
├── src/
│   ├── db/
│   │   └── pool.js
│   └── server.js
├── database/
│   └── schema.sql
├── .env.example
└── package.json
```

## Arborescence cible en fin de projet

En fin de projet, l'application peut être organisée de manière plus complète,
avec des routes séparées, des fichiers dédiés à l'import/export et des scripts
SQL de démonstration.

```text
tenex-lab-calendrier/
├── docs/
├── public/
│   ├── index.html
│   ├── css/
│   │   └── style.css
│   └── js/
│       ├── app.js
│       ├── api.js
│       ├── calendrier.js
│       ├── export-csv.js
│       └── import-csv.js
├── src/
│   ├── db/
│   │   └── pool.js
│   ├── routes/
│   │   ├── apprentis.routes.js
│   │   ├── presences.routes.js
│   │   ├── sprints.routes.js
│   │   ├── export.routes.js
│   │   ├── import.routes.js
│   │   └── statistiques.routes.js
│   ├── services/
│   └── server.js
├── database/
│   ├── schema.sql
│   └── seed.sql
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Rôle des dossiers

| Dossier | Rôle |
|---|---|
| `public/` | Fichiers servis au navigateur |
| `src/` | Code serveur Node.js |
| `src/routes/` | Routes Express |
| `src/db/` | Connexion à PostgreSQL |
| `database/` | Scripts SQL |
| `docs/` | Documentation MkDocs |

## Exemple de séparation

Le fichier `server.js` doit rester lisible. Les exemples de cette documentation
utilisent la syntaxe **ES modules** avec `import` et `export`.

Pour que ce style fonctionne, `package.json` doit contenir :

```json
{
  "type": "module",
  "scripts": {
    "start": "node src/server.js",
    "dev": "nodemon src/server.js"
  }
}
```

!!! warning "CommonJS ou ES modules"
    En CommonJS, on écrit `const express = require("express")`. Dans ce projet,
    on utilise ES modules, donc on écrit `import express from "express"`. Sans
    `"type": "module"`, Node.js peut refuser les imports.

```js
import express from "express";
import apprentisRoutes from "./routes/apprentis.routes.js";

const app = express();

app.use(express.json());
app.use("/api/apprentis", apprentisRoutes);

app.listen(3000);
```

## Checkpoint

- [ ] Je sais où placer le code client.
- [ ] Je sais où placer le code serveur.
- [ ] Je sais où placer les scripts SQL.
- [ ] Je sais pourquoi les exemples utilisent `import` au lieu de `require`.

## Exercice

Créez l'arborescence minimale du projet, sans encore implémenter les routes.

## Erreurs fréquentes

- Mettre tout le code dans `server.js`.
- Mélanger SQL, HTML et routes API dans le même fichier.
- Placer le fichier `.env` dans `public/`.

## Pour aller plus loin

- Ajouter un dossier `tests/`.
- Ajouter une documentation technique dans `docs/`.
