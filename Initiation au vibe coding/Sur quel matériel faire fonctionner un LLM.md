
Il faut un matériel qui supporte le volume de la base de données du LLM et la puissance de calcul

## Volume

Une estimation pour le volume occupé par Claude Code serait entre 150 et 250 milliards de token. 

Les modéles open source Qwen on besoin entre 1 Go et 12 Go.

1 Go = 750 millions de paramètres.

Pour Claude Code on ose pas faire le calcul du volume de mémoire nécessaire pour fonctionner.

Pourquoi de la mémoire et pas une base de données disque ?

## Puissance de calcul

Pour avoir des résultats rapide il faut que le CPU puisse accéder très rapidement aux données car il parcoure l'arbre en permanence.
C'est pour cela que l'on fait fonctionner les LLM sur des cartes graphiques en tant que particulier. 

Carte graphique = GPU + mémoire = vitesse bien supérieure aux CPU.

## En 2026 une carte graphique est insuffisante pour coder

Il faut trop de puissance de calcul pour un contexte de codage.

Donc on délègue le calcul aux entreprises qui possèdent du matériel Nvidia haut de gamme, avec beaucoup de mémoire, et qui exposent cette puissance via des API. 

Certains développent leur propre puce pour ne pas être dépendants de Nvidia, comme par exemple Google ou Deepseek

## Ne pas négliger le coût énergétique

Les GPU consomment énormément d'énergie.
Voir l'article détaillé suivant 
# Quel matériel et pour quel prix en 2026 pour faire de l’IA en local
https://tazmenworld.com/2026/06/11/quel-materiel-et-pour-quel-prix-en-2026-pour-faire-de-lia-en-local/
