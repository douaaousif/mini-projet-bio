# Effet de l'éclairement sur la croissance de plantules


Auteur : Oucif Douaa , groupe 04 a 
Date : 25/12/2026



## Question

L'éclairement influence-t-il la hauteur et le nombre de feuilles
de plantules de haricot après 14 jours ?

## Données

- donnees_brutes.csv : données d'origine (fictives), non modifiées
- donnees_propres.csv : données après nettoyage
- Colonnes : id, condition, hauteur_cm, nb_feuilles

## Nettoyage effectué

1. Suppression de la ligne en double (plante n° 17).
2. Étiquettes uniformisées : Ombre, Lumiere, LED (plantes n° 3, 13, 24, 29).
3. Valeurs manquantes laissées vides (hauteur n° 4 et 19, feuilles n° 25).
4. Valeurs aberrantes corrigées : n° 14 (126 en 12,6) et n° 27 (1,45 en 14,5), par cohérence avec le reste du lot.

## Résultats

- Hauteur moyenne (cm) : Ombre = 8,17, Lumiere = 12,63, LED = 15,07
- Nombre moyen de feuilles : Ombre = 4,10, Lumiere = 6,20, LED = 7,33
- Écart LED - Ombre : 6,90 cm
- Graphique : graphique.png
- Interprétation : les plantules sous LED sont en moyenne les plus grandes. Avec seulement dix plantes par condition, sans répétition ni test statistique, on ne peut pas généraliser.

## Outils

LibreOffice Calc, avec l'assistance de Claude (IA)

## Licence

CC BY : réutilisation libre, en citant l'auteur