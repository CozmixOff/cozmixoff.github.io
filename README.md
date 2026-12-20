# Carte de livraisons — cozmixoff.github.io/carte

La page sera publiée à l'adresse :

**https://cozmixoff.github.io/carte/**

## Installation avec GitHub Desktop

1. Ouvre le dépôt local `cozmixoff.github.io` dans GitHub Desktop.
2. Décompresse cette archive.
3. Copie le dossier `carte` et le dossier `.github` à la racine du dépôt local.
4. Si `.github/workflows/pages.yml` existe déjà, ne l'écrase pas sans vérifier son contenu : il peut déjà gérer le déploiement du site principal. Dans ce cas, fusionne les étapes de ce workflow dans le workflow existant, ou demande une vérification avant de remplacer.
5. Dans GitHub Desktop, vérifie les changements, saisis un résumé de commit puis clique sur **Commit to main**.
6. Clique sur **Push origin**.
7. Sur GitHub.com, vérifie **Settings → Pages** : la source doit être **GitHub Actions**.
8. Vérifie l'onglet **Actions** jusqu'à la réussite du workflow.

## Préservation du site principal

Le workflow copie d'abord le contenu existant du dépôt vers le dossier de publication, puis ajoute les données de carte dans `carte/`. Il est conçu pour conserver les fichiers de la page d'accueil et des autres sections du site, au lieu de publier uniquement la carte.

**Attention :** si le dépôt possède déjà un workflow GitHub Pages, ne crée pas deux workflows concurrents qui publient tous les deux sur Pages. Il faudra intégrer la génération de `carte/data/communes-idf.geojson` au workflow existant.

## Contours et fond

- Les contours communaux sont récupérés pendant le déploiement depuis geo.api.gouv.fr, vérifiés, puis publiés à `carte/data/communes-idf.geojson`.
- Le navigateur lit ensuite ce fichier statique local au site.
- Le fond cartographique utilise Plan IGN via la Géoplateforme.
- La carte utilise la version épurée : communes non visitées en bleu pâle, communes visitées en orange.

## Sauvegarde

La liste des communes visitées est enregistrée dans le stockage local du navigateur. Elle n'est pas automatiquement synchronisée entre appareils. Utilise l'export/import JSON pour la transférer.
