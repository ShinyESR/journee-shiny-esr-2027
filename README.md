
# Journée Shiny::ESR 2027

Ce dépôt contient les sources du site web de la **première journée nationale Shiny::ESR**, organisée par le [réseau Shiny::ESR](https://reseau-shiny-esr.fr/).


## Construction du site

Le site est généré avec [Quarto](https://quarto.org/) (format `website`), avec un chunk R (`{leaflet}`) pour la carte de localisation.

Le site est publié automatiquement sur **GitHub Pages** : à chaque push sur la branche `main`, le workflow [.github/workflows/deploy-quarto.yml](.github/workflows/deploy-quarto.yml) rend le projet et déploie le dossier `public/` (rendu local : `quarto render`).


## Personnalisation

Les informations de la journée (date, lieu, places, liens…) sont centralisées dans [_variables.yml](_variables.yml) et injectées dans les pages via le shortcode `{{< var nom >}}`. Modifier ce fichier suffit pour mettre à jour tout le site.

Le thème (rouge Shiny / neutre) est défini dans [styles.css](styles.css), qui surcharge [html-inrae.css](html-inrae.css), le CSS de base hérité de l'extension [Quarto INRAE](https://github.com/davidcarayon/quarto-inrae-extension/blob/main/_extensions/inrae/ressources).


## Structure

- `*.qmd` : pages de contenu du site
- `_quarto.yml` : configuration du projet Quarto (navigation, thème, CSS)
- `_variables.yml` : variables de la journée, injectées dans les pages
- `images/` : logo et médias
- `public/` : rendu généré par Quarto (ignoré par git)
