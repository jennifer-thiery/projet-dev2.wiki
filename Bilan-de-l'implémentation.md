# Bilan de l'implémentation
## Fonctionnalités réalisées
L'objectif du logiciel est de gérer un tournoi de tennis de table de A à Z. 
Toutes les fonctionnalités indispensables pour gérer ce tournoi (F-01 à F-07) ont été réalisées. L'utilisateur sera donc capable : 
* d'ajouter, de modifier ou de supprimer un joueur 
* d'afficher la liste de tous les participants
* de répartir les joueurs dans les 4 tableaux et générer ses poules
* de créer les matchs de chaque pool et introduire les scores set par set
* de placer automatiquement les gagnants de chaque pool dans l'arbre de phase finale
* d'enregistrer les scores pour la fédération quand le tournoi sera terminé

Les fonctionnalités optionnelles (F-08 à F-10) n'ont pas été implémentées : 
* répartition automatique des tables
* liste des prochains matchs
* importer des joueurs depuis un Excel

La RM-10, le cas où un joueur veut déclarer forfait durant le tournoi, n'est pas prise en charge.


## Choix techniques
### Textual
...

### NiceGUI
Puisque notre logiciel est utilisé par 3 personnes en même temps, nous avons cherché une bibliothèque qui pouvait gérer ça pour nous. Nous avons choisi NiceGUI, une bibliothèque Python qui crée une interface web. Chaque utilisateur peut ouvrir l'application dans son navigateur et se connecter au même serveur. (La version Textual, n'a pas été conçue pour être utilisée par plusieurs personnes en même temps).

### SQLite
...