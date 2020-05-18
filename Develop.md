##### Le Nephilim Pack est un projet open-source, vous pouvez consulter les sources sur [assembla.com](http://trac2.assembla.com/nephilimpack) : [dernière révision system](http://trac2.assembla.com/nephilimpack/log/CT2.6/system/) et [dernière modification](http://trac2.assembla.com/nephilimpack/changeset/).

| Sommaire        |
| --------------- |
| [[Home]]        |
| [[Develop]]     |
| [[Download]]    |
| [[Participate]] |
| [[Support]]     |
| [[Tools]]       |

## Fonctionnement

Le travail du Nephilim Pack est divisé en deux parties distinctes, les //sources// et les //systems//.
Les sources sont EN CLAIR et traduites par toute l'équipe dans les fichiers .TSV (à l'aide d'un tableur ou d'un editeur de texte)
Les systems sont ENCODES par les développeurs en fichiers .DAT à l'aide de L2Dat_EncDec (voir plus bas).

## Les 15 étapes du développement
1. Récupérer les sources
1. Ouvrir la source dans un tableur ou dans un éditeur compatibles UTF-8
1. Traduire (profitez de toutes les fonctions de votre éditeur de code source ou tableur)
1. Enregistrer au format //Texte Séparé par Tabulation// (.TSV) encodé en UTF-8
1. Livrer les fichiers traduits
1. Récupérer les sources traduites
1. Vérifier l'intégrité du fichier
1. Encoder au format .DAT grace à un encodeur L2
1. Tester en situation de jeu
1. Livrer les fichiers finis

## Règles
Une désorganisation peut être catastrophique pour l'avancée du développement, le Nephilim Pack répond donc à un certain nombre de règles à respecter à la lettre.

  - Encoder en UTF-8
  - Séparateur tabulation uniquement (pas de "")
  - Pas de fautes d'orthographe/conjugaison
  - Pas de majuscules accentuées
  - Pas de traduction des noms propres (Zones, NPCs, Equipements, Items)
  - Uniquement des cellules au format texte

## Tutoriels

Afin de faciliter la formation de nos développeur, nous avons mis en ligne un certain nombre de tutoriels, il est impératif de les avoir tous lus !

  * les [outils du développeur](outils_du_developpeur)
  * comment [récupérer les fichiers](recuperer_les_fichiers)
  * comment [mettre à jour les fichiers](mettre_a_jour_les_fichiers)
  * du bon usage des [expressions régulières](http://www.siteduzero.com/tutoriel-3-14608-les-expressions-regulieres-partie-1-2.html)
  * comment [envoyer les fichiers](envoyer_les_fichiers)

## Priorités

Comme tout projet nous avons des priorités, les nôtres se situent au niveau des fichiers, vous êtes encouragé à suivre ce tableau mais il n'a rien d'impératif.

###  Fichier  /  Fonction  /  Lignes  /  Importance
-  actionname-e.dat  | Description des actions des joueurs |  **180**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)
-  classinfo-e.dat  | Citations visibles lors de la création de personnage |  **13**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)
-  gametip-e.dat  | Astuces affichées lors du chargement jeu |  **254**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)
-  skillname-e.patch  | Description des RB dans skillname |  **297**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)
-  sysstring-e.dat  | L'interface du jeu |  **2223**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)
-  systemmsg-e.dat  | Les messages systeme |  **3021**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)
-  zonename-e.dat  | Noms affichés lors des changements de zones |  **490**  |  ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/done.gif)
- Lignes totales **6478**
- Priorité ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif)  Haute /![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) Moyenne / ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/urgent.gif) Basse / ![](https://git.melua.fr/melua/nephilimpack/raw/branch/master/images/done.gif) Terminé