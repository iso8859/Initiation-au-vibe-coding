
Large Langage Model

Le LLM ne "comprend" pas vraiment, il prédit statistiquement quels tokens suivent le plus souvent, en capturant contexte, ton et nuances.

Si je dis "Je vais me faire soigner chez ...."
Statistique les mots qui suivent sont "mon médecin" ou "mon médecin traitant" ou encore "mon médecin généraliste"

Un LLM c'est une immense base de données statistique qui permet de prédire le mot qui va suivre.

Comment cela fonctionne concrétement ?

On transforme le texte en token

Principe :
1. On part de l'alphabet de base (chaque caractère = token initial)
2. On compte toutes les paires de tokens adjacentes dans le corpus
3. On fusionne la paire la plus fréquente en un nouveau token
4. On répète jusqu'à atteindre la taille de vocabulaire cible (~100k tokens)

Exemple avec "low", "lower", "lowest", "new", "news", "newer" :
Départ : l o w | l o w e r | l o w e s t | n e w | n e w s | n e w e r
Fusion "l"+"o" → "lo" : lo w | lo w e r | lo w e s t | n e w | n e w s | n e w e r
Fusion "lo"+"w" → "low" : low | low er | low est | new | new s | new er
Résultat final : ["low", "new", "er", "est", "s"] → 5 tokens ✓

**Résultat :** Mot courant = 1 token, mot rare = plusieurs sous-unités

Chaque token unique reçoit un **token ID**
Le vocabulaire contient ~30k-100k tokens uniques

Sans rentrer dans les détails, conversion des IDs en **vecteurs numériques** pour pouvoir faire des recherches de proximité et d'ordre des mots.

[[Les étapes pour avoir un LLM fonctionnel]]
[[Le prompting]]

Ensuite, on a la vectorisation qui permet de transformer les tokens en valeurs numériques entre 0 et 1, les mettre dans des vecteurs, et l'idée après c'est que les vecteurs ont des liens entre eux, et on fait des recherches géographiques un peu comme des coordonnées sur une carte.