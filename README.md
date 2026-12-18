# FireViewer

Voir [ORGANISATION.md](ORGANISATION.md) pour les responsabilités, le dépôt de commit et la reprise du travail.

**Cartographier et reconstituer des incendies de végétation, et apprendre à décider dans une crise fictive.** FireViewer mène deux chantiers de R&D distincts : une chaîne de recherche et de simulation, et un jeu pour des ateliers pédagogiques.

FireViewer is a maintainer-led research and engineering project. Its application
and domain components are maintained in dedicated `fireviewer` repositories.
The French non-profit association **FIRE-VIEWER** provides administrative and
financial stewardship for association-controlled resources.

Technical development is currently led by **Unicorn Who Dev**. The generic
Map Builder remains a separate UWD component. Historical authorship,
pre-association rights and explicit asset agreements are preserved; repository
placement does not by itself establish legal ownership.

The project combines official and public sources, authorised contributions,
deterministic geographic processing, machine-assisted analysis and human
review. Provenance, uncertainty and revision history remain visible throughout
the pipeline.

> FireViewer is not an emergency alert service, an official wildfire source,
> an incident-command system or a certified fire-propagation predictor. In an
> emergency, follow the competent authorities and emergency services.

## Découvrir FireViewer

- [Présentation en une page](docs/public/presentations/PRESENTATION_1_PAGE.md) et [présentation partenaires et financeurs](docs/public/presentations/PRESENTATION_PARTENAIRES_FINANCEURS.md).
- [Présentation technique](docs/public/presentations/PRESENTATION_TECHNIQUE.md) et [gouvernance/droits](docs/public/presentations/GOUVERNANCE_ET_DROITS.md).
- [Dépôts et responsabilités](docs/public/REPOSITORIES.md) et [fiches des composants](docs/public/repositories/README.md).
- [Guide des modèles, corpus et résultats](docs/public/HUGGINGFACE.md) et [présentation Hugging Face](https://huggingface.co/spaces/fireviewer/README).
- [Vocabulaire des statuts](docs/public/STATUTS_ET_VOCABULAIRE.md) et [maintenance documentaire](docs/public/maintenance/PLAN_DE_MAINTENANCE.md).

Site institutionnel : [fire-viewer.fr](https://fire-viewer.fr). La date de revue documentaire ne renouvelle aucune preuve de fonctionnement.

## Historique des révisions d’incident

[Révisions d’incident : contrats, interfaces et limites de qualification](docs/public/INCIDENT_REVISIONS.md), état des sources au 23 septembre 2026.

## À quoi sert chaque outil ?

| Outil | Usage |
| --- | --- |
| Chaîne Data → Perimeter → Simulation | Reconstruire un incendie à partir de données datées, puis rejouer un scénario avec SIM à des fins de recherche. |
| Jeu pédagogique | Explorer les conséquences de décisions dans une crise fictive. Le jeu calcule ses parties avec ses propres règles. |
| Map Builder | Préparer les cartes exportées qu’utilisent les outils selon leurs besoins. Le jeu n’appelle ni Map Builder ni SIM pendant une partie. |
| Atlas web historique | Consulter des cas déjà publiés. Cette vitrine n’est ni une brique du jeu, ni une dépendance du rejeu local sur paquet, et ne fait pas partie des priorités actuelles. |

[Responsabilités et échanges entre outils](docs/public/ARCHITECTURE.md).

## Public source components

The public source entry points are [FireViewer Contracts](https://github.com/fireviewer/fireviewer-contracts) for shared schemas and [FireViewer Fire State](https://github.com/fireviewer/fireviewer-fire-state) for state calculation and calibration. The [September 2026 release note](docs/public/OPEN_SOURCE.md) records an earlier publication scope.

## Core rule

```text
observed ≠ reconstructed ≠ simulated ≠ predicted
```

A detector result is not a coordinate. A model result is not publication
authority. A reconstructed state is not silently relabelled as an observation.
When the available evidence is insufficient, `unknown` or `abstain` is the
correct result.

## System overview

```mermaid
flowchart LR
    SOURCES["Official · public · authorised sources"] --> DATA["Data · local collection and evidence qualification"]
    DATA -->|"Versioned incident export"| PERIMETER["Deterministic Perimeter · reconstruction and checkpoints"]
    PERIMETER -->|"Versioned SIM package"| REPLAY["Simulation · import and replay"]
    MAP["External Map Builder / SIM"] --> REPLAY
```

Data, Deterministic Perimeter and Simulation exchange versioned packages and run independently of the web stack. The backend owns incident records, rights, human decisions and publication. See [architecture](docs/public/ARCHITECTURE.md) for the calculation and review boundaries.

## Current maturity

FireViewer is a research prototype. The source repositories and hosted artifacts document work on evidence collection, perimeter reconstruction, scenario replay, flame and smoke detection, distance estimation and geolocation.

This does not establish unattended production readiness, field accuracy or
scientific qualification. Sensitive machine-assisted results remain subject to
human validation. FireViewer does not predict future wildfire propagation.

See:

- [Architecture](docs/public/ARCHITECTURE.md)
- [Evidence and review](docs/public/EVIDENCE_AND_REVIEW.md)
- [Daily reconstruction](docs/public/RECONSTRUCTION.md)
- [Current status](docs/public/STATUS.md)
- [Repository guide](docs/public/REPOSITORIES.md)
- [Repository hygiene](docs/public/REPOSITORY_HYGIENE.md)
- [Data governance](docs/public/DATA_GOVERNANCE.md)
- [Map Builder boundary](docs/public/MAP_BUILDER.md)
- [Atlas web : vérifications et captures de septembre 2026](docs/public/WEB_MAPS.md)

## Models, datasets and measured maps

Hosted research artifacts are published through the FireViewer Hugging Face
organisation:

[Hugging Face organisation](https://huggingface.co/fireviewer) · [Public catalogue](https://huggingface.co/spaces/fireviewer/README/blob/main/docs/RESOURCE_INDEX.md) · [Evaluation notes](docs/public/HUGGINGFACE.md#résultats-et-protocoles)

Each model, dataset and spatial artifact retains its own licence, source rights,
revision and maturity status. Public availability does not by itself mean that
an artifact is active in production or scientifically qualified.

## Governance and ownership

The association FIRE-VIEWER provides administrative and financial stewardship
for association-controlled resources. Technical development is currently led
by one maintainer.

Pre-association assets, UWD components and association assets remain separated
through explicit inventories, licences and assignment decisions. Repository
placement records technical stewardship but does not by itself transfer
intellectual-property rights.

See [Governance](GOVERNANCE.md) and [Licensing](docs/LICENSING.md).

## Contributing and security

- [Contributing](https://github.com/fireviewer/.github/blob/main/CONTRIBUTING.md)
- [Code of Conduct](https://github.com/fireviewer/.github/blob/main/CODE_OF_CONDUCT.md)
- [Security](https://github.com/fireviewer/.github/blob/main/SECURITY.md)
- [Support](https://github.com/fireviewer/.github/blob/main/SUPPORT.md)

For research, infrastructure, collaboration, rights, provenance or private
security reports:

**contact@fire-viewer.fr**

## Jev et Bonsaï — 21 septembre 2026

Voir [la migration et les expériences](docs/public/JEV_ET_BONSAI.md). Comparatifs quotidiens inachevés ; laboratoire suspendu.
