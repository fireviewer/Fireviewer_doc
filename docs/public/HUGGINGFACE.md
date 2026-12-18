# Modèles et datasets publics FireViewer

La [présentation du projet](https://huggingface.co/spaces/fireviewer/README) et le [catalogue Hugging Face](https://huggingface.co/spaces/fireviewer/README/blob/main/docs/RESOURCE_INDEX.md) orientent vers les ressources publiques. Au 18 décembre 2026, le Hub liste **10 dépôts de modèles publics et 6 jeux de données publics**. Ce décompte inclut les références historiques et les conversions. Les dépôts restreints conservent leurs propres fiches et conditions d’accès.

## Choisir une ressource

| Besoin | Ressource de départ |
| --- | --- |
| Localiser les flammes et les fumées dans l’image | [Corpus Fire & Smoke V3](https://huggingface.co/datasets/fireviewer/fireviewer_fire_smoke_flame_v3_native) et [YOLO26S V2](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px-v2) comme point de départ pour les essais hors ligne. |
| Proposer des régions susceptibles de contenir du feu ou de la fumée | [Probable Fire V3](https://huggingface.co/datasets/fireviewer/fireviewer_probable_fire_v3_native), corpus à classe unique et population distincte. |
| Classer le contexte visuel d’une image | [ConvNeXt-Tiny](https://huggingface.co/fireviewer/convnext-tiny-alert-categories-v2), six catégories de contexte. |
| Consulter du terrain mesuré | [Scènes mesurées](https://huggingface.co/datasets/fireviewer/simple-measured-scenes-v1), référentiels et catalogues géographiques. |
| Reproduire une comparaison ancienne | [Références historiques du catalogue](https://huggingface.co/spaces/fireviewer/README/blob/main/docs/RESOURCE_INDEX.md), dont la cascade V2.5 et les conversions LiteRT. |

Fire & Smoke V3 compte **130 444 images et 160 159 boîtes** à la [révision de référence](https://huggingface.co/datasets/fireviewer/fireviewer_fire_smoke_flame_v3_native/tree/416a15c2d36b363a4c1e8411653f91f3ba4b5c08). Le corpus historique v1 affiche **87 568 lignes** dans sa fiche actuelle. Le relevé de **102 257** lignes correspond à une révision antérieure.

## Résultats et protocoles

### FASDD_CV V9 filtré · 9 décembre 2026

Les fiches publiques ci-dessous décrivent **13 789 images**, **16 787 boîtes** et **4 863 images négatives** après exclusion de **2 095 identifiants** qui recoupaient des données connues. Source : [FASDD_CV](https://doi.org/10.57760/sciencedb.j00104.00103). Des recouvrements inconnus peuvent subsister. Les tailles, versions d’Ultralytics et chemins de post-traitement diffèrent selon le checkpoint ; le tableau décrit ces essais, pas une comparaison à pipeline identique.

| Modèle et fiche évaluée | Checkpoint | mAP50–95 native | Images négatives avec ≥1 détection à 0,25 |
| --- | --- | ---: | ---: |
| [YOLO26S V2](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px-v2/blob/fa548294400793720693b06f67abfd146fcd6c3a/README.md) | [Poids](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px-v2/blob/e96098b279ddbde3a48e6f8404c3c0fa65fb6b39/best.pt) | 50,07 % | 263 / 4 863 (5,41 %) |
| [YOLO26S V3 E30](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px-v3-e30/blob/7aa537cdd47be36d628f8a9b5636caa4d98f0799/README.md) | [Poids](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px-v3-e30/blob/8a98debd4d4ed6c19fce045f7e545f9d7df2688a/best.pt) | 49,63 % | 273 / 4 863 (5,61 %) |
| [YOLO11M E10 · 640 px](https://huggingface.co/fireviewer/yolo11m-v3-fire-smoke-augmented-640px/blob/d92f9e5ad364f404eb65f68c8811c6d5df0fd949/README.md) | [Poids](https://huggingface.co/fireviewer/yolo11m-v3-fire-smoke-augmented-640px/blob/2798616195b406e80aee9318506339e09d83d2e3/best.pt) | 49,12 % | 426 / 4 863 (8,76 %) |
| [YOLO11M HD · 1024 px](https://huggingface.co/fireviewer/yolo11m-v3-augmented-fire-smoke-hd-1024/blob/182007e16d46fa30f7ab947cc5e88e8c2ef395fe/README.md) | [Poids](https://huggingface.co/fireviewer/yolo11m-v3-augmented-fire-smoke-hd-1024/blob/9b2d510a70747c1f31e77c3b15efe5c0fd354d7a/best.pt) | 48,83 % | 362 / 4 863 (7,44 %) |
| [YOLO11M A100](https://huggingface.co/fireviewer/yolo11m-flame-smoke-resume-2.5-retrain-v3/blob/d19c95d0e66c91327fc8d5d36cc6b1a2e7150e02/README.md) | [Poids](https://huggingface.co/fireviewer/yolo11m-flame-smoke-resume-2.5-retrain-v3/blob/62a7114bd6db0438801c222821abe723cf1d434f/best.pt) | 47,03 % | 359 / 4 863 (7,38 %) |
| [YOLO11M historique](https://huggingface.co/fireviewer/yolo11m-fire-smoke-histrical-first/blob/ad624c26a537f5a5fcd72ffd7e89112b84ca30c5/README.md) | [Poids](https://huggingface.co/fireviewer/yolo11m-fire-smoke-histrical-first/blob/96c02e0404ff47db85b0aca2b66046d3564bb8b9/best.pt) | 46,79 % | 291 / 4 863 (5,98 %) |
| [YOLO26S V3 original](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px/blob/0d82073632616a0f91064046400e58689f5fec77/README.md) | [Poids](https://huggingface.co/fireviewer/yolo26s-flame-smoke-V3-928px/blob/0a34e74ba453952b253b8858d6e145884b674250/best.pt) | 43,58 % | 211 / 4 863 (4,34 %) |
| [YOLO11L Human Annotate · historique](https://huggingface.co/fireviewer/yolo11l-flame-smoke-human-annotate-928px/blob/2fa0f5df0c72a11d96d327721b943c61369bfb4b/README.md) | [Poids](https://huggingface.co/fireviewer/yolo11l-flame-smoke-human-annotate-928px/blob/fba01dbc61b00519ccb9bc6ea949f180ddaae770/best.pt) | 15,28 % | 1 902 / 4 863 (39,11 %) |

Pour reproduire YOLO26S V2 : RGB, letterbox 928 px, Ultralytics 8.4.226, `0=flame`, `1=smoke`, `end2end=False`, NMS par classe (IoU 0,70). Le seuil 0,25 est celui du relevé de déclenchement, pas une recommandation terrain. Le résultat de 50,07 % est le plus élevé en mAP50–95 parmi ces fiches publiques ; le modèle V3 original déclenche moins d’images négatives à ce seuil. Ni le classement ni les déclenchements par image ne valent qualification d’une alerte réelle.

### FireAndSmoke filtré · comparaison historique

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

Le fine-tuning de dix époques à 640 pixels sur L4 utilise 125 763 entrées train et 16 023 entrées validation déclarées issues de V3 et des deux exports FireAndSmoke. Le [journal d’entraînement](evaluations/yolo11m_e10_results.csv) atteint **45,236 % de mAP50–95** à l’époque 10. La validation finale du meilleur checkpoint rapporte **73,4 % de mAP50** et **45,2 % de mAP50–95**. La [fiche publique E10](https://huggingface.co/fireviewer/yolo11m-v3-fire-smoke-augmented-640px) rapporte aussi un essai FASDD_CV filtré, distinct de cette validation. L’exclusion des recouvrements connus ne garantit pas une indépendance complète.

Les [évaluations de contexte ConvNeXt](https://huggingface.co/fireviewer/convnext-tiny-alert-categories-v2#validation-results) mesurent la classification de l’image entière, avec 76,92 % de F1 macro et 87,72 % d’exactitude sur leur jeu de validation. Ces scores relèvent d’un protocole distinct.

[Inventaire de septembre 2026 dans l’historique Git](https://github.com/fireviewer/Fireviewer_doc/blob/5c90298fd5ba3c43b0a4490c4988eac281999a4d/docs/public/HUGGINGFACE.md).

## Méthode et droits

Préserver schémas, sources, licences par famille, hashes, transformations, groupes de split, exclusions et distinction entre annotations humaines, automatiques ou faibles. Les contrôles de structure et de déduplication exacte ne prouvent pas la précision sémantique ou l’absence de tous les quasi-doublons. Les observations incendie restent distinctes des cartes mesurées.

[Standard de card](maintenance/STANDARD_MODEL_DATASET_CARD.md) · [Maintenance](maintenance/PLAN_DE_MAINTENANCE.md) · [Gouvernance](presentations/GOUVERNANCE_ET_DROITS.md) · [Statut du projet](STATUS.md).

Site institutionnel : [fire-viewer.fr](https://fire-viewer.fr). Contact : **contact@fire-viewer.fr**.
