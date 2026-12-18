# Organisation des dépôts FireViewer et UWD

Le [guide des dépôts](REPOSITORIES.md#current-repository-inventory) tient l’inventaire vérifié le 18 décembre 2026 et indique les versions de source. L’organisation compte quatre dépôts publics et sept à accès restreint. Map Builder / SIM relève de la cartographie et de la simulation génériques UWD.

## Routage des changements

- Cartographie, packaging géographique et moteur de simulation générique dans Map Builder / SIM (UWD).
- Incidents, permissions, persistance, décisions, audits et publication dans le backend FireViewer.
- Interfaces web de contribution, revue et consultation dans le frontend. L’atlas historique est une vitrine distincte, hors priorités actuelles. Le site de l’association dispose de son propre dépôt.
- Collecte et export dans Data, reconstruction dans Deterministic Perimeter et import/rejeu dans Simulation.
- Jeu dans Éducation : les décisions s’appliquent à une crise fictive selon les règles propres au jeu. Les cartes sont importées depuis des exports de Map Builder. Une partie ne dépend ni de SIM, ni du service Map Builder, ni de l’atlas.
- Schémas d’échange dans Contracts, calculs de fusion et calibration dans Fire State.
- Modèles, corpus et cartes hébergés dans leurs [dépôts Hugging Face](HUGGINGFACE.md).

Les chemins et conventions de rangement propres à un poste de travail ne définissent aucune source canonique et restent hors de cette documentation publique.

## Dépôts historiques — non actifs

Les dépôts suivants ont été retirés de GitHub le 9 septembre 2026 après archivage vérifié. Ils sont conservés uniquement pour provenance, compatibilité ou récupération et ne reçoivent plus de développement produit.

| Ancien dépôt | Destination documentée en septembre 2026 | Conservation |
| --- | --- | --- |
| `fireviewer/fireviewer-spatial` | UWD `map-builder`, contrats FV et lecteurs de packages acceptés | archive hors GitHub |
| `fireviewer/fireviewer-sdg` | helpers utiles dans `fireviewer-model-lab` ; anciennes chaînes retirées | archive hors GitHub |
| `fireviewer/models` | registre canonique dans `fireviewer-model-lab` | archive hors GitHub |

Les [autres fiches de septembre](repositories/README.md#fiches-de-septembre-2026) documentent la répartition des responsabilités à cette date. La liste GitHub actuelle ne permet pas de déduire le sort des archives et des copies locales.

## Périmètre de réception

Les packages de terrain liés à un incident peuvent suivre leur réception technique propre. Les résultats IA sensibles conservent une validation humaine. Terrain, produits incendie datés, calculs FireViewer et résultats IA restent des catégories distinctes.

La généralisation agentique des périmètres et photos, la qualification de modèles ou fournisseurs, les chemins GPU et Unreal natif restent des chantiers séparés avec leurs propres critères de réception.

Voir aussi [Repository guide](REPOSITORIES.md), [Current status](STATUS.md) et [Repository hygiene](REPOSITORY_HYGIENE.md).
