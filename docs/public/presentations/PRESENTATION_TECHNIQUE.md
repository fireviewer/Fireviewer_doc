# FIRE-VIEWER — présentation technique

## Architecture de référence

**Data** (collecte, qualification) → **Deterministic Perimeter** (reconstruction, checkpoints) → **Simulation** (contrôle d’import, rejeu).

Les programmes échangent un export d’incident et un paquet SIM versionnés. Le rejeu sur paquet s’exécute sans API du viewer, sans atlas web et sans base de données partagée. Perimeter associe à l’export les couches environnementales et les séries météo. Simulation contrôle l’import et pilote le rejeu dans une instance compatible de Map Builder / SIM, le moteur générique maintenu par UWD.

## Responsabilités techniques

- **Contracts** définit les schémas et interfaces d’échange. **Fire State** fournit les calculs de fusion, de calibration et d’état.
- **Backend** détient l’identité des incidents, les preuves, les droits, les révisions et les décisions de publication. **Frontend** fournit les interfaces web de consultation, de contribution et de revue. L’atlas historique sert à consulter des cas publiés, hors des priorités actuelles.
- Les travaux de **vision et de localisation** distinguent détection dans l’image, classification du contexte, estimation de distance et hypothèse géographique. Voir les [corpus, modèles et protocoles](../HUGGINGFACE.md).

Le chantier Éducation teste des scénarios fictifs avec un moteur de jeu distinct. Il importe des cartes exportées de Map Builder, mais n’appelle ni Map Builder, ni SIM, ni l’atlas pendant une partie.

## Invariants

- aucune sortie de modèle ne remplace silencieusement une source ;
- toute hypothèse géographique garde ses entrées, sa confiance et ses limites ;
- les corrections sont versionnées et ne réécrivent pas l'historique ;
- les références d'évaluation ne doivent pas contaminer la reconstruction qu'elles mesurent ;
- les packages terrain et les résultats IA suivent des règles d'acceptation distinctes ;
- l'absence de donnée est représentée par `unknown`, `abstain` ou un état non observable lorsque c'est le résultat correct.

## Maturité

La séparation en dépôts rend les responsabilités plus claires mais ne vaut pas qualification. Les principaux travaux à continuer de prouver concernent le parcours réel complet sur de nouveaux incidents, la géolocalisation, la qualité des modèles, les corpus, la revue des reconstructions, la reprise sur panne et les coûts d'exploitation.
