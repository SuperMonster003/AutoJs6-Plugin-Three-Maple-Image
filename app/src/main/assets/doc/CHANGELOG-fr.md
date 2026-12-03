******

### Historique des versions

******

## v3.5.2

###### 2026/12/03

* `Correctif` Lorsque l'apparence du plugin diffère de celle du système (par exemple un système clair et le plugin qui suit un AutoJs6 sombre), un démarrage à froid affichait d'abord le mode et la langue du système, puis basculait vers ceux du plugin. Le plugin retient désormais la dernière langue, le dernier mode et la dernière couleur de thème d'AutoJs6, si bien que le premier écran d'un démarrage à froid les utilise déjà; sur Android 12 et versions ultérieures, il indique aussi son apparence au système, si bien qu'à partir du deuxième lancement après l'installation l'écran de démarrage l'utilise d'emblée (sur Android 11 et versions antérieures, l'écran de démarrage suit toujours le système)
* `Correctif` Les boutons Annuler de la barre affichée après la suppression d'images et de l'éditeur utilisaient un terme de révocation (d'annulation de téléchargement en arabe) dans les interfaces française, espagnole, russe et arabe
* `Amélioration` Remplacement des liens vers autojs6.com par leurs adresses GitHub (ce domaine expire en mars 2027)

## v3.5.1

###### 2026/11/20

* `Amélioration` La page Historique des versions se développe et se réduit par version: une version réduite affiche sa date et le nombre d'entrées par catégorie, une version développée ne nomme chaque catégorie qu'une fois; toutes les versions peuvent être développées ou réduites d'un coup, et la plus récente s'ouvre développée
* `Amélioration` La page Historique des versions a pour titre "Historique des versions" et pour sous-titre le nom du plugin; "Historique des versions" dans les menus de la visionneuse et de l'éditeur ouvre cette page (auparavant une boîte de dialogue affichait le texte brut)
* `Amélioration` Réécriture des instructions affichées dans le Centre des plugins en cinq parties: prise en main, fonctionnalités principales, utilisation dans les scripts, prérequis et questions fréquentes

## v3.5.0

###### 2026/11/17

* `Note` Avec une sortie PNG, gallery.convert dans les scripts écrit désormais un PNG compressé avec perte lorsque quality est indiqué (quality était auparavant ignoré et le PNG toujours sans perte); omettez quality ou réglez-le sur 100 pour un PNG sans perte
* `Fonctionnalité` Compression PNG avec perte: lorsque le format est PNG, le convertisseur, la conversion par lot et le dialogue d'enregistrement de l'éditeur proposent un interrupteur "Compression avec perte" (désactivé par défaut); une fois activé, le curseur de qualité devient utilisable et de légers écarts de couleur sont admis pour un fichier plus petit. L'écart est borné (au plus 1 niveau par canal de couleur à partir de la qualité 90), la transparence est inchangée et l'image n'est pas réduite à 256 couleurs
* `Fonctionnalité` Un PNG compressé avec perte peut utiliser "Taille de fichier cible", qui choisit la qualité la plus élevée ne dépassant pas la cible
* `Amélioration` gallery.convert dans les scripts accepte targetBytes pour une sortie PNG (AutoJs6 6.8.1 ou plus récent lorsque les options indiquent format "png"); avec quality indiqué et un enregistrement en PNG, gallery.edit ouvre le dialogue d'enregistrement avec "Compression avec perte" activé

## v3.4.4

###### 2026/11/16

* `Correctif` Les paramètres d'apparence indiquaient qu'AutoJs6 était indisponible même après son installation et son activation, empêchant de suivre sa langue, son mode nuit et sa couleur de thème

## v3.4.3

###### 2026/11/07

* `Correctif` Dans le gestionnaire de fichiers d'AutoJs6, les options "Afficher comme album" et "Convertir les images" de ce plugin ne s'affichent plus en anglais dans les autres langues de l'interface

## v3.4.2

###### 2026/11/07

* `Amélioration` Le gestionnaire de fichiers d'AutoJs6 regroupe les options de menu de ce plugin dans le sous-menu "3-Maple Image", nommé comme dans le Centre des plugins (AutoJs6 6.8.1 ou ultérieur requis)

## v3.4.1

###### 2026/11/04

* `Correctif` Ordre incorrect de 3-Maple Image et des noms de fichiers dans les titres de l'interface arabe
* `Amélioration` Les entrées de l'historique des versions acceptent le focus clavier et sont lues par version complète par les lecteurs d'écran

## v3.4.0

###### 2026/10/15

* `Note` L'objet de script AutoJs6 gallery nécessite AutoJs6 6.8.0 (build 5439) ou plus récent; afficher, modifier et convertir depuis le gestionnaire de fichiers ne demandent toujours que le build 5352
* `Note` Avec gallery, un script ne traite que les fichiers auxquels il a lui-même accès: AutoJs6 ouvre les images et les transmet au plugin, AutoJs6 écrit les résultats, et une sélection ne renvoie que les images que le script peut lire
* `Fonctionnalité` Sélection d'images depuis les scripts: les scripts AutoJs6 peuvent appeler gallery.pick pour ouvrir le sélecteur de 3-Maple Image et vous laisser choisir une ou plusieurs images (le script peut limiter le nombre et les types d'image); le script reçoit le chemin, les dimensions, la taille et la date de prise de vue de chaque image. Sans accès aux photos, le plugin vous le demande d'abord
* `Fonctionnalité` Affichage depuis les scripts: gallery.view ouvre les images indiquées par un script dans la visionneuse de 3-Maple Image; le script sait quelle image vous regardez et peut fermer la visionneuse
* `Fonctionnalité` Modification depuis les scripts: gallery.edit ouvre une image dans l'éditeur de 3-Maple Image; après votre enregistrement, AutoJs6 écrit le résultat (par défaut à côté de l'original sous le nom nom_edited), et si vous quittez sans enregistrer le script reçoit null
* `Fonctionnalité` Conversion depuis les scripts: gallery.convert convertit une image sans rien afficher, avec les options du convertisseur (format, qualité, taille, taille de fichier cible, couleur de fond, conserver l'EXIF), par défaut à côté de l'original sous le nom nom_converted

## v3.3.0

###### 2026/10/15

* `Note` Les paramètres sont regroupés en Apparence, Albums et grille, Visionneuse, Édition et sortie, Gestion des médias, Stockage et À propos; vos choix actuels sont conservés
* `Note` La position reste masquée par défaut et toujours retirée à l'enregistrement; activez Paramètres > Visionneuse > Afficher la position si vous en avez besoin
* `Fonctionnalité` Diaporama: menu de la visionneuse (en haut à droite) > Diaporama, avec un intervalle (de 1 à 60 secondes), dans l'ordre ou aléatoire, lecture à l'envers, en boucle, GIF animés inclus ou non, et une transition (Aucune, Fondu, Glisser); pendant la lecture, les boutons se masquent et l'écran reste allumé, et un toucher le met en pause
* `Fonctionnalité` Définir comme fond d'écran: menu de la visionneuse > Définir comme fond d'écran; un cadre de recadrage à la forme de l'écran choisit ce qui s'affiche, sur l'Écran d'accueil, l'Écran de verrouillage ou Les deux
* `Fonctionnalité` Partager une copie: menu de la visionneuse > Partager une copie partage une copie en taille réelle sans métadonnées (appareil photo, date, position, etc.) ou une copie réduite selon son grand côté (1080, 1920 ou un nombre de pixels personnalisé); le menu ajoute aussi Modifier avec une autre application
* `Fonctionnalité` Afficher la position (Paramètres > Visionneuse): les détails montrent les coordonnées du lieu de prise de vue d'une photo, avec Ouvrir dans une carte; tant que l'option est active, l'enregistrement depuis l'éditeur, le convertisseur et la conversion par lots propose Conserver la position
* `Fonctionnalité` Détails étendus (Paramètres > Visionneuse): les détails choisis s'affichent en texte en bas de la visionneuse et se masquent avec les boutons: chemin, résolution, taille du fichier, date de prise de vue, date de modification, appareil photo, vitesse et ouverture, focale, ISO et position
* `Fonctionnalité` Gestes de la visionneuse (Paramètres > Visionneuse): Zoom à un doigt (double toucher, garder le doigt posé et glisser vers le haut ou le bas), le double toucher agrandit à 2,5x ou en pixels réels, zoom maximal (5x, 10x ou pixels réels), toucher les bords pour tourner les pages, balayer vers le bas pour fermer, balayer à gauche pour la luminosité
* `Fonctionnalité` Affichage de la visionneuse (Paramètres > Visionneuse): orientation de l'écran (suivre le système, garder l'orientation d'ouverture, selon la forme de l'image), fond noir, luminosité maximale, masquer les barres système, garder l'écran allumé, bande de vignettes, qualité maximale
* `Fonctionnalité` Albums et grille (Paramètres > Albums et grille): colonnes des albums et des images (séparément en portrait et en paysage), coins et espacement des vignettes, vignettes recadrées en carré, badges de type de fichier, nombre d'images, noms d'albums sur une ligne, vignettes animées, et couvertures d'albums avec l'image la plus récente ou la plus ancienne; un album peut aussi avoir la sienne: sélectionnez une image de l'album puis Plus > Définir comme couverture
* `Fonctionnalité` Tablettes, pliables et paysage: dans une fenêtre assez large, l'accueil montre les albums à gauche et l'album ouvert à droite; en paysage, la bande de vignettes de la visionneuse passe sur le côté droit; plier, déplier, tourner l'appareil ou partager l'écran conserve l'album ouvert
* `Fonctionnalité` Claviers et télécommandes: l'image ou l'album qui a le focus dans une grille a un contour bien visible; dans la visionneuse, les flèches gauche et droite et Page Up / Page Down tournent les pages; la touche d'effacement (Retour arrière ou Suppr) supprime l'image affichée et, dans une grille d'images, les images sélectionnées ou celle qui a le focus
* `Correctif` Sur Android 11 et versions ultérieures, annuler un remplacement ou une rotation enregistrée demandait deux fois la confirmation du système pour la même image
* `Correctif` Le zoom par double toucher puis glissement sautait d'abord à 2,5x avant de zoomer
* `Correctif` Sous Android 7, renommer un album laissait dans la liste un album à l'ancien nom dont les images ne s'ouvraient pas
* `Amélioration` Lecteurs d'écran (TalkBack): chaque image d'une grille annonce son nom de fichier et sa date; les titres des groupes de paramètres sont des en-têtes entre lesquels on peut sauter
* `Amélioration` Le texte de la barre supérieure et du bas de la visionneuse est désormais blanc pur, donc lisible aussi sur des images claires
* `Amélioration` Avec Supprimer les animations activé dans le système, les changements de page au clavier et les transitions du diaporama dans la visionneuse ne sont plus animés non plus
* `Amélioration` La taille du cache des vignettes suit l'espace libre du téléphone (plus petite quand il reste peu de place, 250 Mo au plus); quand la mémoire manque ou que l'application est en arrière-plan depuis un moment, la galerie libère la mémoire qu'elle occupe

