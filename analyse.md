# Web performances analysis

## Intro

## Frontend

### H1 : images trop lourdes et résolutions inadaptées

**Hypothèse** : les images sont envoyées dans leur taille d'origine (photos jusqu'à 6000×4000 px et 19 Mo) alors qu'elles s'affichent en petit.

- **Outils** : DevTools , Lighthouse
- **Métriques** : nombre de requêtes, poids et temps de chargement des images, LCP

**Mesures** :

- 121 requêtes d'images pour 737 Mo transférés. Chargement complet en environ 7s
- Des photos de 6000×4000 px s'affichent en 516×773 px et en 37×56 px.
- Lighthouse estime l'économie possible sur les images à 473 Mo. Le LCP est de 138 s sur mobile.

![Onglet Network avant correction](docs/h1-network-avant.png)

**Solution** :

- **Redimensionner** chaque image à sa taille d'affichage
- **Compresser les images** : convertir en webp avec jpg de backup. Utilisation de ImageMagick
- **Prioriser le chargement des images** : rajouter du lazy loading et prioriser le LCP

**Résultat** :

| Métrique                                | Avant  | Après   |
| --------------------------------------- | ------ | ------- |
| Poids de la page au chargement (mobile) | 737 Mo | 0,87 Mo |
| Requêtes d'images au chargement         | 121    | 36      |
| Poids de toutes les images              | 737 Mo | 2,5 Mo  |
| LCP mobile                              | 138 s  | 2,2 s   |
| LCP desktop                             | 44,9 s | 0,5 s   |
| Score Performance Lighthouse            | 75     | 99      |
