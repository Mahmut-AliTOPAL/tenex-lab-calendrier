# Connexion à PostgreSQL

Le package `pg` permet à Node.js de communiquer avec PostgreSQL.

## Style de modules utilisé

Cette page utilise la syntaxe **ES modules** :

```js
import pg from "pg";
export const pool = new Pool();
```

En CommonJS, le même principe s'écrirait plutôt :

```js
const pg = require("pg");
```

Le projet doit donc contenir un `package.json` avec `"type": "module"` :

```json
{
  "type": "module",
  "dependencies": {
    "dotenv": "^16.0.0",
    "pg": "^8.0.0"
  }
}
```

!!! warning "Imports refusés"
    Sans `"type": "module"`, Node.js peut refuser `import pg from "pg";`.
    Choisissez un style de modules et gardez-le dans tous les fichiers backend.

## Installer le package

```bash
npm install pg dotenv
```

## Créer un pool de connexions

Dans le fichier `src/db/pool.js`, ajoutez :

```js
import pg from "pg";
import "dotenv/config";

const { Pool } = pg;

export const pool = new Pool({
  connectionString: process.env.DATABASE_URL
});
```

## Tester une requête

Dans un fichier temporaire comme `src/test-db.js`, ajoutez :

```js
import { pool } from "./db/pool.js";

const result = await pool.query("SELECT NOW()");
console.log(result.rows[0]);
```

## Utiliser des requêtes paramétrées

Ne construisez pas vos requêtes SQL avec des chaînes concaténées.

Dans une fonction de route ou de service, utilisez plutôt :

```js
const result = await pool.query(
  "SELECT * FROM apprentis WHERE id = $1",
  [id]
);
```

!!! warning "Injection SQL"
    Une requête construite avec une concaténation de chaînes peut permettre à un
    utilisateur d'exécuter du SQL non prévu.

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `src/db/pool.js` qui exporte `pool` ;
- un fichier `.env.example` documentant `DATABASE_URL` ;
- une preuve que `SELECT NOW();` fonctionne depuis Node.js.

## Checkpoint

- [ ] Je vérifie que `.env` contient une variable `DATABASE_URL`.
- [ ] J'exécute `SELECT NOW();` depuis Node.js et j'obtiens une date en sortie.
- [ ] J'exécute une requête paramétrée avec `$1`, par exemple une recherche
      d'apprenti par `id`.
- [ ] Je vérifie que `src/db/pool.js` contient bien `export const pool`.
- [ ] Je coupe volontairement PostgreSQL et je constate que le serveur affiche
      une erreur de connexion compréhensible.

## Exercice

Créez une fonction `findAllApprentis()` qui renvoie tous les apprentis.

## Erreurs fréquentes

- Oublier de démarrer PostgreSQL.
- Mal orthographier `DATABASE_URL`.
- Utiliser `localhost:3000` au lieu du port PostgreSQL.

## Pour aller plus loin

- Créer un fichier de configuration dédié.
- Ajouter un test de santé de la base sur `/api/health`.
