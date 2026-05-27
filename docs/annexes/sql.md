# Annexes SQL

Cette annexe rassemble des exemples SQL utiles pour le projet.

## Créer la base

```sql
CREATE DATABASE tenex_lab;
```

## Supprimer les tables

```sql
DROP TABLE IF EXISTS presences;
DROP TABLE IF EXISTS sprints;
DROP TABLE IF EXISTS apprentis;
```

## Schéma complet minimal

```sql
CREATE TABLE apprentis (
  id SERIAL PRIMARY KEY,
  nom VARCHAR(100) NOT NULL,
  prenom VARCHAR(100) NOT NULL,
  email VARCHAR(255) UNIQUE NOT NULL
);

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

CREATE TABLE sprints (
  id SERIAL PRIMARY KEY,
  nom VARCHAR(100) NOT NULL,
  date_debut DATE NOT NULL,
  date_fin DATE NOT NULL,
  CHECK (date_fin >= date_debut)
);
```

## Données de test

```sql
INSERT INTO apprentis (nom, prenom, email) VALUES
  ('Lovelace', 'Ada', 'ada.lovelace@example.test'),
  ('Turing', 'Alan', 'alan.turing@example.test');

INSERT INTO presences (apprenti_id, date_presence, statut) VALUES
  (1, '2026-09-14', 'ecole'),
  (1, '2026-09-15', 'entreprise'),
  (2, '2026-09-14', 'teletravail');

INSERT INTO sprints (nom, date_debut, date_fin) VALUES
  ('Sprint 1', '2026-09-07', '2026-09-18');
```

## Requêtes utiles

```sql
SELECT * FROM apprentis ORDER BY nom, prenom;

SELECT * FROM presences
WHERE date_presence >= '2026-09-01'
  AND date_presence < '2026-10-01';

SELECT statut, COUNT(*)
FROM presences
GROUP BY statut;
```

## Checkpoint

- [ ] Je sais recréer le schéma.
- [ ] Je sais insérer des données de test.
- [ ] Je sais écrire une requête de vérification.

## Pour aller plus loin

- Ajouter des index sur les colonnes filtrées souvent.
- Ajouter un script `reset.sql` pour repartir d'une base propre.
