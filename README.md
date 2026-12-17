# Empreinte carbone des produits par secteur (SQL)

## Contexte
Les PCF (Product Carbon Footprints) mesurent les émissions de gaz à effet
de serre attribuables à un produit, en équivalent CO2.

## Question
Pour l'année la plus récente, quels secteurs ont l'empreinte totale la plus
élevée, et combien d'entreprises représentent-ils ?

## Données
Source : [The Carbon Catalogue](https://www.nature.com/articles/s41597-022-01178-9)

Table `product_emissions` (PostgreSQL) :

| Colonne | Type | Description |
|---|---|---|
| year | INT | Année |
| company | VARCHAR | Entreprise |
| industry_group | VARCHAR | Secteur |
| carbon_footprint_pcf | NUMERIC | Empreinte du produit |

## Méthode
Sous-requête pour isoler la dernière année, agrégation par secteur,
tri décroissant. Voir [la requête](queries/01_industry_footprint.sql).

## Résultats
(tableau des 5 premiers secteurs)

## Analyse
(2 ou 3 constats avec des chiffres)

## Limites
La somme dépend du nombre de produits déclarés par secteur : elle ne permet
pas à elle seule de dire qu'un secteur est plus polluant qu'un autre.

## Reproduire
1. Importer les données dans PostgreSQL
2. `psql -d ma_base -f queries/01_industry_footprint.sql`