# Tenex-Lab Calendrier

![Logo Tenex-Lab](assets/images/tenex-lab-logo.png){ .tenex-home-logo }

Bienvenue dans la documentation pédagogique du projet **Tenex-Lab Calendrier**.

Ce projet a pour objectif de remplacer un fichier Excel de suivi des présences
d'apprentis par une application web construite avec :

- HTML
- CSS
- JavaScript
- Node.js
- Express
- PostgreSQL

Le site est organisé comme une documentation technique progressive, dans un
style proche de MDN : chaque notion est expliquée, illustrée par des exemples,
puis consolidée par des checkpoints et des exercices.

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

## Objectif pédagogique

À la fin du projet, vous devez être capable de :

- concevoir une base de données relationnelle simple ;
- exposer des routes HTTP avec Express ;
- connecter un serveur Node.js à PostgreSQL ;
- créer une interface web consommant une API ;
- importer et exporter des données au format CSV ;
- produire un rendu final documenté, testable et maintenable.

!!! note "Important"
    Cette documentation ne fournit pas l'application complète. Elle sert de
    guide pour construire progressivement votre propre solution.

## Parcours conseillé

1. Lire la présentation du projet.
2. Installer l'environnement.
3. Concevoir la base PostgreSQL.
4. Créer le serveur Express.
5. Implémenter les API une par une.
6. Construire l'interface calendrier.
7. Ajouter les fonctionnalités CSV et statistiques.
8. Préparer le rendu final.

## Exemple de donnée métier

```json
{
  "apprenti": "Ada Lovelace",
  "date_presence": "2026-09-14",
  "statut": "ecole"
}
```

## Checkpoint

- [ ] Je peux montrer en une phrase écrite le problème que l'application remplace
      dans le fichier Excel.
- [ ] Je peux lister dans mes notes les six technologies du projet : HTML, CSS,
      JavaScript, Node.js, Express et PostgreSQL.
- [ ] Je peux cocher une première étape de travail dans le parcours conseillé
      avant de commencer à coder.

## Pour aller plus loin

- Lire la documentation MDN sur HTTP.
- Revoir les bases de SQL avant de commencer PostgreSQL.
- Tester régulièrement chaque route API avec un outil comme `curl`, Postman ou Insomnia.
