# Base de données PostgreSQL

La base de données stocke les informations durables de l'application :

- les apprentis ;
- les présences ;
- les sprints.

## Avant de commencer

Avant d'écrire des routes API, il faut savoir quelles données l'application doit
conserver. PostgreSQL jouera le rôle de source de vérité : le navigateur ne
stocke pas durablement les présences.

Notions à comprendre :

- une table représente un type de donnée ;
- une clé primaire identifie une ligne ;
- une clé étrangère relie deux tables ;
- une contrainte évite les données incohérentes.

## Modèle relationnel minimal

```text
apprentis 1 ─── n presences
sprints   indépendants des présences
```

## Table `apprentis`

```sql
CREATE TABLE apprentis (
  id SERIAL PRIMARY KEY,
  nom VARCHAR(100) NOT NULL,
  prenom VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL
);
```

## Table `presences`

```sql
CREATE TABLE presences (
  id SERIAL PRIMARY KEY,
  apprenti_id INTEGER NOT NULL REFERENCES apprentis(id) ON DELETE CASCADE,
  date_presence DATE NOT NULL,
  statut VARCHAR(30) NOT NULL CHECK (
    statut IN (
      'ecole',
      'entreprise',
      'teletravail',
      'conge',
      'arret_maladie',
      'absence'
    )
  ),
  UNIQUE (apprenti_id, date_presence)
);
```

## Table `sprints`

```sql
CREATE TABLE sprints (
  id SERIAL PRIMARY KEY,
  nom VARCHAR(100) NOT NULL,
  date_debut DATE NOT NULL,
  date_fin DATE NOT NULL,
  CHECK (date_fin >= date_debut)
);
```

## Exemple d'insertion

```sql
INSERT INTO apprentis (nom, prenom, email)
VALUES ('Lovelace', 'Ada', 'ada.lovelace@example.test');
```

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- un fichier `database/schema.sql` contenant les tables principales ;
- éventuellement un fichier `database/seed.sql` avec quelques données de test ;
- une capture ou un copier-coller montrant qu'une requête `SELECT` fonctionne.

## Checkpoint

- [ ] J'exécute le script de création des tables dans PostgreSQL sans erreur.
- [ ] Je lance `SELECT * FROM apprentis;` et j'obtiens une réponse, même vide.
- [ ] J'insère deux apprentis avec le même email et PostgreSQL refuse le second.
- [ ] J'insère deux présences pour le même `apprenti_id` et la même `date_presence`
      et PostgreSQL refuse le doublon.
- [ ] J'insère une présence avec un statut invalide, par exemple `present`, et
      PostgreSQL renvoie une erreur de contrainte.

## Exercice

Ajoutez trois apprentis et cinq présences dans la base.

## Erreurs fréquentes

- Stocker le nom complet dans un seul champ sans raison.
- Oublier la contrainte d'unicité sur `(apprenti_id, date_presence)`.
- Utiliser un statut non prévu par la liste.

## Pour aller plus loin

- Créer un type PostgreSQL `ENUM` pour les statuts.
- Ajouter des colonnes `created_at` et `updated_at`.

## Passage à l'étape suivante

Une fois le schéma créé et testé, vous pouvez passer au backend. Le rôle
d'Express sera de recevoir les requêtes du navigateur et de lire ou modifier les
données dans PostgreSQL.
