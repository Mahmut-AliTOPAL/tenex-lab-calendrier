# Présentation du projet

Tenex-Lab Calendrier est une application web de gestion des présences pour des
apprentis.

Dans le fonctionnement actuel, chaque apprenti complète un fichier Excel en
indiquant son statut pour chaque jour du mois :

- école ;
- entreprise ;
- télétravail ;
- congé ;
- arrêt maladie ;
- absence.

L'application cible doit rendre cette saisie plus fiable, plus lisible et plus
facile à exploiter.

## Problème à résoudre

Un fichier Excel partagé présente plusieurs limites :

- risque de modification accidentelle ;
- absence de validation des données ;
- difficulté à historiser les modifications ;
- statistiques difficiles à produire ;
- import ou export souvent manuel ;
- structure peu adaptée à une application web.

## Solution attendue

Vous devez construire une application web composée de trois parties :

| Partie | Rôle |
|---|---|
| Interface web | Afficher le calendrier et permettre la saisie |
| Serveur Express | Exposer les routes API |
| Base PostgreSQL | Stocker les apprentis, présences et sprints |

!!! note "Le fil rouge du projet"
    1. On commence par les données : PostgreSQL stocke les apprenants, les
       présences et les sprints.
    2. On crée ensuite une API : Express permet au navigateur de demander ou
       modifier les données.
    3. On construit enfin l'interface : HTML, CSS et JavaScript affichent le
       calendrier et envoient les actions à l'API.

    ```text
    Navigateur → API Express → PostgreSQL
    PostgreSQL → API Express → Navigateur
    ```

## Exemple de scénario utilisateur

1. Un utilisateur ouvre le calendrier du mois.
2. Il sélectionne un apprenti.
3. Il modifie le statut d'une journée.
4. Le navigateur envoie toujours une requête `POST /api/presences` au serveur.
5. Le serveur crée la présence si elle n'existe pas encore, ou la met à jour si
   elle existe déjà pour le même apprenti et la même date.
6. L'interface affiche la nouvelle valeur.

Cette opération s'appelle un **upsert** : elle combine une création possible
avec une modification possible dans une seule route.

```mermaid
sequenceDiagram
  participant UI as Navigateur
  participant API as Express
  participant DB as PostgreSQL
  UI->>API: POST /api/presences
  API->>DB: INSERT ... ON CONFLICT DO UPDATE
  DB-->>API: Présence créée ou mise à jour
  API-->>UI: JSON de la présence
```

!!! warning "À ne pas faire"
    Ne commencez pas par coder toute l'interface. Définissez d'abord les données
    que votre application doit manipuler.

## Checkpoint

- [ ] Je produis un court schéma ou une capture de notes qui montre les trois
      couches : navigateur, serveur Express et PostgreSQL.
- [ ] Je peux écrire un exemple de requête `POST /api/presences` avec
      `apprenti_id`, `date_presence` et `statut`.
- [ ] Je peux expliquer à partir du diagramme Mermaid où se fait l'upsert de la
      présence.

## Exercice

Rédigez trois user stories pour le projet.

Exemple :

> En tant qu'apprenti, je veux modifier mon statut pour une journée afin de
> signaler que je suis en entreprise.

## Pour aller plus loin

- Comparer un fichier tableur et une base relationnelle.
- Identifier les règles métier qui doivent être validées par le serveur.
