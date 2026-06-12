
## 1. Tokenisation (entrée) + vectorisation
## 2. Pré-entraînement (apprentissage)

- Le modèle ingère des **trillions de mots** (livres, articles, code, sites web)
- Il apprend à **prédire le token suivant** dans une phrase, encore et encore, sur des milliards d'exemples
- Architecture **Transformer** avec des couches d'**attention** qui permettent de se concentrer sur les parties pertinentes du texte
- Cette phase nécessite des milliers de GPU pendant des semaines/mois[]    

## 3. Fine-tuning (affinage)

Le modèle est spécialisé sur des données plus spécifiques (génération de code, domaine juridique, service client).

## 4. Alignement humain (RLHF)

Des humains évaluent les réponses, entraînant un modèle de récompense qui affine le LLM vers des réponses plus utiles, honnêtes et moins dangereuses.
Cela revient à modifier l'emplacement des vecteurs entre eux

## 5. Inférence (génération)

Quand tu envoies un prompt :
1. Le texte est converti en tokens puis en **vecteurs numériques**
2. Le modèle calcule une **distribution de probabilité** pour le token suivant
3. Un token est sélectionné (influencé par la température)
4. Ce token est ajouté à la séquence, et toute la séquence est renvoyée pour générer le prochain token
5. Répétition jusqu'à la fin de la réponse


Le LLM ne "comprend" pas vraiment — il prédit statistiquement quels tokens suivent le plus souvent, en capturant contexte, ton et nuances.

## Le point le plus critique aujourd'hui (2026)

[[Sur quel matériel faire fonctionner un LLM]]