## v3.2.0

###### 2026/10/15

* `Note` Nécessite AutoJs6 6.8.0 (une version de développement du 2026-10-15 ou ultérieure, ou une version stable, avec un numéro de build de 5352 ou plus); les versions de développement antérieures également numérotées 5352 ne suffisent pas
* `Note` Les hôtes sans protocole v24 ignorent toutes les actions du gestionnaire de fichiers de ce plugin, y compris l'affichage d'une image ou des images sélectionnées, la navigation dans un dossier comme album, l'édition, la conversion et la conversion par lots
* `Note` Le remplacement de l'original peut être annulé une fois, depuis sa notification: lors d'une modification ou d'une conversion dans cette application, une sauvegarde de l'original est gardée jusqu'au remplacement suivant (les images de plus de 256 MiB préviennent d'abord que l'annulation est impossible); depuis le gestionnaire de fichiers AutoJs6, l'annulation reste possible pendant 8 secondes
* `Fonctionnalité` Éditeur repensé: la barre du haut propose Annuler, Rétablir, Comparer (maintenez appuyé pour voir l'original) et Enregistrer; les outils sont regroupés en Transformer, Ajuster, Filtres, Dessiner, Annoter et Texte; le canevas se zoome à deux doigts et se fait glisser
* `Fonctionnalité` Filtres: 14 (par exemple Mono, Sépia, Vintage, Pellicule, Délavé), avec une intensité réglable, combinables avec les réglages
* `Fonctionnalité` Ajuster gagne Exposition, Teinte, Hautes lumières, Ombres, Netteté et Vignette
* `Fonctionnalité` Transformer gagne Redimensionner: en pourcentage, selon le grand côté ou avec une largeur et une hauteur choisies (proportions verrouillables)
* `Fonctionnalité` Annoter: rectangles, ellipses, flèches et lignes, tracés en faisant glisser sur l'image puis déplaçables et redimensionnables; rectangles et ellipses peuvent être en contour ou pleins
* `Fonctionnalité` Appui long sur le canevas pour prélever une couleur: une loupe montre les pixels sous le doigt et la valeur de la couleur, qui devient celle du pinceau et des annotations au relâchement
* `Fonctionnalité` L'enregistrement propose Remplacer l'original (désactivé par défaut) et Conserver les infos de prise de vue (appareil, date et réglages d'exposition; la position est toujours retirée), et affiche le nom du fichier qui sera enregistré
* `Fonctionnalité` Les images pivotées peuvent être enregistrées depuis la visionneuse: un JPEG ne reçoit qu'une nouvelle balise d'orientation, sans recompression; PNG et WebP sont réencodés. Désactivable dans Paramètres > Visionneuse > Proposer d'enregistrer les rotations
* `Fonctionnalité` Le convertisseur utilise le même écran de réglages que la conversion par lots et peut lui aussi remplacer l'original
* `Fonctionnalité` Depuis le gestionnaire de fichiers AutoJs6: Modifier l'image et Convertir l'image peuvent remplacer l'original; Afficher l'image peut supprimer les images ouvertes ou sélectionnées, qui vont dans la Corbeille d'AutoJs6 et se récupèrent avec Annuler (les autres images du dossier atteintes en balayant ne peuvent pas être supprimées)
* `Correctif` Absence des actions de modification et de conversion des images dans le menu "Plus" des fichiers image du gestionnaire de fichiers AutoJs6
* `Correctif` Sur Android 15, renommer ou supprimer des images sur une carte de stockage demandait une confirmation du système, même pour les images enregistrées par cette application
* `Correctif` Sur un téléphone en paysage, un panneau d'outil de l'éditeur (comme Pinceau) pouvait remplir l'écran et masquer l'image et le bouton OK; les panneaux occupent désormais au plus la moitié de l'écran et le reste défile

## v3.1.2

###### 2026/10/14

* `Note` La conversion par lot depuis le gestionnaire de fichiers d'AutoJs6 nécessite une version d'AutoJs6 avec un bouton Plus dans la barre de sélection, que les versions publiées d'AutoJs6 n'ont pas encore; en attendant, convertissez par lot depuis les albums de ce plugin
* `Fonctionnalité` Conversion par lot: sélectionnez des images dans un album et choisissez Plus > Convertir pour toutes les convertir avec les mêmes réglages (format, qualité, taille d'origine / pourcentage / grand côté, rotation dans le sens horaire, fond JPEG pour la transparence, conserver ou non les données EXIF sûres)
* `Fonctionnalité` Les images converties par lot sont enregistrées à côté des originales sous le nom <nom>_converted et ne les remplacent jamais; pour les albums où Android n'autorise pas l'ajout d'images (comme Download), elles vont dans un dossier du même nom sous Pictures
* `Fonctionnalité` Le lot affiche sa progression et peut être annulé à tout moment (l'image en cours est enregistrée entièrement ou pas du tout); les images qui n'ont pas pu être converties sont listées avec la raison et peuvent être réessayées avec les mêmes réglages
* `Fonctionnalité` Dans le gestionnaire de fichiers d'AutoJs6, Convertir les images agit sur les images sélectionnées: les nouvelles images sont enregistrées à côté des originales, et seulement si toutes sont converties, donc un échec ne laisse aucun nouveau fichier
* `Correctif` Après l'ouverture d'une image depuis un album, l'image suivante ou précédente restait parfois en chargement, et Imprimer restait indisponible

## v3.1.1

###### 2026/10/14

* `Note` Masquer un album place un fichier .nomedia dans son dossier: les autres galeries n'affichent plus ses images non plus (rien n'est supprimé); sur Android 11 et versions ultérieures, il faut d'abord l'accès à tous les fichiers. Pour retirer un album de cette galerie seulement, utilisez Exclure
* `Note` Exclure ne concerne que cette galerie: les albums exclus n'apparaissent plus dans la liste des albums, toutes les images, les favoris ni la recherche, les fichiers de l'appareil ne changent pas, et Paramètres > Dossiers exclus les rétablit
* `Fonctionnalité` Sélection multiple dans la liste des albums: un appui long permet d'épingler, exclure, masquer, supprimer des albums entiers (vers la corbeille, avec annulation) ou renommer un album
* `Fonctionnalité` Les albums épinglés viennent juste après Favoris, avant les autres, avec une marque d'épingle
* `Fonctionnalité` Paramètres > Dossiers masqués liste les dossiers masqués et les affiche à nouveau, et peut aussi les montrer à la fin de la liste des albums (consultation et partage seulement)
* `Fonctionnalité` Le tri passe dans une boîte de dialogue: ordre aléatoire et groupes par jour ou par mois (le titre du groupe reste en haut), éventuellement pour l'album courant seulement; la liste des albums se trie par nom, date de modification, date de prise de vue ou nombre d'images et s'en souvient
* `Fonctionnalité` Recherche: l'accueil cherche dans les noms d'albums et de fichiers, et l'image ouverte parcourt les résultats; dans un album, la recherche filtre par nom de fichier
* `Correctif` Déplacer une image d'une carte mémoire vers un album du stockage interne (ou l'inverse) la laissait sur son stockage d'origine, dans un autre album du même nom, et les copies allaient toujours sur le stockage interne; les deux arrivent maintenant dans l'album choisi
* `Correctif` Sur Android 7-10, supprimer, déplacer ou renommer des images d'une carte mémoire pouvait laisser des copies ou créer des dossiers en trop sur le stockage interne; ces versions ne permettent pas aux applications de modifier la carte, ces images restent donc telles quelles avec un message

## v3.1.0

###### 2026/10/14

* `Note` Les images supprimées vont d'abord dans une corbeille: sur Android 11+ celle du système (visible aussi dans les autres galeries), vidée par le système après environ 30 jours; sur Android 7-10 celle de l'application, conservée 30 jours et limitée à un dixième de l'espace libre (2 GiB au plus), supprimée avec l'application. Elle peut être désactivée dans Paramètres > Corbeille; la suppression demande alors une confirmation et ne peut pas être annulée
* `Note` Sur Android 11+ le système confirme chaque lot qui supprime, déplace ou renomme des images enregistrées par d'autres applications; activer Gestion des médias (Android 12+) dans Paramètres > Autorisation de stockage supprime ces confirmations
* `Fonctionnalité` La grille d'images permet la sélection multiple: appui long sur une image pour commencer, appui pour ajouter ou retirer, garder le doigt posé après l'appui long et glisser pour sélectionner une plage (la grille défile près du haut ou du bas), tout sélectionner ou inverser; partager, ajouter aux favoris, déplacer, copier ou supprimer plusieurs images à la fois, renommer une image ou afficher ses détails
* `Fonctionnalité` Une suppression peut être annulée depuis la barre du bas; le menu de l'accueil gagne Corbeille, qui indique les jours restants de chaque image et permet de restaurer, supprimer définitivement ou vider
* `Fonctionnalité` Déplacer et copier proposent un album ou un nouvel album dans Pictures, les albums récents en premier; si la cible contient déjà des images du même nom, une seule question: conserver les deux (un numéro est ajouté au nouveau nom), ignorer, ou remplacer (les images existantes vont dans la corbeille); les lots affichent la progression et peuvent être annulés; déplacer et renommer peuvent être annulés
* `Fonctionnalité` Favoris: les images favorites sont réunies dans l'album Favoris en tête de la liste des albums; sur Android 11+ Synchroniser les favoris du système dans les paramètres les rend visibles aux autres galeries
* `Fonctionnalité` Ouverte depuis un album, la visionneuse gagne un bouton cœur dans la barre du haut, et Supprimer remplace Ouvrir avec dans la barre du bas; Ouvrir avec, Renommer, Déplacer et Copier sont dans le menu en haut à droite
* `Fonctionnalité` Les images des dossiers autorisés peuvent être supprimées (définitivement, après confirmation, sans corbeille) et renommées
* `Dépendance` Ajout de Room 2.8.1 pour conserver les favoris et les entrées de la corbeille d'Android 7-10

## v3.0.0

###### 2026/10/13

* `Note` Lancée seule, l'application demande une fois l'accès aux photos (photos et vidéos sur Android 13+, stockage sur les versions antérieures) pour afficher les albums; en cas de refus elle ne le redemande plus d'elle-même, l'affichage, la retouche et la conversion restent possibles via le sélecteur du système, et l'accès peut être accordé plus tard depuis l'accueil ou Paramètres > Autorisation de stockage. Ouvrir des images depuis AutoJs6 ou d'autres applications ne demande jamais d'autorisation
* `Fonctionnalité` L'écran d'accueil devient une vue en albums: images de l'appareil regroupées par dossier (couverture, nom, nombre) ou vue à plat du contenu de tous les dossiers; la grille propose 3 à 6 colonnes (menu ou pincement), un tri par nom, date de modification, date de prise de vue ou taille mémorisé par album, une barre de défilement rapide avec indication de date et l'actualisation par glissement
* `Fonctionnalité` La visionneuse parcourt tout l'album par glissement à gauche et à droite, une bande de miniatures saute à une page au toucher et la grille revient à la dernière image vue
* `Fonctionnalité` Faites pivoter une image à deux doigts; au relâchement elle se cale sur le quart de tour le plus proche, ne change que l'affichage, peut être annulée et se désactive dans Paramètres > Visionneuse
* `Fonctionnalité` Une nouvelle page Autorisation de stockage dans les Paramètres affiche l'accès actuel, l'accorde de nouveau, gère les photos sélectionnées sur Android 14+, ajoute ou retire des dossiers autorisés (affichés comme albums même sans accès aux photos) et propose l'option Accès à tous les fichiers
* `Fonctionnalité` Le menu de dossier du gestionnaire de fichiers d'AutoJs6 gagne Afficher comme album, qui montre les images du dossier en grille et ouvre ses sous-dossiers
* `Dépendance` Ajout de Navigation Compose 2.10.2 pour la navigation entre l'accueil et les pages d'album

## v2.1.0

###### 2026/10/13

* `Note` L'APK contient désormais libandroidx.graphics.path.so, une bibliothèque native fournie avec Jetpack Compose (environ 10 KB pour chacune des ABI arm64-v8a, armeabi-v7a, x86_64 et x86) ; le plugin lui-même ne contient toujours aucun code natif et reste un APK universel unique
* `Note` Les premiers lancements après l'installation sont un peu plus lents sur les appareils anciens jusqu'à ce que le système termine son optimisation en arrière-plan
* `Fonctionnalité` Toute l'interface passe à Material 3 (Jetpack Compose): accueil, paramètres, à propos, historique des versions, visionneuse, éditeur et convertisseur sont refaits, suivent la couleur du thème et le mode sombre, et prennent en charge les grandes polices et la disposition de droite à gauche
* `Fonctionnalité` La barre d'outils de l'éditeur devient des bandes d'outils groupées avec icônes et libellés (transformer, ajuster, dessiner, texte); le panneau de paramètres suit l'outil actif et les dialogues de texte, d'enregistrement et de palette sont refaits
* `Fonctionnalité` Le convertisseur passe d'un dialogue à une page complète qui n'affiche que les champs du mode de redimensionnement actuel, avec la résolution de sortie, la taille estimée et le suffixe fixés en bas
* `Fonctionnalité` La barre inférieure de la visionneuse propose désormais Détails, Pivoter, Modifier, Partager et Ouvrir avec; les images ouvertes depuis l'accueil autonome ou depuis une autre application passent directement à l'éditeur et enregistrent le résultat
* `Correctif` La page d'historique des versions dans l'application était vide (les titres de version ## du fichier généré n'étaient pas reconnus)
* `Correctif` Après le passage de la langue de l'application à l'arabe, les pages déjà ouvertes gardaient une disposition de gauche à droite
* `Correctif` En mode clair, les icônes de la barre d'état de la visionneuse et de l'éditeur suivaient le thème de la page et devenaient sombres, donc invisibles sur le fond sombre
* `Amélioration` Les icônes du centre de plugins utilisent les tailles, positions, images claires et sombres et fonds circulaires réglés dans Icon Studio, avec les sources et paramètres permettant de les reproduire
* `Amélioration` Les icônes des informations d'application Android utilisent les illustrations et les fonds clairs et sombres d'Icon Studio, en conservant les images transparentes du centre de plugins et les choix du lanceur
* `Amélioration` Les icônes sont unifiées en vecteurs Material 24 dp; les icônes bitmap et les ressources de couleur, de style et de texte inutilisées sont supprimées
* `Amélioration` Un profil de référence de démarrage intégré réduit le coût du démarrage à froid de l'accueil après la migration de l'interface une fois que le système a effectué son optimisation en arrière-plan
* `Dépendance` Ajout de Jetpack Compose BOM 2026.09.00 pour la migration de l'interface
* `Dépendance` Ajout de l'intégration Glide Compose 1.0.0-beta10 pour le chargement des images dans les écrans Compose
* `Dépendance` Mise à jour de Glide 5.0.5 -> 5.0.9
* `Dépendance` Mise à jour des plugins AutoJs6 Gradle Platform Versions et Native Alignment 1.9.0 -> 1.9.1

## v2.0.0

###### 2026/10/04

* `Note` L'identifiant passe de io.github.supermonster003.autojs6.plugin.imageviewer / io.github.supermonster003.autojs6.plugin.imagetools à io.github.supermonster003.autojs6.plugin.three.maple.image. Android installe une application distincte; les anciennes applications et leurs données peuvent être conservées, sans migration automatique des paramètres
* `Fonctionnalité` Image Viewer et Image Tools sont réunis dans 3-Maple Image pour afficher, retoucher et convertir les images
* `Fonctionnalité` Un écran d'accueil autonome permet de choisir une image, de la retoucher ou convertir et d'enregistrer le résultat à l'emplacement choisi
* `Fonctionnalité` Les paramètres communs proposent la langue, le mode sombre, la couleur et quatre icônes de lanceur

## v1.3.1

###### 2026/09/19

* `Correctif` Avertissements de lecture SDK XML v4 avec AGP 9.1 et contrôles d'alignement natif des APK déclenchés par erreur lors de l'assemblage des tests unitaires JVM, avec les plugins de compilation partagés 1.8.3
* `Amélioration` compileSdk et targetSdk passent à 37 (Android 17) ; le comportement du plugin ne dépend pas de la nouvelle cible

## v1.3.0

###### 2026/09/13

* `Fonctionnalité` Historique local accessible depuis l'interface, avec traductions et repli en anglais
* `Amélioration` Vérification de la signature complète, des APK attendus et de la reproductibilité de la documentation

## v1.2.0

###### 2026/09/12

* `Fonctionnalité` Visionneuse repensée en écran immersif bord à bord : l'image remplit désormais toute la fenêtre sous les barres d'état et de navigation, et les barres supérieure et inférieure sont des calques translucides qui se masquent ou reviennent d'un simple appui
* `Fonctionnalité` Barre de titre en surimpression avec le nom du fichier, un compteur de pages du type `3 / 12` lors du parcours d'un dossier ou d'une sélection, et un menu en haut à droite regroupant `Réinitialiser le zoom` et `Imprimer / enregistrer en PDF`
* `Fonctionnalité` Barre d'actions inférieure avec des boutons à icône `Détails`, `Pivoter`, `Partager` et `Ouvrir avec`, plus un bouton flottant pause / reprise qui n'apparaît que pour les GIF animés
* `Fonctionnalité` Les détails de l'image s'ouvrent désormais dans un panneau inférieur glissant avec le nom du fichier, le type MIME, la taille, la résolution, les informations de couleur décodées et les champs EXIF ; balayez vers le bas, appuyez sur l'image ou sur retour pour le fermer
* `Amélioration` Prise en charge bord à bord des barres système et des encoches d'écran, afin que l'interface reste entièrement visible sur Android 15 et versions ultérieures au lieu d'être recouverte par les barres système
* `Amélioration` Chaque commande à icône porte une description d'accessibilité correspondant à son ancien libellé textuel
* `Amélioration` La vérification de compilation rejette les dépendances natives involontaires et produit un rapport JSON

## v1.1.0

###### 2026/08/31

* `Note` La navigation dans un même dossier et la sélection multiple explicite via explorer-action v12 nécessitent la build 5276 ou ultérieure de l'hôte AutoJs6
* `Fonctionnalité` Parcours des images prises en charge d'un même dossier par balayage dans l'ordre naturel des noms, ou ouverture d'une sélection explicite de 128 images maximum en conservant l'ordre choisi dans l'hôte
* `Fonctionnalité` Gestes et commandes enrichis avec zoom par pincement centré sur le toucher, zoom 2.5x par double toucher, rotation de la vue de 90 degrés, indicateur temporaire du zoom et pause/reprise des GIF animés
* `Fonctionnalité` Détails EXIF à la demande avec correction automatique des 8 orientations et coordonnées GPS toujours masquées, informations de profondeur de pixel et d'espace colorimétrique si disponibles, puis impression ou enregistrement de l'image complète en PDF
* `Fonctionnalité` Prise en charge de HEIC / HEIF sous Android 9 ou ultérieur et d'AVIF sous Android 12 ou ultérieur, avec de vraies sondes de décodage et des messages explicites en cas d'indisponibilité
* `Fonctionnalité` Affichage par tuiles des très grandes images JPEG / PNG et HEIC / HEIF statiques, avec aperçu borné et tuiles haute résolution de la zone visible dans un budget mémoire limité
* `Amélioration` Validation renforcée des requêtes explorer-action v12, cibles, contenus, tailles et enfants directs sur tous les points d'entrée, avec accès temporaire en lecture seule et sans permission de stockage ou de réseau
* `Amélioration` Interface et documentation utilisateur enrichies dans 10 langues, avec une galerie de cinq captures provenant de l'interface Android réelle
* `Dépendance` Ajout d'AndroidX ExifInterface 1.4.2 pour l'analyse en lecture seule des métadonnées EXIF

## v1.0.1

###### 2026/08/08

* `Correctif` L'activation du plugin dans le centre des plugins d'AutoJs6 échouait car le service renvoyait une liaison vide (onNullBinding)
* `Amélioration` Nom et description du plugin allégés, avec une formulation cohérente dans tous les documents traduits

## v1.0.0

###### 2026/08/02

* `Fonctionnalité` Première version d'Image Viewer: une action principale `Afficher l'image` pour le gestionnaire de fichiers d'AutoJs6, ouvrant les fichiers images pris en charge dans une visionneuse dédiée d'un simple toucher
* `Fonctionnalité` Prise en charge de 8 extensions, BMP / GIF / JFIF / JPE / JPEG / JPG / PNG / WEBP, décodées par Android et Glide, avec lecture automatique des GIF animés
* `Fonctionnalité` Visionneuse avec ajustement à l'écran, zoom par pincement jusqu'à 5x centré sur les doigts, déplacement à un doigt, restauration par double toucher et masquage des commandes au toucher
* `Fonctionnalité` Nom du fichier dans la barre de titre, type MIME, taille et résolution décodée dans la barre d'informations, plus les actions `Réinitialiser le zoom`, `Partager` et `Ouvrir avec une autre application` (excluant le plugin lui-même)
* `Fonctionnalité` Entrées isolées pour le gestionnaire de fichiers et pour `ACTION_VIEW` externe, toutes deux protégées par des URI de contenu temporaires en lecture seule et une validation point par point, avec un plafond de 8 TiB par fichier et aucune permission de stockage ni de réseau
* `Fonctionnalité` Service du plugin enregistré sur la version 2 du protocole explorer-action, nécessitant la build 5269 ou ultérieure de l'hôte
* `Fonctionnalité` Métadonnées du plugin, interface, instructions et documents en chinois simplifié, chinois traditionnel (Hong Kong / Taïwan), anglais, français, espagnol, japonais, coréen, russe et arabe
* `Dépendance` Introduction de Glide 5.0.5 comme moteur de décodage et de rendu d'images
