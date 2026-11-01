# Diagrammes de séquence

* **Historique de version :**
  * v1 : 28/10/2026 - Version initiale et ajout diagramme de séquence de F-04
  * v2 : 30/10/2026 - Ajout diagrammes de séquence de F-01 et F-03

## F-01 Ajouter des participants manuellement dans le logiciel - *Jennifer THIERY*
![Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-01.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-01.drawio.svg)*

Ce diagramme montre comment le responsable peut ajouter un nouveau participant dans le logiciel. 

**Déroulement** : <br>
L'utilisateur, M. Delvaux, encode le numéro de licence du nouveau joueur. Le logiciel vérifie d'abord si la licence comporte bien 8 chiffres, ensuite il regardera si ce numéro existe ou non dans la liste des participants (`licence_exists(licence_number)`). Si elle existe déjà, un message d'erreur s'affiche et l'utilisateur a la possibilité de réintroduire une valeur ou d'annuler l'ajout du nouveau participant. Et si la licence n'existe pas encore dans le système, l'utilisateur pourra ensuite renseigner les autres informations du joueur (nom, prénom, etc.). 

Après chaque saisie d'information par l'utilisateur, une vérification sera faite pour vérifier que l'information contient bien une valeur (non vide). Si la valeur est vide, un message s'affiche et l'utilisateur est invité à réintroduire l'information.

Une fois toutes les informations saisies, un nouveau `Player` sera créé. Avant l'ajout définitif du joueur dans le système, une confirmation sera demandée. Si l'utilisateur ne valide pas, la création du joueur est annulée. Dans le cas contraire, le joueur est ajouté et la liste de tous les participants est affichée.


## F-02 Gérer la liste des participants - *Charles LECLERCQ*
![Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-02.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-02.drawio.svg)*

Ce diagramme montre comment le responsable peut modifier ou suprimmer un joueur.

**Déroulement** : <br>
L'utilisateur, M. Delvaux, encode le numéro de licence du joueur dont il aimerait soit modifier les informations soit supprimer du tournoi. Le programme ensuite vérifie si le numéro de licence encodé est bien sous le format de 8 chiffres et ensuite vérifie s'il existe bien dans la liste des joueurs. Si le format n'est pas respecté, un message d'erreur est envoyé. De même si le numéro de licence n'est pas présent dans la liste.

Si les 2 conditions précédentes sont respectées, le programme va chercher les informations du joueur ayant la licence demandé. Il va ensuite les affichées de manière à ce que l'utilisateur puissent facilement les modifier. Après avoir fait les modifications voulue, l'utilisateur envoye les données qui sont ensuite vérifier par le programme. Le programme va d'abord regarder si les champs sont vides et s'il ne respecte pas le format demandé, dans le cas suivant il renvoie un message d'erreur avec l'explication. L'utilisateur devra donc introduire les données manquantes. Après, le programme va regarder si le numéro de licence a été modifié et dans le cas suivant, va vérifier si ce numéro de licence n'est pas déjà présent dans la liste des joueurs. Si présent, un message d'erreur est envoyé avec une explication et l'utilisateur est ammené à entrer un autre numéro de licence. Si toutes les conditions sont respectées, le programme va enregistrer les modifications apportées au joueur.

Dans le cas où l'utilisateur aimerait supprimer un joueur, il devrait choisir l'option de suppression dans le menu de modification du joueur. Le programme ensuite vérifie si le tournoi n'est pas en cours, dans le cas suivant il affiche une erreur avec un message d'explication. Si le tournoi n'a pas commencé, alors le programme demande si l'utilisteur est sûr de supprimer le joueur choisi. Si l'utilisateur choisi non (choix par défaut), le programme ne continue pas la suppression. Si l'utilisateur confirme qu'il veut bien supprimer le joueur, alors le programme s'execute à la tâche.


## F-03 - Répartir les joueurs dans les différentes poules selon leurs niveaux - *Antoine URGER*
![Diagramme de Séquence F-04](images/diagrammes/Diagramme_Sequence_F-03.drawio.svg)<br>
*[Télécharger le Diagramme de Séquence](images/diagrammes/Diagramme_Sequence_F-03.drawio.svg)

**Déroulement** : <br>
L'utilisateur, M. Delvaux, demande la création des poules. Le logiciel va récupérer le tournoi en cours et va pour chaque tableau générer les poules puis les afficher pour l'utilisateur. À condition que chaque tableaua ai au moins 6 participants.

Si cette condition est respectée, alors les poules auront été générées.

Dans le où un tableau est composé de moins de 6 joueurs, il sera fusionner avec le tableau voisin.

## F-04 - F-04 Gestion des scores dans chaque poule - *Nathan GOSIAU*

![Diagramme de Séquence F-04](images/diagrammes/Diagramme_Sequence_F-04.drawio.svg)<br>
*[Télécharger le Diagramme de Séquence](images/diagrammes/Diagramme_Sequence_F-04.drawio.svg)*

Ce diagramme montre comment le responsable enregistre le résultat d’un match en suivant le scénario de F-04 ou celui ci n'a pas de gagnant.

Dans ce cas, si le score ne donne pas de gagnant, le responsable va indiqué lui même qui est le gagnant. ceci est represnenter dans la boite alt.

Le responsable dois confirmer avant l'enregistrement, car le resultat est définitif et non modifiable. Le classement est mis à jour après sauvegarde réussie.
