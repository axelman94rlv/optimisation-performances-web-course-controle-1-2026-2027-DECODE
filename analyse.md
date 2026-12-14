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
| Poids de la page au chargement (mobile) | 737 Mo | 0,89 Mo |
| Requêtes d'images au chargement         | 121    | 36      |
| Poids de toutes les images              | 737 Mo | 2,7 Mo  |
| LCP mobile                              | 138 s  | 2,1 s   |
| LCP desktop                             | 44,9 s | 0,6 s   |
| Score Performance Lighthouse            | 75     | 99      |

### H2 : SEO insuffisant

**Hypothèse** : le score SEO est bas, ce qui expliquerait le manque de visiteurs.

- **Outils** : Lighthouse
- **Métriques** : score SEO, audits en échec

**Mesures** :

- Score SEO de 36/100, puis 45 après l'ajout des `alt`.
- En-tête HTTP `X-Robots-Tag: noindex` : la page demande à ne pas être indexée.
- Pas de `<meta name="description">`, de `<meta name="viewport">`, ni de `lang` sur `<html>`.
- `<title>` générique (« Hello CarouselController! »)
- pas de `robot.txt` et `sitemap.xml`

![Lighthouse SEO avant correction](docs/h2-lighthouse-seo-avant.png)

**Solution** :

- **Compléter le `<head>`** : titre descriptif, meta description, viewport et `lang="fr"`
- **Ajouter `robots.txt` et `sitemap.xml`** pour guider les robots d'indexation
- **Retirer le `noindex`** : passer l'application en production, on est en mode dev ce qui baisse le score SEO

**Résultat** :

| Métrique                 | Avant | Après (dev) | Après (prod simulée) |
| ------------------------ | ----- | ----------- | -------------------- |
| Score SEO                | 36    | 58          | 100                  |
| robots.txt / sitemap.xml | 404   | 200         | 200                  |
