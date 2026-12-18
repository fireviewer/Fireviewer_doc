# Implementation status and acceptance boundaries

**Dernier état d’hébergement consigné (24 septembre 2026, 01:49 UTC).** Les services de calcul
Azure, l'API et la base ont été arrêtés sur demande du mainteneur. Les fonctions
qui dépendent de l'API sont suspendues. Les sauvegardes ont été vérifiées ; les
catalogues des onze territoires de l'Atlas et des six scènes HF restent
accessibles sur leurs stockages externes. Le frontend et ses interfaces sont
conservés. Le remplacement de l'API n'est pas encore déployé ; la recette de déploiement décrite plus bas
précède cet arrêt et ne prouve pas la disponibilité actuelle.

**Source and catalogue review: 5 December 2026.** The current repository inventory, package versions and hosted cards were checked. Deployment availability and technical acceptance retain their separate dated evidence.

FireViewer remains an active research MVP. Code present, a package built, an integration configured, a real path accepted end to end and a scientifically qualified result are different levels of evidence. Repository separation does not close unfinished functional work.

## Read the dates before interpreting a capability

| Reference | Scope | How to use it |
| --- | --- | --- |
| [Current repository organisation](ORGANISATION.md) | Active components, UWD/FV boundaries, retired repositories and publication responsibilities. | Use for commit routing and technical stewardship. It does not establish current cloud availability or a signed rights assignment. |
| [Detailed capability snapshot, 4/6 September 2026](STATUS-20260906.md) | The full former status page: 4 September capability assessment with the 6 September web-atlas update. | Historical evidence, retained without rewriting its claims. Component locations and availability statements must be checked against newer references before reuse. |
| [Web-atlas record](WEB_MAPS.md) | Dated published coverage and selected captures. | Evidence of the documented release, not a live browser check performed during this update. |
| [Reconstruction](RECONSTRUCTION.md), [evidence and review](EVIDENCE_AND_REVIEW.md) | Contracts, methods and qualification boundaries. | A described method or implemented gate does not prove that a particular output or profile has passed it. |

The historical snapshot is preserved as its original Git blob. Its headings containing “current” refer to its stated assessment dates, not to this documentation review. No provider, model or dataset is declared currently available merely because it appears in that snapshot.

## December source and research status

