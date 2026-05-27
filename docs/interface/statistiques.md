# Statistiques

Les statistiques permettent de synthétiser les présences.

## Exemples de statistiques utiles

- nombre de jours en école par apprenti ;
- nombre de jours en entreprise ;
- nombre d'absences ;
- répartition des statuts sur un mois ;
- comparaison entre apprentis.

## Requête SQL de comptage

```sql
SELECT
  a.id,
  a.nom,
  a.prenom,
  p.statut,
  COUNT(*) AS total
FROM presences p
JOIN apprentis a ON a.id = p.apprenti_id
WHERE p.date_presence >= $1
  AND p.date_presence < $2
GROUP BY a.id, a.nom, a.prenom, p.statut
ORDER BY a.nom, a.prenom, p.statut;
```

## Format JSON possible

```json
[
  {
    "apprenti_id": 1,
    "nom": "Lovelace",
    "prenom": "Ada",
    "statut": "ecole",
    "total": 8
  }
]
```

## Affichage simple

Commencez par un tableau HTML avant d'ajouter des graphiques.

```html
<table>
  <thead>
    <tr>
      <th>Apprenti</th>
      <th>Statut</th>
      <th>Total</th>
    </tr>
  </thead>
  <tbody id="stats-body"></tbody>
</table>
```

## Livrable attendu

À la fin de cette étape, vous devez avoir produit :

- une route `GET /api/statistiques?mois=YYYY-MM` ;
- un tableau HTML affichant les totaux par statut ;
- une capture d'écran des statistiques affichées.

## Checkpoint

- [ ] J'exécute la requête SQL de comptage et j'obtiens au moins une ligne avec
      `statut` et `total`.
- [ ] J'appelle `GET /api/statistiques?mois=2026-09` et la réponse JSON contient
      les mêmes totaux que la requête SQL.
- [ ] J'ajoute une nouvelle présence en base, je relance la route et je constate
      que le total concerné augmente.
- [ ] J'affiche les statistiques dans un tableau HTML avec les colonnes
      `Apprenti`, `Statut` et `Total`.
- [ ] Je produis une capture d'écran du tableau de statistiques affiché.

## Exercice

Ajoutez une route :

```text
GET /api/statistiques?mois=2026-09
```

## Erreurs fréquentes

- Compter toutes les présences sans filtrer par période.
- Oublier que `COUNT(*)` retourne souvent une chaîne avec le package `pg`.
- Ajouter un graphique avant d'avoir vérifié les chiffres.

## Pour aller plus loin

- Ajouter un graphique avec une bibliothèque dédiée.
- Exporter les statistiques en CSV.
