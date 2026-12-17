# Spécifications et tests unitaires

## Méthode add_players_to_brackets() - Antoine URGER

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L156)

```
...
```

### Tests unitaires
* [Fichier test](...)

| valeur de départ | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| Aucun | Les joueurs on été ajouter à leur tableau | Aucune |


## Méthode get_next_match() - Antoine URGER

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/bracket.py#L27)

```
...
```

### Tests unitaires
* [Fichier test](...)

| current phase | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| POOL | les match non jouer les plus important de la poules en cours | le match d'une poule |
| Tournoi | Le premier match non-jouer du tableau | un match du tableau |


## Méthode create_pools() - Antoine URGER

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/bracket.py#L38)

```
...
```

### Tests unitaires
* [Fichier test](...)

| valeur de départ | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| Aucun | Les joueurs sont répartis dans les poules en serpentin | Aucune |


## Méthode add_player() - Nathan GOSIAU

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/pool.py#L24)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Valeur de départ | Données d'entrée | Valeur de retour / état final |
| :--- | :--- | :--- |
| Poule vide | Un joueur valide | Aucune ; le joueur est ajouté à la fin de `players` |
| Un joueur déjà présent | Un deuxième joueur valide | Aucune ; le deuxième joueur est ajouté à la fin de `players` |
| Liste de joueurs existante | Un joueur déjà présent dans la poule | Aucune ; le joueur est ajouté une nouvelle fois, sans contrôle de doublon |


## Méthode left_matches() - Nathan GOSIAU

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/pool.py#L42)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Matchs de la poule | Valeur de retour |
| :--- | :--- |
| Aucun match | `""` |
| Un match avec le score `[0, 0]` | `"  - Prénom1 Nom1 vs Prénom2 Nom2 \n"` |
| Plusieurs matchs avec le score `[0, 0]` | Une chaîne contenant chaque match restant, un par ligne |
| Matchs dont le score est différent de `[0, 0]` | `""` pour ces matchs ; ils ne sont pas affichés |
| Matchs joués et non joués | Uniquement les matchs dont le score vaut `[0, 0]` |


## Méthode create_matches() - Nathan GOSIAU

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/pool.py#L34)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Nombre de joueurs dans la poule | Valeur de départ | Valeur de retour / état final |
| :--- | :--- | :--- |
| 0 joueur | Aucun match | Aucune ; aucun match n'est créé |
| 1 joueur | Aucun match | Aucune ; aucun match n'est créé |
| 2 joueurs | Aucun match | Aucune ; un match `poule_<id>_match_1` est créé |
| 3 joueurs | Aucun match | Aucune ; trois matchs sont créés : `match_1`, `match_2` et `match_3` |
| `n` joueurs | Aucun match | Aucune ; `n × (n - 1) / 2` matchs de type `MatchType.POOL` sont ajoutés |


## Méthode get_brackets() - Jennifer THIERY

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/player.py#L104)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Classement | Option 2 tableaux | Valeur de retour |
| :--- | :--- | :--- |
| NC (Débutant) | `False` | `[BracketType.BEGINNER]` |
| E4 (Débutant) | `True` | `[BracketType.BEGINNER, BracketType.INTERMEDIATE]` |
| D4 (Intermediate) | `False` | `[BracketType.INTERMEDIATE]` |
| B1 (Expert) | `True` | `[BracketType.EXPERT]` |


## Méthode add_player_to_tournament() - Jennifer THIERY

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L72)

```
...
```

### Tests unitaires
* [Fichier test](...)

Données du joueur | Valeur de retour |
| :--- | :--- |
Tous les champs (non vide) | Aucune (ajoute un joueur dans la liste) |


## Méthode licence_exists() - Jennifer THIERY

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L53)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Numéro de licence recherché | Liste des joueurs | Valeur de retour |
| :--- | :--- | :--- |
| `"12345678"` | Contient un joueur avec ce numéro | `True` |
| `"14785236"` | Ne contient aucun joueur avec ce numéro | `False` |


## Méthode edit_player() - Charles LECLERCQ

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L95)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Données du joueur | Valeur de retour |
| :--- | :--- |
| Tous les champs (non vide) | Aucune (envoie du joueur après modification dans la fonction add_player) |


## Méthode delete_player() - Charles LECLERCQ

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L139)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Licence du joueur | Valeur de retour |
| :--- | :--- |
| `"12345678"` | Aucune (Enlève le joueur la liste et du JSON) |


## Méthode player_pointer() - Charles LECLERCQ

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L63)

```
...
```

### Tests unitaires
* [Fichier test](...)

| Licence du joueur | Valeur de retour |
| :--- | :--- |
| `"12345678`" | Retourne l'objet joueur avec la licence `"12345678"` |