| Area | Documented state |
| --- | --- |
| Local research chain | Data collects and qualifies evidence, Deterministic Perimeter produces dated checkpoints and a SIM package, and Simulation checks import and controls replay through the external Map Builder / SIM engine. Web integration and end-to-end qualification remain open. |
| Educational game | Separate R&D for fictional crisis workshops. The game uses exported maps and does not depend on the atlas or the SIM solver. |
| Web application | The backend owns incident identity, rights, revisions, review and publication. The frontend provides views and contribution interfaces. Current deployment availability is unverified. |
| Historical atlas | Consultation of previously published cases. Outside current game and simulation priorities; not required for package-based replay. September verification and captures remain in the [atlas record](WEB_MAPS.md). |
| Shared libraries | Contracts and Fire State declare version 0.1.3. See [repository inventory and versions](REPOSITORIES.md). |
| Vision | The [current HF catalogue](HUGGINGFACE.md) identifies standalone detectors, visual-context classification and the V3 corpora. The v2.5 cascade remains a historical reference. |
| Evaluation | The external filtered detector benchmark and the YOLO11m E10 training validation use different populations. Their [protocols and results](HUGGINGFACE.md#résultats-et-protocoles) are documented separately. |

The [September public-source release](OPEN_SOURCE.md) records its original scope. See the [December access inventory](ORGANISATION.md) for the repositories currently listed by GitHub.

## Publication and evidence rules

The backend retains publication authority. **Terrain packages and AI/LLM results do not follow the same acceptance rule.** Terrain packages attached to an existing incident can be published automatically after technical acceptance; sensitive AI/LLM results retain human validation. This documents the responsibility boundary, not a new verification of a deployed route.

Keep established facts, observations, external data, AI results, FireViewer calculations, estimates, hypotheses and unverified information distinguishable. Detection is not geographic localisation; a calculated or reconstructed state is not silently relabelled as an observation. Missing or contradictory evidence can require uncertainty, rejection or abstention.

FireViewer does not predict future wildfire propagation. It is not an emergency alert service, an official wildfire source or an incident-command system.

## Functional acceptance remains separate

The [4/6 September snapshot](STATUS-20260906.md) retains the detailed assessments for acquisition, text/image extraction, video, detectors, geography, satellite evidence, corpus integrity, historical evaluation, event memory, supervision, publication, Part.4, calibration and the web atlas. This documentation pass does not rerun those assessments or mark their open acceptance boundaries as completed.

The current organisation explicitly keeps these areas separate from repository cleanup:

| Area | Evidence still needed for its own acceptance |
| --- | --- |
| Agentic perimeters, activity and positioned photographs | A traceable real journey through the relevant components, attached to an incident, with separate layers and human decisions for AI results. |
| Corpus, models and providers | Identified revisions, reproducible evaluations and the relevant data/model/provider acceptance. CPU checks do not establish GPU or real-provider qualification. |
| Local scenario replay and reconstruction | Reproducible checks of the input package, map, output timeline and scenario. Physical validity and field agreement require independent evidence. |
| Full contribution and publication journeys | End-to-end evidence for the actual route and configuration, rather than inference from individual repositories or images. |

### Dated Part.4 assessment

The 4 September assessment described **Part.4 3.3**, algorithm `3.3.0`, with the uncalibrated `part4-framed-v1` profile and no qualified affected-component profile in the registry assessed then. Those are **dated findings**, not a fresh inventory of profiles or a new calibration result.

Frozen predictions, source-availability cutoffs, incident-level evaluation, isolated holdout and explicit qualification remain essential boundaries described in [Reconstruction](RECONSTRUCTION.md). This update neither promotes a profile nor authorises unattended AI publication.

## Map compatibility and documentation scope

Existing published map paths and contracts remain compatibility interfaces. Cleaning documentation is not permission to move or rename packages in `fireviewer/simple-measured-scenes-v1`, alter incident geometry or replace the complete Die reference map.

Public pages describe responsibilities, methods and dated maturity. Detailed recovery decisions, local archives, provider identifiers, internal endpoints, raw logs and operational receipts remain in controlled private records, according to the [public documentation policy](../REPOSITORY_DOCUMENTATION_POLICY.md).

Future status updates should identify the component or artifact revision, the date and scope of the check, the result and remaining limitations. A documentation date alone must never refresh an old functional claim.

## Jev et Bonsaï — 21 septembre 2026

Voir [la migration et les expériences](JEV_ET_BONSAI.md). Comparatifs quotidiens inachevés ; laboratoire suspendu.

## Complément du 23 septembre 2026

Le pilote de révisions temporelles est décrit dans [la note de migration](INCIDENT_REVISIONS.md). Il conserve les parcours web existants et la compatibilité quotidienne. Cette évolution de sources ne déclare pas une activation en production ni une administration dans l’application Android.

## Réception du 24 septembre 2026

Le backend **0.1.5** et le frontend **1.0.4** ont été déployés sur leurs services
existants, avec le pilote de révisions activé. Les 843 tests backend, les recettes concurrentes
PostgreSQL, les contrôles publics et de refus d'accès anonyme ont réussi. Deux tâches
planifiées ont réellement terminé sur la nouvelle version ; la tâche événement manuelle
n'a pas été exécutée en production pour cette recette.

La carte complète de Die a été vérifiée visuellement avec ses périmètres, sa frise et ses vues
2D/3D. La [note de migration](INCIDENT_REVISIONS.md) détaille les limites : accueil, compte
et petit écran restent à compléter, les parcours automatiques sur médias réels ne sont pas
entièrement reçus et l'ancien chemin quotidien est conservé. Aucun espace d'administration
n'est ajouté à Android. Une migration d'hébergement AWS se prépare séparément ; elle
n'est pas déclarée effectuée.
