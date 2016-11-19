# Explorez les collections numérisées sur une carte 
>Vous allez voir du pays !

![Logo Gallicarte](https://github.com/hackathonBnF/gallicarte/blob/master/visuels/gallicarte_app_icon.png)

## Première étape
Je fais une recherche dans Gallica ; mes résultats sont affichés sous la forme d'une carte (pré-requis : ressources indexées avec un lieu)

- Utilisation de l'indexation Sujet = %(France)% (par exemple fonds Atget avec indexation lieux) , ou encore %(Paris)%, %(Lyon)%
Photo Paris début XXe : http://gallica.bnf.fr/services/engine/search/sru?operation=searchRetrieve&version=1.2&query=%28gallica%20all%20%22Atget%2C%20Eug%C3%A8ne%22%29&suggest=2#


## Deuxième étape
Je fais une recherche dans Gallica ; mes résultats sont affichés sous la forme d'une carte
- on rajoute des résultats géolocalisés en utilisant des données localisées via data.bnf.gouv.fr + tables des matières indexées Lieux + lieux "narrative location" dans wikidata)

## Troisième étape
Ma recherche est le lieu où je suis : Gallica me propose des résultats concernant les alentours 
