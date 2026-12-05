# Modèles et datasets publics FireViewer

La [présentation du projet](https://huggingface.co/spaces/fireviewer/README) et le [catalogue Hugging Face](https://huggingface.co/spaces/fireviewer/README/blob/main/docs/RESOURCE_INDEX.md) orientent vers les ressources publiques. La liste du Hub comptait six dépôts de modèles et six jeux de données publics après la consolidation du 5 décembre 2026. Les dépôts restreints conservent leurs propres fiches et conditions d’accès.

## Choisir une ressource

| Besoin | Ressource de départ |
| --- | --- |
| Localiser les flammes et les fumées dans l’image | [Corpus Fire & Smoke V3](https://huggingface.co/datasets/fireviewer/fireviewer_fire_smoke_flame_v3_native) et [YOLO11m A100](https://huggingface.co/fireviewer/yolo11m-flame-smoke-resume-a100) ou [YOLO26s](https://huggingface.co/fireviewer/yolo26s-flame-smoke-l4). |
| Proposer des régions susceptibles de contenir du feu ou de la fumée | [Probable Fire V3](https://huggingface.co/datasets/fireviewer/fireviewer_probable_fire_v3_native), corpus à classe unique et population distincte. |
| Classer le contexte visuel d’une image | [ConvNeXt-Tiny](https://huggingface.co/fireviewer/convnext-tiny-alert-categories-v2), six catégories de contexte. |
| Consulter du terrain mesuré | [Scènes mesurées](https://huggingface.co/datasets/fireviewer/simple-measured-scenes-v1), référentiels et catalogues géographiques. |
| Reproduire une comparaison ancienne | [Références historiques du catalogue](https://huggingface.co/spaces/fireviewer/README/blob/main/docs/RESOURCE_INDEX.md), dont la cascade V2.5 et les conversions LiteRT. |

Fire & Smoke V3 compte **130 444 images et 160 159 boîtes** à la [révision de référence](https://huggingface.co/datasets/fireviewer/fireviewer_fire_smoke_flame_v3_native/tree/416a15c2d36b363a4c1e8411653f91f3ba4b5c08). Le corpus historique v1 affiche **87 568 lignes** dans sa fiche actuelle. Le relevé de **102 257** lignes correspond à une révision antérieure.

## Résultats et protocoles

### Détection sur le test FireAndSmoke filtré

Run `7eaf602b7c5b7103` sur NVIDIA L4. Le test officiel des exports [FireSmokeDataset v1](https://universe.roboflow.com/catargiuconstantin/firesmokedataset/dataset/1) et [FireSmokeNEWdataset v1](https://universe.roboflow.com/catargiuconstantin2/firesmokenewdataset/dataset/1) passe de **2 417 à 2 087 images** après exclusion des recouvrements détectés avec V3. Les recherches d’empreintes exactes et perceptuelles ne couvrent pas tous les apprentissages historiques ou scènes similaires. Voir les [résultats numériques](evaluations/benchmark_fireandsmoke.csv) et l’[article FireAndSmoke](https://pmc.ncbi.nlm.nih.gov/articles/PMC11398105/).

| Checkpoint évalué | mAP50 | mAP50–95 |
| --- | ---: | ---: |
| [YOLO11m A100 reprise](https://huggingface.co/fireviewer/yolo11m-flame-smoke-resume-a100/tree/c83bb2b86f002567eab34ee0e4c8fec520e6d129), meilleurs poids communs avec la [reprise augmentée archivée](https://huggingface.co/fireviewer/yolo11m-flame-smoke-resume-a100/tree/archive-augmented-a100) | 66,86 % | 33,82 % |
| [YOLO11m historique](https://huggingface.co/fireviewer/yolo11m-fire-smoke/tree/8c17c332b285a9eac439ca7bd6a558cbabcffc46) | 65,92 % | 33,33 % |
| [YOLO26s](https://huggingface.co/fireviewer/yolo26s-flame-smoke-l4/tree/f3e4d82fe688629d106d25472072d9fae60b647b) | 63,92 % | 32,35 % |
| RT-DETR V2 R50 (accès restreint) | 63,59 % | 32,79 % |
| [YOLO11l Cadryl](https://huggingface.co/fireviewer/yolo11l-flame-smoke-human-cadryl/tree/9439b97c1f4319d7174b901e38083fb66ca5984c) | 24,22 % | 8,76 % |

Les latences et le rappel dépendent du protocole et du seuil de confiance. Pour RT-DETR, le rappel passe de 0,00 % au seuil fixe 0,25 à 33,59 % au seuil calibré du protocole. Les seuils de cette expérimentation servent à comparer les résultats sur ces populations.

### Validation d’entraînement YOLO11m E10

Le fine-tuning de dix époques à 640 pixels sur L4 utilise 125 763 entrées train et 16 023 entrées validation déclarées issues de V3 et des deux exports FireAndSmoke. Le [journal d’entraînement](evaluations/yolo11m_e10_results.csv) atteint **45,236 % de mAP50–95** à l’époque 10. La validation finale du meilleur checkpoint rapporte **73,4 % de mAP50** et **45,2 % de mAP50–95**. Le modèle E10 est à accès restreint et reste à évaluer sur un holdout indépendant de toutes ses données d’entraînement et de validation.

Les [évaluations de contexte ConvNeXt](https://huggingface.co/fireviewer/convnext-tiny-alert-categories-v2#validation-results) mesurent la classification de l’image entière, avec 76,92 % de F1 macro et 87,72 % d’exactitude sur leur jeu de validation. Ces scores relèvent d’un protocole distinct.

[Inventaire de septembre 2026 dans l’historique Git](https://github.com/fireviewer/Fireviewer_doc/blob/5c90298fd5ba3c43b0a4490c4988eac281999a4d/docs/public/HUGGINGFACE.md).

## Méthode et droits

Préserver schémas, sources, licences par famille, hashes, transformations, groupes de split, exclusions et distinction entre annotations humaines, automatiques ou faibles. Les contrôles de structure et de déduplication exacte ne prouvent pas la précision sémantique ou l’absence de tous les quasi-doublons. Les observations incendie restent distinctes des cartes mesurées.

[Standard de card](maintenance/STANDARD_MODEL_DATASET_CARD.md) · [Maintenance](maintenance/PLAN_DE_MAINTENANCE.md) · [Gouvernance](presentations/GOUVERNANCE_ET_DROITS.md) · [Statut du projet](STATUS.md).

Site institutionnel : [fire-viewer.fr](https://fire-viewer.fr). Contact : **contact@fire-viewer.fr**.
