Pour pouvoir utiliser un LLM de "codage" il faut :

## 1. Un outil de prompting

C'est un outil qui va mixer ton prompt + ton code + un contexte propre à l'outil.
Ce contexte c'est un peu l'expertise qu'apporte l'outils.
Par exemple tu peux avoir des outils spécialisés pour faire des pages web. D'autres qui savent analyser des images. Image faite à la main + outil spécialisé web => création de page web depuis mon dessin à la main.

Des outils savent faire plusieurs choses.
Ils sont mis à jour plusieurs fois par mois.
Donc faire une liste ne serait valable que quelques jours.
Ma source d'information c'est Linkedin

Donc chaque outil va réagir différemment.

## 2. Un LLM avec plus ou moins de paramètres = taille de la base de données

Il existe de nombreux LLM
Certain sont open source et disponibles gratuitement
D'autres sont privés ou disponible avec un licence.
[[Liste des models pour coder en Juin 2026]]
## 3. Un environnement capable de faire fonctionne le LLM
[[Sur quel matériel faire fonctionner un LLM]]

## 4. Le coût
Faire fonctionner des modèles comme Claude Code avec des milliards de paramètres a forcément un coût en matériel et en énergie. 
Historiquement, les fournisseurs de solutions proposaient des forfaits assez généreux, avec un usage presque illimité pour des budgets inférieurs à 200$ par mois. 
Depuis quelques semaines, l'ensemble des acteurs a revu leur grille tarifaire, car ils perdent des millions de dollars par jour. 
On s'oriente de plus en plus vers un coût au token. 

## 5. Mes outils en Juin 2026
J'ai une licence assez généreuse de GitHub Copilot, qui elle aussi s'est vu restreindre récemment. Je la conserve pour le moment, car elle offre entre autres la possibilité de faire de l'autocomplétion gratuitement. Je ne sais pas si cela va encore durer longtemps. 

Pour éviter de payer beaucoup trop, j'utilise maintenant une licence DeepSeek.
Cela fonctionne avec porte monnaie qu'il faut recharger.
Le coût du token est 75% moins cher qu'ailleurs.
Le modèle de codage est maintenant un peu dépassé, mais correspond au modèle de codage que nous avions tous il y a un an.

Pour exploiter DeepSeek il faut un outil de prompting et j'utilise Code Claude CLI.

Il faut définir deux variables d'environnment
ANTHROPIC_AUTH_TOKEN = la clé fournie par DeepSeek
ANTHROPIC_BASE_URL = https://api.deepseek.com/anthropic

Depuis la ligne de commande ou depuis VSCode
Je trouve que la version ligne de commande fonctionne mieux

## 6. Outils complémentaires
Spécifiquement pour faire du développement de design web j'ai pris une licence chez uipilot.ai
Cet outil peut générer une page web ou un ensemble de pages web avec le même style. On peut faire un peu d'animation JavaScript. 
Surtout, il génère du code HTML très propre. Et avec une autre IA, je rends les pages dynamiques. 
Enfin, pour régler tous les petits soucis de mise en page, de couleurs, etc. J'utilise l'intelligence artificielle de l'outil de développement de Google Chrome. Très puissant car il fonctionne sur le rendu de la page. Et surtout, il peut me générer un prompt à passer à l'outil d'intelligence artificielle pour effectuer les corrections. 



