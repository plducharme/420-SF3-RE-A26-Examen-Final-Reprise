# 420-SF3-RE Session Automne 2026 - Examen Final (Reprise) - Partie Pratique

## Contexte
On vous demande d'implémenter un petit atelier de dessin qui va afficher des QGraphicsItems sur une scène à partir d'un fichier ou de contrôles.


## Contraintes
- Vous choisissez la classe parente à utiliser, il est recommandé d'utiliser un ``QMainWindow``
- L'application doit être implémentée dans le module ``atelier_formes.py``
- Les IAs et le "full line completion" sont formellement interdits et considérés comme du plagiat
  - Dans PyCharm, sous ``Settings > Editor > General > Inline Completion``, assurez-vous que toutes les suggestions de complétion sont désactivées
    - ``Enable local Full Line completion suggestions``
    - ``Enable cloud completion suggestions``

    ![completion](completion.png)
- Vous pouvez utiliser les dispositions (layouts) de votre choix
- Le nom de la classe principale doit être ``AtelierFormes``
- Doit absolument utiliser la bibliothèque PySide6 et les built-ins de Python
  - Aucune bibliothèque externe
- Seuls les ordinateurs du cégep peuvent être utilisés
- Vous avez droit à:
  - Github
  - Les notes de cours sur LEA
  - python.org
  - documentation officielle de PySide6 [PySide6](https://doc.qt.io/qtforpython-6/PySide6/QtWidgets/index.html)


## Pro Tips
- Commencer par les éléments qui vous semblent plus faciles
- Les éléments graphiques demandés ont tous été démontrés en exemple
  - Il est donc recommandé d'avoir une deuxième fenêtre de PyCharm avec le dépôt du cours
    - Git: https://github.com/plducharme/420-SF3-RE-A26.git


## Requis principaux (40 pts)
- Toutes les images nécessaires sont dans le répertoire ``images``
- Implémenter une classe ``AtelierFormes`` dans le module ``atelier_formes.py``
- La fenêtre de l'application doit s'appeler ``Reprise 2026``
- La fenêtre doit utiliser l'icône ``graphiques.png``
- Ajouter un menu ``Fichier``
  - Ajouter un item au menu ``Importer`` qui utilise l'icône ``dossier.png``
    - Doit ouvrir une fenêtre permettant d'ouvrir un fichier ``.json``
      - Le répertoire par défaut doit être ``data``
      - Cette fenêtre doit s'appeler ``Importer des formes``
      - Voir la section ``Import des formes`` plus bas pour l'import des QGraphicsItem
      - L'annulation de la sélection ne doit pas causer d'erreur
  - Ajouter un item ``Nouvelle scène`` utilisant l'icône ``effacer.png`` et le raccourci clavier ``Ctrl+N``
    - Doit retirer tous les items de la scène
    - Doit afficher le message temporaire ``Nouvelle scène créée`` pendant 4 secondes dans la barre de statut
    - Doit remettre le message permanent à ``Aucune forme importée``
  - Ajouter un séparateur
  - Ajouter un item ``Quitter`` utilisant le raccourci clavier ``Ctrl+Q``
- Ajouter un menu ``Aide``
  - Ajouter un item ``À propos`` utilisant l'icône ``apropos.png``
    - Ceci doit ouvrir une fenêtre modale du type "QMessageBox about"
      - Cette fenêtre doit afficher votre nom et la session (``Automne 2026 - Reprise``) sur la ligne suivante
- Ajouter une barre d'outils avec les boutons pour ``Importer``, ``Nouvelle scène`` et ``À propos``
- Ajouter un widget permettant d'afficher des QGraphics
  - Doit être de grandeur 800 x 450
  - Doit utiliser un fond bleu pâle (``lightblue``)
- Sur une ligne plus bas de la disposition
  - Ajouter un ``QComboBox`` contenant les items ``Image`` et ``Ligne``
  - Ajouter sur la même ligne un bouton ``Dessiner``
    - Cliquer sur le bouton permettra d'ajouter l'item sélectionné dans la liste
      - Si ``Image`` est sélectionné
        - Ajouter l'image ``robot.png`` à la scène
          - Coordonnées (340, 150)
          - Grandeur (120, 100)
      - Si ``Ligne`` est sélectionné
        - Ajouter une ligne **verte** à la scène
          - Du point (50, 420) au point (750, 420)
          - Épaisseur du trait de 5
- Sur une autre ligne dans la disposition
  - Ajouter un QLineEdit de largeur maximum de 300 avec le texte indicatif (*placeholder*) ``Titre de la scène``
  - Ajouter un QLabel avec un texte vide
  - Connecter directement le signal ``textChanged`` au QLabel
- Ajouter une barre de statut
  - Doit avoir un message normal ``En attente``
  - Un emplacement pour un message permanent avec le texte ``Aucune forme importée``


## Import des formes (10 pts)
- Il y a un fichier ``formes.json`` dans le répertoire ``data``
- Lors de l'ouverture du fichier
  - Ajouter à la scène **tous** les items contenus dans le fichier
    - Seulement les deux types présents dans le fichier sont possibles
    - Une ellipse contient les valeurs pour
      - coordonnées sur la scène
      - dimensions (grandeurs)
      - couleur RGB de remplissage
    - Un texte contient les valeurs pour
      - contenu du texte
      - coordonnées sur la scène
      - taille de la police (en points)
      - couleur RGB du texte
- Une fois les items ajoutés à la scène
  - Afficher le message temporaire ``Formes importées`` pendant 5 secondes dans la barre de statut
  - Changer le message permanent de la barre de statut pour le chemin du fichier chargé


## Barème et correction

### Répartition des requis principaux (40 pts)

| Élément                                                                                            | Points |
|----------------------------------------------------------------------------------------------------|:------:|
| Classe ``AtelierFormes`` dans ``atelier_formes.py``, titre ``Reprise 2026`` et icône de la fenêtre |   2    |
| Menu ``Fichier`` : item ``Importer`` avec son icône                                                |   2    |
| Fenêtre d'ouverture : titre, répertoire ``data`` et filtre ``.json``                               |   3    |
| Annulation de la sélection sans erreur                                                             |   2    |
| Item ``Nouvelle scène`` : icône, raccourci, scène vidée, message temporaire et permanent           |   4    |
| Séparateur et item ``Quitter`` avec ``Ctrl+Q``                                                     |   2    |
| Menu ``Aide`` : item ``À propos`` avec son icône et ``QMessageBox`` about (nom et session)         |   3    |
| Barre d'outils avec ``Importer``, ``Nouvelle scène`` et ``À propos``                               |   2    |
| Vue graphique de 800 x 450 avec fond bleu pâle                                                     |   4    |
| ``QComboBox`` (``Image``, ``Ligne``) et bouton ``Dessiner`` sur la même ligne                      |   2    |
| Ajout de l'image : fichier, coordonnées et grandeur                                                |   3    |
| Ajout de la ligne : points de départ et d'arrivée, couleur verte et épaisseur                      |   3    |
| ``QLineEdit`` (largeur max. 300, texte indicatif), ``QLabel`` vide et connexion de ``textChanged`` |   4    |
| Barre de statut : message normal ``En attente`` et message permanent ``Aucune forme importée``     |   4    |
| **Total**                                                                                          | **40** |

### Qualité du code
- Vous devez respecter les PEP-008
  - Si vous avez des problèmes avec l'apparition des *weak warnings*, me le signifier durant l'examen
- Vous êtes jugés sur la beauté du code
  - nom des variables, méthodes, etc
  - commentaires
  - structure du code