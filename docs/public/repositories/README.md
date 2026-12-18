# Fiches des dépôts FireViewer

Consulter l’[inventaire actuel et les versions](../REPOSITORIES.md#current-repository-inventory) avant de choisir un dépôt.

## Composants actuels

| Dépôt | Rôle |
| --- | --- |
| [Fireviewer_doc](Fireviewer_doc.md) | Documentation publique et résultats de recherche. |
| [.github](github-profile.md) | Profil public et politiques de contribution. |
| [fireviewer-contracts](fireviewer-contracts.md) | Contrats partagés et fixtures. |
| [fireviewer-fire-state](fireviewer-fire-state.md) | États d’incendie, fusion et calibration. |
| [fireviewer-data](fireviewer-data.md) | Collecte, qualification des preuves et export local versionné. |
| [fireviewer-deterministic-perimeter](fireviewer-deterministic-perimeter.md) | Reconstruction, checkpoints et production du paquet SIM. |
| [fireviewer-simulation](fireviewer-simulation.md) | Contrôle d’import et rejeu via Map Builder / SIM. |
| [fireviewer-backend](fireviewer-backend.md) | Incidents, droits, preuves, révisions et publication. |
| [fireviewer-frontend](fireviewer-frontend.md) | Atlas et interfaces de contribution et de revue. |
| [fireviewer-association-site](fireviewer-association-site.md) | Site institutionnel. |
| [fireviewer-education-game](fireviewer-education-game.md) | Jeu pédagogique autonome en R&D. |

## Fiches de septembre 2026

Les responsabilités ci-dessous reflètent le découpage de septembre. Ces fiches restent consultables pour retrouver le contexte technique et les références d’origine.

| Dépôt | Rôle |
| --- | --- |
| [fireviewer-ai-worker](fireviewer-ai-worker.md) | Couche de compatibilité pour l’ancien namespace `firewarning_worker` et commandes historiques encore consommées. |
| [fireviewer-evidence-ingestion](fireviewer-evidence-ingestion.md) | Acquisition et normalisation bornées des sources, médias, transcription et observations satellite. |
| [fireviewer-evidence-supervisor](fireviewer-evidence-supervisor.md) | Évaluation structurée des preuves, contradictions et décisions `accept`, `reject`, `abstain`; héberge Eve. |
| [fireviewer-geolocation](fireviewer-geolocation.md) | Production d’hypothèses géographiques par retrieval, perspective, registration, Panoramax et autres références. |
| [fireviewer-model-lab](fireviewer-model-lab.md) | Préparation des corpus, recettes d’entraînement, évaluations, benchmarks et registre des modèles. |
| [fireviewer-orchestrator](fireviewer-orchestrator.md) | Coordination stateless de l’exécution des stades sur un état durable possédé par le backend. |
| [fireviewer-unreal](fireviewer-unreal.md) | Visualisation spécifique feu et scénarios Unreal / Wildfire Studio. |
| [fireviewer-vision-runtime](fireviewer-vision-runtime.md) | Inférence spécialisée : détection, pointing, segmentation et extraction de keyframes. |
| [fireviewer-docker](fireviewer-docker.md) | Verrous d’images/versions, composition de services, recettes de reconstruction et preuves opérationnelles privées. |
| [FIRE-VIEWER-gestion-android](FIRE-VIEWER-gestion-android.md) | Application Android native pour tâches, finances, remboursements, budget, services, financements, partenariats, documents, échéances et décisions. |
| [pointing-atelier](pointing-atelier.md) | Atelier Android et pipeline de préparation du corpus pointing/detection avec stockage des données sur Hugging Face. |

[Organisation](../ORGANISATION.md) · [Architecture](../ARCHITECTURE.md) · [Statut et réception](../STATUS.md).
