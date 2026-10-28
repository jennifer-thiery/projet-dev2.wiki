# Diagramme Use Case

![Diagramme Use Case](images/diagrammes/diagramme-use-case.drawio.svg)<br>
*[Télécharger le Diagramme Use Case](images/diagrammes/diagramme-use-case.drawio.svg)*

* **Historique de version :**
  * v1 : .../.../2026 - Version initiale


# Fiches Use Case
* [F-01 Ajouter des participants manuellement dans le logiciel](#f-01-ajouter-des-participants-manuellement-dans-le-logiciel)
* [F-02 Gérer la liste des participants](#f-02-gérer-la-liste-des-participants)
* [F-03 Répartir les joueurs dans les différentes poules selon leurs niveaux](#f-03-répartir-les-joueurs-dans-les-différentes-poules-selon-leurs-niveaux)
* [F-04 Gestion des scores dans chaque poule](#f-04-gestion-des-scores-dans-chaque-poule)
* [F-05 Ajout des gagnants de chaque poule dans l'arbre du tournoi](#f-05-ajout-des-gagnants-de-chaque-poule-dans-larbre-du-tournoi)
* [F-06 Enregistrement des scores de chaque match pour la fédération](#f-06-enregistrement-des-scores-de-chaque-match-pour-la-fédération)
* [F-07 Gérer l'avancement des matchs dans le tableau](#f-07-gérer-lavancement-des-matchs-dans-le-tableau)
* [F-08 Automatiser la répartition des tables selon leurs disponibilités](#f-08-automatiser-la-répartition-des-tables-selon-leurs-disponibilités)
* [F-09 Afficher la liste des prochains matchs](#f-09-afficher-la-liste-des-prochains-matchs)


## F-01 Ajouter des participants manuellement dans le logiciel - *Jennifer THIERY*

**Historique de version :**
* v1 : 28/10/2026 - Version initiale F-01

### Résumé
L'utilisateur peut ajouter un participant en introduisant ses informations (nom, prénom, numéro de licence etc.).

### Acteurs
* **Acteur principal** : Utilisateur
* **Acteurs secondaires** : Aucun

### Préconditions
* Aucun

### Postconditions
* **En cas de succès** : Le nouveau joueur est ajouté à la liste des participants.
* **En cas d'échec** : Aucune modification n'est faite à la liste des participants.

### Scénario nominal
1. L'utilisateur encode le numéro de licence du participant.
2. Le logiciel vérifie le numéro de licence n'est pas déjà présent dans la liste.
3. L'utilisateur encode les autres informations du participant.
4. Le logiciel vérifie que toutes les informations sont complétés.
5. Le logiciel enregistre les informations et ajoute le nouveau joueur dans la liste des participants.
6. Le logiciel affiche la liste de tous les participants.

### Scénarios alternatifs
* **2.a. Numéro de licence existant** : si le numéro de licence est déjà dans la liste, l'ajout est refusé avec un message d'erreur explicatif.
* **4.a. Information manquante** : si une des informations du participant est vide, l'ajout est refusé avec un message d'erreur explicatif.

### Traçabilité
* **Exigences couvertes** : EF-01.1 à EF-01.3
* **Données impliquées** : D-01 Participant


## F-02 Gérer la liste des participants

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-02

### Résumé
Après avoir ajouter des participants, l'utilisateur peut ensuite modifier ou supprimer des participants.

### Acteurs
* **Acteur principal** : M. Delvaux
* **Acteurs secondaire** : Aucun
### Préconditions
Avoir la liste des participants.

### Postconditions
* **En cas de succès** : le joueur est correctement modifié ou supprimé.
* **En cas d'echec** : aucune modification n'est apportée et un message d'erreur s'affiche.

### Scénario nominal
1. L'utilisateur sélectionne un joueur.
2. Le logiciel vérifie si le joueur existe.
3. L'utilisateur modifie des infos du joueur.
4. Le logiciel vérifie si les modifications sont possibles.
5. Le logiciel effectue et enregistre les modifications.

### Scénarios alternatifs
**2.a Le joueur n'existe pas** : si le joueur n'existe pas, un message d'erreur est affiché.
**4.a La modification n'est pas possible** : si la license existe déjà, un message d'erreur est affiché et la modification n'est pas faites.


### Traçabilité
* **Exigences couvertes** : EF-2.1 à EF-2.3 
*  **Données impliquées** : D-01 Particpant


## F-03 Répartir les joueurs dans les différentes poules selon leurs niveaux - *Antoine Urger*

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-03

### Résumé
Crée des poules de 3 ou 4 joueurs.

### Acteurs
M.durant

### Préconditions
Au moins 3 joueurs doivent etre présent dans le tableau de la poules.

### Postconditions
Des poules auront été créé. 

### Scénario nominal
1. l'utilisateur demande la création des poules.
2. Les joueurs sont répartis dans des poules par groupes de 4 ou 3.
3. les poules sont créés.


### Scénarios alternatifs
2b. Il n'y a pas assez de joueurs. (crash total de l'aplication)

### Traçabilité
* ** Exigences couvertes ** : EF-03.1 à EF-03.4
* ** Règles métier appliquées ** : RM-01, RM-05, RM-06 et RM-07
* ** Données impliquées ** : D-02, D-05




## F-04 Gestion des scores dans chaque poule - *Nathan Gosiau*

**Historique de version :**
* v1 : 28/10/2026 - Version initiale F-04

### Résumé
Le responsable encode le resultat d'un match d'une des poule. et le logiciel va sauvegarder le score pour mettre a jour le clasement de la poule.

### Acteurs
- M. Delvaux
- Un membre du comité

### Préconditions
- Les 2 participants sont dans la même poule
- le score est le score final du match
- il faut les scores et un gagnant

### Postconditions
* Si le l'encodage est bon :
- le score et le gagnant sont enregistrer

* Si le l'encodage n'est pas bon :
- le resultat n'est pas enregistrer
 
### Scénario nominal
1. le responsable selectionne le match 
2. l'utilisateur entre le score du match
3. le logiciel verifie que le match n'a pas déjà été jouer
4. le logiciel demande si on est sur que le score est bon car il n'est plus modifiable
5. le logiciel enregistre les scores et détermine le vaiqueur
6. le logiciel confirme que le score a bien été enregistrer

### Scénarios alternatifs
A1 - l'encodeage des scores est mauvais (étapes 2)
1. le logiciel refuse de sauvegarder 
2. le logiciel demande de réentrer les valeurs

A2 - le score ne détermine pas le gagnant (partie 2)
1. le logiciel deamnde qui a gagner le tirage au sort 
2. le logiciel enregistre le score et ajoute le gagnant entrer par le responsable
 
A3 - le match a déjà été jouer (partie 3)
1. 1. le logiciel refuse de sauvegarder 
2. le logiciel annonce que se match a déjà été jouer 

### Traçabilité
- *EF-04.1* : encodage des scores, enregistrement et actualisation du classement.
- *EF-04.2* : classement selon le nombre de victoires.
- *EF-04.3* : application des règles de départage.
- *RM-10*   : impossibilité de modifier un score enregistré.
- *RM-12*   : conservation des scores set par set nécessaires à l’export fédéral, traité dans F-06.
- *Données impliquées* : D-01 Participant, D-02 Tableau et D-03 Match

EF-04.2 : classement selon le nombre de victoires.

EF-04.3 : application des règles de départage.

RM-10 : impossibilité de modifier un score enregistré.


## F-05 Ajout des gagnants de chaque poule dans l'arbre du tournoi

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-05

### Résumé
...

### Acteurs
...

### Préconditions
...

### Postconditions
...

### Scénario nominal
...

### Scénarios alternatifs
...

### Traçabilité
...


## F-06 Enregistrement des scores de chaque match pour la fédération

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-06

### Résumé
...

### Acteurs
...

### Préconditions
...

### Postconditions
...

### Scénario nominal
...

### Scénarios alternatifs
...

### Traçabilité
...


## F-07 Gérer l'avancement des matchs dans le tableau

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-07

### Résumé
...

### Acteurs
...

### Préconditions
...

### Postconditions
...

### Scénario nominal
...

### Scénarios alternatifs
...

### Traçabilité
...


## F-08 Automatiser la répartition des tables selon leurs disponibilités

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-08

### Résumé
...

### Acteurs
...

### Préconditions
...

### Postconditions
...

### Scénario nominal
...

### Scénarios alternatifs
...

### Traçabilité
...


## F-09 Afficher la liste des prochains matchs

**Historique de version :**
* v1 : .../.../2026 - Version initiale F-09

### Résumé
...

### Acteurs
...

### Préconditions
...

### Postconditions
...

### Scénario nominal
...

### Scénarios alternatifs
...

### Traçabilité
...