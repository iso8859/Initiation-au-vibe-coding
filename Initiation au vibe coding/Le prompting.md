
## **Étape 1 : Tu écris ton prompt**

## **Étape 2 : Tokenisation de ton prompt**
Il faut pouvoir utiliser la base de données

## **Étape 3 : Conversion en vecteurs (embeddings)**
- Chaque token ID → vecteur numérique (embedding) dans le vocabulaire du modèle
- Ces vecteurs captent la **sémantique** (relations entre mots)
- La modélisation **Transformer** utilise des couches d'**attention** pour comprendre quels tokens sont liés
**Résultat :** Une matrice de vecteurs de dimension N×4096 (N = nombre de tokens)

## **Étape 4 : Traitement par le modèle (inférence)**
- Le modèle calcule **quels tokens sont liés** dans ton prompt
- Exemple : "Résume" → lié à "document" (sujet de l'action)
## **Étape 5 : Sélection du token suivant**
## **Étape 6 : Génération itérative jusqu'à la fin**

## **Étape 7 : Décodage en texte + réponse à toi**


[TON PROMPT]
    ↓
Étape 1 : Tu écris "Résume ce document"
    ↓
Étape 2 : Tokenisation → [3456, 892, 23, 1567, 23, 4521, 789]
    ↓
Étape 3 : Embeddings → Vecteurs [0.23, -0.45, ...] (4096 dims)
    ↓
Étape 4 : Modèle Transformer
    ├── Couche d'attention (tokens liés)
    ├── Couches cachées (FFN)
    └── Distribution de probabilité → {"en": 0.45, "ce": 0.25, ...}
    ↓
Étape 5 : Sélection token → "en" (ID 10892)
    ↓
Étape 6 : Répétition (boucle)
    [Prompt + "en"] → probabilité → "3" → [Prompt + "en" + "3"] → ...
    ↓
    Jusqu'à "<end>" ou max tokens
    ↓
Étape 7 : Décodage → ["en", " ", "3", " ", "points"] → "en 3 points"
    ↓
[RÉPONSE À TOI]

## Il y a donc des tokens en INPUT et des tokens en OUTPUT
