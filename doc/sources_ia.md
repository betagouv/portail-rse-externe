Le code des IA a été initialement créé par François Bullier.

Le dépôt de code de la v2 est sur https://github.com/FBullier/vsme_extractor

Les deux versions ont été reprises et intégrées dans un Celery.

L'IA v1 est une version adaptée de `camembert`.
Elle est hébergée sur huggingface dans un dépôt privé.
En production, elle est téléchargée une première fois dans un volume podman
nommé `esg-api_model_volume`, correspondant au chemin
/home/podman/.local/share/containers/storage/volumes/esg-api_model_volume/_data/camembert-base-esrs-v1
