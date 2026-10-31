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


## F-02
![Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-02.drawio.svg)<br>
*[Télécharger le Diagramme de séquence F-01](images/diagrammes/diagramme-sequence-f-02.drawio.svg)*


## F-03 - Répartir les joueurs dans les différentes poules selon leurs niveaux - *Antoine URGER*
![Diagramme de Séquence F-04](images/diagrammes/Diagramme_Sequence_F-03.drawio.svg)<br>
*[Télécharger le Diagramme de Séquence](images/diagrammes/Diagramme_Sequence_F-03.drawio.svg)

Ce diagramme montre comment le responsable récupère les poules. 

## F-04 - F-04 Gestion des scores dans chaque poule - *Nathan GOSIAU*

![Diagramme de Séquence F-04](images/diagrammes/Diagramme_Sequence_F-04.drawio.svg)<br>
*[Télécharger le Diagramme de Séquence](images/diagrammes/Diagramme_Sequence_F-04.drawio.svg)*

Ce diagramme montre comment le responsable enregistre le résultat d’un match en suivant le scénario de F-04 ou celui ci n'a pas de gagnant.

Dans ce cas, si le score ne donne pas de gagnant, le responsable va indiqué lui même qui est le gagnant. ceci est represnenter dans la boite alt.

Le responsable dois confirmer avant l'enregistrement, car le resultat est définitif et non modifiable. Le classement est mis à jour après sauvegarde réussie.
