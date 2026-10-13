# Cahier des charges - Application de gestion de tournoi de tennis de table (M. Delvaux)

## Informations générales
* **Auteurs du document :** Nathan Gosiau, Charles Leclercq, Jennifer Thiery, Antoine Urger
* **Historique de version :**
  * v1 : 05/10/2026 - Version initiale

## Convention d’identification

| Élément | Format | Exemple |
| :--- | :--- | :--- |
| Règle métier | RM-xx | RM-01 |
| Donnée | D-xx | D-02 |
| Fonctionnalité | F-xx | F-03 |
| Exigence fonctionnelle | EF-xx.y (avec xx, le numéro de la fonctionnalité associée) | EF-03.1 |
| Exigence non-fonctionnelle | ENF-xx | ENF-04 |

## Contexte
### Présentation du client
Marc Delvaux. Président bénévole du TTC Les Raquettes du Bois, à Ottignies.

### Présentation du projet
Outil permetant de gérer l'Open de la Saint-Nicolas.

### Objectif du client
…

## Description générale
### Vue d’ensemble du produit
…

### Profils utilisateur
Ce produit est destiné à 3 utilisateurs : M. Delvaux, commanditaire du projet, et 2 membres du commité. M. Delvaux est responsable du tournoi et désire remplacer les excel avec un outils plus fiable. Les membres du commité vont aider pendant le déroulement du tournoi. M. Delvaux désire que l'outils puisse l'aider depuis l'encodage des inscriptions jusque pendant le déroulement du tournoi. Il veux le controle sur tout.

### Périmètre
…

### Règles métier
**RM-01** : Les participants doivent etre réparti en fonction de leurs classement fédéral.

**RM-02** : Il est préferable de ne pas avoir deux joueurs d'un meme club dans une meme poule.

**RM-03** : Le tournoi est séparer en 4 niveau.

**RM-04** : Un joueur peut-etre sur maximum 2 tableau.

**RM-05** : un jeune (moins de 15 ans) peut jouer dans les tableaux adultes mais les adultes ne peuvent pas faire l'inverse.

**RM-06** : un participant peut jouer dans son tableau et celui juste au dessus mais jamais celui du dessous.

**RM-07** : Un resultat n'est Officiel que si le participant possède une licence

**RM-08** : Un score ne peut pas être modifié une fois entré

**RM-09** : Les matchs doivent être envoyé à la fédération avec le numéro de license de chaque joueur, et le score set par set

### Données
* **D-01 Participant :** Un participant est défini par leur nom, prénom, leur numéro de licence, leur club,classement fédéral, email et numéro de téléphone.
  * _Volume_ : 80 à 120 participants.
  * _Conservation_ :
  * _Opérations_ :

* **D-02 Tableau :** Un tableau est un regroupement de match dans un certain niveau
  * _Volume_ : 
  * _Conservation_ :
  * _Opérations_ :

* **D-03 Match :** Un match est défini par les participants
  * _Volume_ : Bcp
  * _Conservation_ : Le temps du tournoi.
  * _Opérations_ : ajout automatique des matchs d'un tournoi.
## Exigences
### Exigences fonctionnelles
**Vue d'ensemble**
| ID | Fonctionnalité | Priorité |
| :--- | :--- | :--- |
| F-01 | Ajouter des participants dans le logiciel | Indispensable |
| F-02 | Répartir les joueurs dans les différentes poules selon leurs niveaux | Indispensable |
| F-03 | Gestion des scores dans chaques poules | Indispensable |
| F-04 | Ajout des gagnants de chaques poules dans l'arbre du tournoi | Indispensable |
| F-05 | Enregistrement des scores de chaques matches pour la fédération | Indispensable |
| F-06 | Gérer l'avancement des matches dans le tableau | Indispensable | 
| F-07 | Automatiser la répartition des tables selon leurs disponibilités | Optionnel |
| F-08 | Afficher la liste des prochains matches | Optionnel |


### Exigences non-fonctionnelles
…

## Contraintes
…

## Enveloppe budgétaire
…

## Planification et livrables
…

## Questions ouvertes

| ID | Question | À poser à … | Éléments impactés | Statut |
| :--- | :--- | :--- | :--- | :--- |
| Q-01 |  |  |  | Ouverte |
| Q-02 |  |  |  | Ouverte |
| Q-03 |  |  |  | Ouverte |