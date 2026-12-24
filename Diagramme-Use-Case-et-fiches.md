# Diagramme Use Case

![Diagramme Use Case](images/diagrammes/diagramme-use-case.drawio.svg)<br>
*[Télécharger le Diagramme Use Case](images/diagrammes/diagramme-use-case.drawio.svg)*

* **Historique de version :**
  * v1 : 28/10/2026 - Version initiale
  * v2 : 24/12/2026 - Version Noël


# Fiches Use Case
* [F-01 Ajouter des participants manuellement dans le logiciel](#f-01-ajouter-des-participants-manuellement-dans-le-logiciel---jennifer-thiery)
* [F-02 Gérer la liste des participants](#f-02-gérer-la-liste-des-participants---charles-leclercq)
* [F-03 Répartir les joueurs dans les différentes poules selon leurs niveaux](#f-03-répartir-les-joueurs-dans-les-différentes-poules-selon-leurs-niveaux---antoine-urger)
* [F-04 Gestion des scores dans chaque poule](#f-04-gestion-des-scores-dans-chaque-poule---nathan-gosiau)
* F-05 à F-10 Non développés


## F-01 Ajouter des participants manuellement dans le logiciel - *Jennifer THIERY*

**Historique de version :**
* v1 : 28/10/2026 - Version initiale F-01

### Résumé
L'utilisateur peut ajouter un participant en introduisant ses informations (nom, prénom, numéro de licence etc.).

### Acteurs
* **Acteur principal** : M. Delvaux 
* **Acteurs secondaires** : Aucun

### Préconditions
* Aucun

### Postconditions
* **En cas de succès** : Le nouveau joueur est ajouté à la liste des participants.
* **En cas d'échec** : Aucune modification n'est faite à la liste des participants et un message d'erreur s'affiche.

### Scénario nominal
1. L'utilisateur encode le numéro de licence du participant.
2. Le logiciel vérifie le format (8 chiffres) et si la licence n'est pas déjà présente dans la liste.
3. L'utilisateur encode les autres informations du participant: nom, prénom, date de naissance (format est vérifié), club, classement, email, numéro de téléphone et si un deuxième tableau veut être joué.
4. Le logiciel vérifie que toutes les informations sont complétés et valide. Si elles le sont, le bouton pour enregistrer le nouveau joueur est activé et l'utilisateur clique dessus.
5. Le logiciel enregistre les informations et ajoute le nouveau joueur dans la liste des participants.
6. Le logiciel quitte le formulaire et retourne à la page avec la liste de tous les participants.

### Scénarios alternatifs
* **2.a. Numéro de licence existant** : si le numéro de licence est déjà dans la liste ou le format n'est pas valide, un message d'erreur s'affiche.
* **4.a. Information manquante ou invalide** : si une des informations du participant est vide ou invalide, l'ajout n'est pas possible et l'utilisateur devra réintroduire l'information invalide (indiquée avec un message d'erreur).

### Traçabilité
* **Exigences couvertes** : EF-01.1 à EF-01.3
* **Données impliquées** : D-01 Participant


## F-02 Gérer la liste des participants - *Charles LECLERCQ*

**Historique de version :**
* v1 : 28/10/2026 - Version initiale F-02

### Résumé
Après avoir ajouté des participants, l'utilisateur peut ensuite modifier ou supprimer des participants.

### Acteurs
* **Acteur principal** : M. Delvaux
* **Acteurs secondaire** : Aucun

### Préconditions
Avoir la liste des participants.

### Postconditions
* **En cas de succès** : Le joueur est correctement modifié ou supprimé.
* **En cas d'échec** : Aucune modification n'est apportée à la liste des participants et un message d'erreur s'affiche.

### Scénario nominal
1. L'utilisateur sélectionne un joueur.
2. Le logiciel vérifie si le joueur existe.
3. L'utilisateur modifie les information lié au joueur ou supprime le joueur.
4. Le logiciel vérifie si les modifications sont possibles ou si la suppression de joueur est toujours possible.
5. Le logiciel enregistre les modifications.

### Scénarios alternatifs
* **2.a Le joueur n'existe pas** : si le joueur n'existe pas, un message d'erreur est affiché.
* **4.a La modification n'est pas possible** : si la license existe déjà, un message d'erreur est affiché et la modification n'est pas faite.
* **4.b La suppression n'est plus disponible** : si le tournoi a commencé et qu'une demande de suppression est demandé, le programme renvoie un message d'erreur et la suppression n'est pas effectué.

### Traçabilité
* **Exigences couvertes** : EF-2.1 à EF-2.3 
* **Données impliquées** : D-01 Participant


## F-03 Répartir les joueurs dans les différentes poules selon leurs niveaux - *Antoine Urger*

**Historique de version :**
* v1 : 28/10/2026 - Version initiale F-03
* v2 : 24/12/2026 - Version Noël F-03

### Résumé
Le logiciel crée des poules de 3 ou 4 joueurs pour chaque tableaux du tournoi.

### Acteurs
* **Acteur principal** : M. Delvaux
* **Acteurs secondaire** : Aucun

### Préconditions
 Aucune.

### Postconditions
* **En cas de succès** : Des poules sont créées.
* **En cas d'échec** : Aucune poule n'est créée.

### Scénario nominal
1. L'utilisateur demande la création des poules.
2. Le logiciel récupere les joueurs d'un tableau.
3. Le logiciel répartit les joueurs dans des poules selon leur niveau en serpentin. (RM-07)
4. Le logiciel affiches les poules pour l'utilisateur.

### Scénarios alternatifs
* **2.a. Nombre insuffisant de joueurs** : s'il n'y a pas assez de joueurs dans un tableau, le tableau sera fusionné avec un tableau voisin.

### Traçabilité
* **Exigences couvertes** : EF-03.1 à EF-03.4
* **Règles métier appliquées** : RM-01, RM-05 à RM-08
* **Données impliquées** : D-02 Tableau, D-05 Poule


## F-04 Gestion des scores dans chaque poule - *Nathan Gosiau*

**Historique de version :**
* v1 : 28/10/2026 - Version initiale F-04

### Résumé
Le responsable encode le résultat d'un match d'une des poules et le logiciel sauvegarde ce score. Le classement de la poule sera ensuite automatiquement mis à jour par le logiciel.

### Acteurs
* **Acteur principal** : M. Delvaux 
* **Acteurs secondaires** : Membres du comité

### Préconditions
* Les deux participants sont dans la même poule
* Le score qui sera encodée est le score final du match
* Il faut les scores et un gagnant

### Postconditions
* **En cas de succès** : Le score et le gagnant sont enregistrés.
* **En cas d'échec** : Le résultat n'est pas enregistré et un message d'erreur s'affiche.
 
### Scénario nominal
1. L'utilisateur selectionne le match.
2. Le logiciel vérifie que le match n'a pas déjà été joué.
3. L'utilisateur entre le score du match.
4. Le logiciel demande si on est sur que le score est bon car il n'est pas modifiable.
5. Le logiciel enregistre les scores et détermine le vaiqueur.
6. Le logiciel confirme que le score a bien été enregistré.

### Scénarios alternatifs
* **2.a. Match déjà joué** : si le match a déjà été jouer, aucune modification ne sera possible et un message explicatif s'affiche.

A2 - le score ne détermine pas le gagnant (partie 2)
1. le logiciel deamnde qui a gagner le tirage au sort 
2. le logiciel enregistre le score et ajoute le gagnant entrer par le responsable

* **4.a. Mauvais encodage des scores** : si l'encodage des scores est mauvais, l'enregistrement sera refusé et un nouvel encodage sera demandé.


### Traçabilité
* **Exigences couvertes** : EF-04.1 à EF-03.3
* **Règles métier appliquées** : RM-11, RM-12, RM-14
* **Données impliquées** : D-01 Participant, D-02 Tableau, D-03 Match