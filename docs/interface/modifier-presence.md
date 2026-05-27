# Modifier une présence

Modifier une présence consiste à envoyer une requête au serveur lorsque
l'utilisateur change un statut dans le calendrier.

## Stratégie utilisée par le calendrier

Dans la grille, une cellule est identifiée par deux informations métier :

- l'apprenti ;
- la date.

L'interface utilise donc toujours :

```text
POST /api/presences
```

Cette route est un **upsert** :

- si la présence n'existe pas encore pour cet apprenti et cette date, elle est créée ;
- si elle existe déjà, elle est mise à jour.

Cette stratégie évite au navigateur de devoir connaître l'`id` technique de la
présence avant chaque modification.

!!! note "Pourquoi pas PUT ici ?"
    `PUT /api/presences/:id` nécessite de connaître l'identifiant de la présence.
    Dans une grille de calendrier, le geste naturel est plutôt : "pour cet
    apprenti, à cette date, je choisis ce statut". `POST /api/presences` avec
    upsert correspond directement à ce geste.

## Choix d'interface

Une cellule peut contenir une liste déroulante :

Dans le fichier `public/index.html`, une cellule du calendrier peut générer :

```html
<select data-apprenti-id="1" data-date="2026-09-14">
  <option value="">Non renseigné</option>
  <option value="ecole">École</option>
  <option value="entreprise">Entreprise</option>
  <option value="teletravail">Télétravail</option>
  <option value="conge">Congé</option>
  <option value="arret_maladie">Arrêt maladie</option>
  <option value="absence">Absence</option>
</select>
```

## Écouter le changement

Dans le fichier `public/js/calendrier.js`, ajoutez :

```js
document.addEventListener("change", async (event) => {
  if (!event.target.matches("select[data-apprenti-id]")) {
    return;
  }

  const select = event.target;

  await savePresence({
    apprenti_id: Number(select.dataset.apprentiId),
    date_presence: select.dataset.date,
    statut: select.value
  });
});
```

## Envoyer la modification

La fonction suivante envoie toujours `POST /api/presences`. Le serveur utilise
ensuite `ON CONFLICT (apprenti_id, date_presence)` pour créer ou mettre à jour la
ligne.

Dans le fichier `public/js/api.js`, ajoutez :

```js
async function savePresence(presence) {
  const response = await fetch("/api/presences", {
    method: "POST",
    headers: {
      "Content-Type": "application/json"
    },
    body: JSON.stringify(presence)
  });

  if (!response.ok) {
    throw new Error("Impossible d'enregistrer la présence");
  }

  return response.json();
}
```

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- une cellule de calendrier modifiable avec une liste de statuts ;
- une fonction frontend qui appelle `POST /api/presences` ;
- une preuve visible qu'une modification de statut est enregistrée.

## Checkpoint

- [ ] Je sais lire `dataset`.
- [ ] Je sais envoyer une requête `POST` utilisée comme upsert.
- [ ] Je sais afficher une erreur si la sauvegarde échoue.
- [ ] Je peux modifier deux fois la même cellule et vérifier que la base garde
      une seule présence pour le même apprenti et la même date.

## Exercice

Ajoutez un indicateur visuel pendant la sauvegarde :

- cellule en cours ;
- cellule enregistrée ;
- cellule en erreur.

## Erreurs fréquentes

- Modifier seulement le DOM sans appeler l'API.
- Ne pas gérer l'échec de la requête.
- Envoyer un statut vide alors que le serveur ne le permet pas.
- Appeler `PUT /api/presences/:id` depuis une cellule qui ne connaît pas l'`id`
  de la présence.

## Pour aller plus loin

- Ajouter une sauvegarde optimiste.
- Ajouter un bouton pour annuler la dernière modification.
