# Rendu final

Le rendu final doit permettre d'évaluer une application installable, testable et
compréhensible.

## Avant de commencer

Cette étape ne consiste pas à ajouter beaucoup de nouvelles fonctionnalités. Elle
sert surtout à rendre le projet vérifiable par une autre personne.

Ce que vous devez obtenir avant de rendre :

- un projet lançable depuis les instructions ;
- une base recréable ;
- une démonstration courte des fonctionnalités principales.

## Éléments attendus

- code source complet ;
- scripts SQL ;
- instructions d'installation ;
- fichier `.env.example` ;
- jeu de données de démonstration ;
- documentation courte dans `README.md` ;
- démonstration orale ou vidéo selon les consignes de l'enseignant.

## README minimal

```md
# Tenex-Lab Calendrier

## Installation

npm install

## Configuration

Copier .env.example vers .env puis adapter DATABASE_URL.

## Lancement

npm run dev
```

## Vérifications avant rendu

- l'application démarre sur un poste vierge ;
- les scripts SQL créent les tables ;
- les routes principales répondent ;
- l'interface permet de modifier une présence ;
- aucun secret n'est versionné ;
- le code est lisible et organisé.

## Checkpoint

- [ ] Le dépôt contient un `README.md` avec les commandes d'installation et de
      lancement.
- [ ] Le dépôt contient un fichier `.env.example` sans mot de passe réel.
- [ ] Un autre apprenant peut exécuter `npm install` puis lancer le projet à
      partir des instructions.
- [ ] Les scripts SQL permettent de recréer les tables sur une base vide.
- [ ] Une démonstration montre dans le navigateur la modification d'une présence
      et l'export CSV.

## Exercice

Préparez une démonstration de 5 minutes :

1. présentation du besoin ;
2. affichage du calendrier ;
3. modification d'une présence ;
4. export CSV ;
5. explication rapide de l'architecture.

## Erreurs fréquentes

- Rendre un projet qui fonctionne uniquement sur votre machine.
- Oublier les scripts SQL.
- Oublier d'expliquer les limites connues.

## Pour aller plus loin

- Ajouter une suite de tests automatisés.
- Déployer une version de démonstration.
