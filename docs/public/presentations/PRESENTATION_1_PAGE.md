# FIRE-VIEWER — présentation synthétique

## Mission

FireViewer développe des outils de simulation, de cartographie et de reconstitution des incendies de végétation. L’objectif est de proposer des ateliers où le public peut apprendre à lire les traces d’un feu, et un atlas public pour consulter l’évolution documentée des incendies passés. Ces outils sont en recherche et développement.

## Ce que fait FireViewer

FireViewer assemble plusieurs familles de données : sources officielles et publiques, images et vidéos autorisées, observations satellitaires, données géographiques et contributions. Ces éléments sont normalisés, analysés, recoupés et conservés avec leur provenance, leur date, leur niveau d'incertitude et leurs révisions.

Les travaux s’organisent autour d’une chaîne de collecte et de qualification des preuves, de reconstruction de périmètres et de rejeu de scénarios. Des fichiers versionnés relient ces étapes. Le rejeu de recherche s’appuie sur le moteur générique externe Map Builder / SIM. Les ateliers visent à faire distinguer une observation, une reconstruction et ce que les sources ne permettent pas de conclure.

Les publications couvrent aussi la détection des flammes et fumées, la classification du contexte visuel, les corpus annotés et les scènes mesurées. Le corpus Fire & Smoke V3 de référence contient **130 444 images** et **160 159 boîtes**. Les études de distance et de géolocalisation cherchent à relier des indices visuels à des informations de caméra et de terrain.

## Principe méthodologique

> **observé ≠ reconstruit ≠ simulé ≠ prédit**

FireViewer ne prédit pas la propagation future des incendies et n'est ni un service d'alerte, ni une source officielle de sécurité civile, ni un outil de commandement. Les résultats IA sensibles ne sont pas une autorité de publication et restent soumis à validation humaine.

## Organisation

L'association FIRE-VIEWER assure l'administration et la gestion des ressources placées sous son contrôle : comptes, budgets, contrats, financements, domaines, infrastructure et actifs formellement acquis ou licenciés. La gouvernance technique reste aujourd'hui **maintainer-led**, avec un développement assuré principalement par un seul mainteneur.

Les actifs antérieurs à l'association et les composants UWD restent séparés juridiquement tant qu'une licence, une cession ou une convention n'établit pas autre chose.

## État actuel

FireViewer est un **MVP de recherche actif**. Une base technique importante existe déjà, mais tous les parcours réels ne sont pas encore qualifiés de bout en bout. Les performances des modèles, la géolocalisation, les reconstructions et les intégrations doivent être appréciées à partir de tests datés et reproductibles, pas à partir de la seule présence de code ou d'une démonstration.

## Ressources publiques

[Association](https://fire-viewer.fr) · [Architecture](PRESENTATION_TECHNIQUE.md) · [Corpus, modèles et résultats](../HUGGINGFACE.md) · [Présentation Hugging Face](https://huggingface.co/spaces/fireviewer/README) · [Contact](mailto:contact@fire-viewer.fr)
