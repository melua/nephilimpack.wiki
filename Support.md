| Sommaire        |
| --------------- |
| [[Home]]        |
| [[Develop]]     |
| [[Download]]    |
| [[Participate]] |
| [[Support]]     |
| [[Tools]]       |

## Fonctionnement Global
Le fonctionnement de l'installeur du Nephilim Pack est assez simple, il a été créé pour éviter un maximum d'erreurs de l'utilisateur malheureusement il a ses limites. Si vous avez eu des problèmes pendant ou après l'installation du Nephilim Pack ou si vous désirez simplement vous instruire, cette page vous intéressera. Dans la suite de cette aide nous utiliserons le terme **INP** pour désigner l'installeur du Nephilim Pack, et **system** pour désigner le dossier system dans le répertoire de Lineage II.

## Sauvegarde
Si c'est la première fois que vous lancez l'INP (en vérité si il ne trouve pas de install.log dans le répertoire de L2) une proposition de sauvegarde de tout le dossier *system* vous est proposée. Notez que dans le cadre d'une utilisation adéquate cela est totalement inutile.

## Patchage
L'INP utilise le patcher de **DStuff** pour modifier les entêtes des fichiers contenu dans le dossier **system** (et seulement dans ce dossier !), c'est un préalable à toute customisation du client. Le patcher sauvegarde tous les fichier qu'il modifie dans le dossier *backup* qu'il crée, si il y a deja un dossier *backup* l'INP vous demandera de le renommer/supprimer. Attention les fichiers décodés/réencodés sont considérés comme corrompus par l'updateur officiel de L2 (LineageII.exe) ne faites plus de Check Files ! Une fois patché l'INP renomme l2.bin en l2.exe, qui sera lancé via le fichier **loaderCT1++.exe** (pour le tromper).


## Traduction
L'INP intègre déjà les fichiers de traduction, l'installation consiste en un simple écrasement par des fichiers traduits prépatchés, APRES SAUVEGARDE des fichiers dans le dossier *enc-english* créé par l'INP.

## Options
L'INP doit télécharger les options à partir du dépôt *extra*, en cas de problème de connexion, de droits utilisateurs ou de firewall, il ne parviendra pas à récupérer les fichiers et cela provoquera une erreur. Là encore l'installation consiste en un simple écrasement APRES SAUVEGARDE des fichiers dans le dossier *enc-english* créé par l'INP. Les éventuelles textures (patch nude) sont simplment ajoutées il n'y a donc PAS de sauvegarde à faire du dossier *systextures*.

## Désinstallation
**OUI** l'INP peut aussi désinstaller et c'est mille fois plus conseillé que faire un Check Files qui va faire un melting-pot de votre client L2. Vous pouvez installer/désinstaller le Nephilim Pack et ses options AUTANT DE FOIS QUE VOUS LE VOULEZ cela ne causera aucun soucis de stabilité (lors de nos test il arrive que nous testions l'installeur une trentaine de fois sur le même client). L'INP vous proposera soit une désinstallation, c'est-à-dire une restauration de tous les fichiers de *enc-english* (et dans ce cas votre client est toujours patché) soit un dépatchage, c'est-à-dire une restauration de tous les fichiers de *backup*. Si par mégarde vous avez supprimé le dossier *enc-english* ou *backup* il vous reste toujours la sauvegarde faites lors de la première installation du Nephilim Pack (voir plus haut).

## Erreurs Fréquentes
Les raisons possibles de la panne sont listées par ordre descendant de probabilité.

### Le patchage a échoué
- Il y a un fichier intrus (inconnu du patcher) dans votre dossier *system* => supprimez le(s) fichier(s) intrus
- Votre antivirus bloque l2encdec.exe (utilisé par le patcher) => réglez votre antivirus
- Votre client (ou un ficier en particulier) est déjà patché (par un tiers) => restaurez-le dans son état original
- Votre client ne correspond pas à la version supportée par l'INP => téléchargez la bonne version
- Il y a deja un dossier *backup* => supprimez-le ou renommez-le

### La traduction a échoué
- Vous n'avez pas des droits utilisateur suffisants => exécutez en tant qu'administrateur
- Votre client était en cours d'utilisation => quittez L2 avant d'utiliser l'INP

### Un téléchargement a echoué
- Votre firewall bloque l'INP => réglez votre firewall
- Vous n'avez pas des droits utilisateur suffisants => exécutez en tant qu'administrateur
- Votre connexion internet a été interrompue => vérifiez votre connectivité
- Votre débit est trop faible => installez depuis une autre connexion
- Le dépot *extra* est indisponible => prenez votre mal en patience

### Le jeu ne se lance pas
- Vous n'avez pas des droits utilisateur suffisants => exécutez en tant qu'administrateur
- Vous avez fait un Check Files après l'installation => faites une désinstallation complète de l'INP
- Vous n'avez pas fait les deux Check Files recommandés avant l'installation => faites une désinstallation complète de l'INP et faites deux CF
- Votre ordinateur est mal configuré => configurez votre ordinateur, en particulier les paramètres vidéo

## Questions Fréquentes

### J'ai installé une option qui ne me plait pas ! Comment faire pour la désinstaller ?
C'est assez simple, soit vous connaissez le fichier modifié et il suffit de récupérer l'original fraichement patché dans *enc-english* et le copier dans *system*, soit vous ne connaissez pas quel est le fichier responsable de cette option, en quel cas vous n'avez qu'à lancer l'INP et choisir *Désinstallation partielle* dans la liste déroulante du choix d'installation ; puis réinstaller (l'INP détectera automatiquement que votre client est toujours patché).