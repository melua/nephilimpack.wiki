| Sommaire        |
| --------------- |
| [[Home]]        |
| [[Develop]]     |
| [[Download]]    |
| [[Participate]] |
| [[Support]]     |
| [[Tools]]       |

## Editeur de code source

Pour la traduction habituelle, un éditeur de code source est suffisant et plus réactif :\\
pour la vie de tous les jours et plus encore je vous conseille d'utiliser cet excellent éditeur de code source qu'est [Notepad++](http://notepad-plus.sourceforge.net/)

## Afficher les blancs et les tabulations

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/npp_1.jpg)

## Fenêtre Remplacer (à utiliser avec parcimonie)

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/npp_2.jpg)

Respecter la casse : fait la différence entre majusucles et minuscules (Reussi - reussi) \\
Wrap around : autorise le changement d'expressions à l'intérieur de mots (réussite)

## Tableur
Le tableur est indispensable pour les modifications lourdes et pour copier/coller lors des changements de version de L2. Attention le tableur Microsoft Excel ne permet pas d'enregistrer au format d'encodage UTF-8, vous devez utiliser un tableur comme [[http://fr.openoffice.org/|OpenOffice Calc]] (en cas de problèmes avec la 3.2.0 utilisez une [[http://archive.services.openoffice.org/pub/openoffice-archive/localized/fr|version antérieure]]). Faites une installation personnalisée et n'installez que Calc !

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/scalc_1.jpg)

Pour ouvrir les fichiers faites clique-droit //ouvrir avec...// et choisissez //OpenOffice.org 3.0//,
cette fenêtre apparait alors :\\

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/scalc_2.jpg)

Choisissez //Texte CSV//

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/scalc_3.jpg)

Sélectionnez correctement: Unicode UTF-8, Séparé par : Tabulation, pas de séparateur de texte
Lors de l'enregistrement de votre fichier, cette fenêtre apparait :\\

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/scalc_4.jpg)


Sélectionnez OUI, vous pouvez aussi choisir de ne plus afficher cet avertissement
#### Un mauvais encodage peut être catastrophique pour l'avancée du développement alors respectez ces règles à la lettre !</note>
  * Les lignes commençant par = ou + ne sont généralement pas interprétées comme du texte mais comme une formule calcul, il en résulte un message d'erreur #NAME? ou #NOM? qui écrase les données : vérifiez que vous n'avez pas de tels messages d'erreurs avant d'enregistrer. La mise au format texte de la cellule et l'ajout d'un espace devant le symbole règle le problème, si il est trop tard récupérez la phrase dans le dossier originals !
  * Pour la traduction de masse n'utilisez pas Remplacer Tout si vous ne maitrisez pas parfaitement cet outil, pensez à faire respecter la casse et ne changez que des mots entiers  tout en prenant en compte les homonymies pour les mots sans accents.
  * Je vous conseille l'utilisation de **Notepad++** pour Chercher/Remplacer tout !

## Encodeur L2
Il faut utiliser [[L2Dat_EncDec|https://forge.melua.fr/melua/nephilimpack/raw/master/tools/includes/L2Dat_EncDec.zip?raw=true]]

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/l2datencdec_1.jpg)

Dans Option vérifiez bien ceci:

![](https://forge.melua.fr/melua/nephilimpack/raw/master/images/l2datencdec_2.jpg)