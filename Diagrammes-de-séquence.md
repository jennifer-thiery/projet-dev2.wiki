# Diagrammes de séquence

* **Historique de version :**
  * v1 : 28/10/2026 - Version initiale et ajout diagramme de séquence de F-04
  * v2 : 30/10/2026 - Ajout diagrammes de séquence de F-01 et F-03
* **Usage de l'IA :** Aucune.

## F-01 Ajouter des participants manuellement dans le logiciel - *Jennifer THIERY*
![Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-01.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-01.drawio.svg)*

Ce diagramme montre comment le responsable peut ajouter un nouveau participant dans le logiciel.

**Déroulement** : <br>
L'utilisateur, M. Delvaux, encode le numéro de licence du nouveau joueur. Le logiciel vérifie d'abord si la licence comporte bien 8 chiffres, ensuite il regarde si ce numéro existe déjà dans la liste des participants. S'il existe déjà, un message d'erreur s'affiche et l'utilisateur doit réintroduire la licence du nouveau participant. Si la licence n'existe pas encore dans le logiciel, l'utilisateur continue de renseigner les autres informations du joueur (nom, prénom, etc.).

Après chaque saisie d'information par l'utilisateur, une vérification est faite pour vérifier que l'information contient bien une valeur et qu'elle est valide. Si la valeur est invalide (la règle dépend de l'information), un message d'erreur s'affiche et l'utilisateur est invité à réintroduire l'information.

Une fois toutes les informations saisies et valides, le bouton Enregistrer s'active et l'utilisateur peut cliquer dessus pour créer un nouveau `Player`. Ce `Player` est ajouté à la liste des participants, la page du formulaire est quittée et la liste des participants mise à jour est affichée.


## F-02 Gérer la liste des participants - *Charles LECLERCQ*
![Diagramme de séquence F-02](images/diagrammes/diagramme-sequence-f-02.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-02](images/diagrammes/diagramme-sequence-f-02.drawio.svg)*

Ce diagramme montre comment le responsable peut modifier ou supprimer un joueur.

**Déroulement** : <br>
L'utilisateur, M. Delvaux, encode le numéro de licence du joueur dont il aimerait soit modifier les informations soit supprimer du tournoi. Le programme ensuite vérifie si le numéro de licence encodé est bien sous le format de 8 chiffres et ensuite vérifie s'il existe bien dans la liste des joueurs. Si le format n'est pas respecté, un message d'erreur est envoyé. De même si le numéro de licence n'est pas présent dans la liste.

Si les 2 conditions précédentes sont respectées, le programme va chercher les informations du joueur ayant la licence demandée. Il va ensuite les afficher de manière à ce que l'utilisateur puisse facilement les modifier. Après avoir fait les modifications voulues, l'utilisateur envoie les données qui sont ensuite vérifiées par le programme. Le programme va d'abord regarder si les champs sont vides et s'ils ne respectent pas le format demandé, dans le cas suivant il renvoie un message d'erreur avec l'explication. L'utilisateur devra donc introduire les données manquantes. Après, le programme va regarder si le numéro de licence a été modifié et dans le cas suivant, va vérifier si ce numéro de licence n'est pas déjà présent dans la liste des joueurs. Si présent, un message d'erreur est envoyé avec une explication et l'utilisateur est amené à entrer un autre numéro de licence. Si toutes les conditions sont respectées, le programme va enregistrer les modifications apportées au joueur.

Dans le cas où l'utilisateur aimerait supprimer un joueur, il devrait choisir l'option de suppression dans le menu de modification du joueur. Le programme ensuite vérifie si le tournoi n'est pas en cours, dans le cas suivant il affiche une erreur avec un message d'explication. Si le tournoi n'a pas commencé, alors le programme demande si l'utilisateur est sûr de supprimer le joueur choisi. Si l'utilisateur choisit non (choix par défaut), le programme ne continue pas la suppression. Si l'utilisateur confirme qu'il veut bien supprimer le joueur, alors le programme s'execute à la tâche.


## F-03 - Répartir les joueurs dans les différentes poules selon leurs niveaux - *Antoine URGER*
![Diagramme de séquence F-03](images/diagrammes/Diagramme_Sequence_F-03.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-03](images/diagrammes/Diagramme_Sequence_F-03.drawio.svg)*

**Déroulement** : <br>
L'utilisateur, M. Delvaux, demande la création des poules. Le logiciel va récupérer le tournoi en cours et va pour chaque tableau générer les poules puis les afficher pour l'utilisateur. À condition que chaque tableau ait au moins 6 participants (RM-05).

Si cette condition est respectée, alors les poules auront été générées.

Dans le cas où un tableau est composé de moins de 6 joueurs, il sera fusionné avec le tableau voisin.

## F-04 - F-04 Gestion des scores dans chaque poule - *Nathan GOSIAU*

![Diagramme de séquence F-04](images/diagrammes/Diagramme_Sequence_F-04.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-04](images/diagrammes/Diagramme_Sequence_F-04.drawio.svg)*

Ce diagramme montre comment le responsable enregistre le résultat d’un match en suivant le scénario de F-04 ou celui ci n'a pas de gagnant.

Dans ce cas, si le score ne donne pas de gagnant, le responsable va indiquer lui-même qui est le gagnant. Ceci est représenté dans la boîte alt.

Le responsable doit confirmer avant l'enregistrement, car le résultat est définitif et non modifiable. Le classement est mis à jour après sauvegarde réussie.
