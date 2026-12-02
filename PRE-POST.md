# Spécifications

## Antoine URGER

### [add_players_to_brackets(self) -> None](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L156)
| valeur de départ | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| Aucun | Les joueurs on été ajouter à leur tableau | Aucune |

### [def get_next_match(self) -> Match](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/bracket.py#L27)
| current phase | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| POOL | les match non jouer les plus important de la poules en cours | le match d'une poule |
| Tournoi | Le premier match non-jouer du tableau | un match du tableau |

### [create_pools(self) -> None](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/bracket.py#L38)
| valeur de départ | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| Aucun | Les joueurs sont répartis dans les poules en serpentin | Aucune |

## Nathan Gosiau

### [add_player(self, player)](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/pool.py#L24)

**Tableau des valeurs d'entrée / sortie :**
| Valeur de départ | Données d'entrée | Valeur de retour / état final |
| :--- | :--- | :--- |
| Poule vide | Un joueur valide | Aucune ; le joueur est ajouté à la fin de `players` |
| Un joueur déjà présent | Un deuxième joueur valide | Aucune ; le deuxième joueur est ajouté à la fin de `players` |
| Liste de joueurs existante | Un joueur déjà présent dans la poule | Aucune ; le joueur est ajouté une nouvelle fois, sans contrôle de doublon |

### [left_matches(self)](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/pool.py#L42)

**Tableau des valeurs d'entrée / sortie :**
| Matchs de la poule | Valeur de retour |
| :--- | :--- |
| Aucun match | `""` |
| Un match avec le score `[0, 0]` | `"  - Prénom1 Nom1 vs Prénom2 Nom2 \n"` |
| Plusieurs matchs avec le score `[0, 0]` | Une chaîne contenant chaque match restant, un par ligne |
| Matchs dont le score est différent de `[0, 0]` | `""` pour ces matchs ; ils ne sont pas affichés |
| Matchs joués et non joués | Uniquement les matchs dont le score vaut `[0, 0]` |

### [create_matches(self)](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/pool.py#L34)

**Tableau des valeurs d'entrée / sortie :**
| Nombre de joueurs dans la poule | Valeur de départ | Valeur de retour / état final |
| :--- | :--- | :--- |
| 0 joueur | Aucun match | Aucune ; aucun match n'est créé |
| 1 joueur | Aucun match | Aucune ; aucun match n'est créé |
| 2 joueurs | Aucun match | Aucune ; un match `poule_<id>_match_1` est créé |
| 3 joueurs | Aucun match | Aucune ; trois matchs sont créés : `match_1`, `match_2` et `match_3` |
| `n` joueurs | Aucun match | Aucune ; `n × (n - 1) / 2` matchs de type `MatchType.POOL` sont ajoutés |


## Jennifer Thiery

### [get_brackets(self) -> list](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/player.py#L104)

**Tableau des valeurs d'entrée / sortie :**
| Classement | Option 2 tableaux | Valeur de retour |
| :--- | :--- | :--- |
| NC (Débutant) | `False` | `[BracketType.BEGINNER]` |
| E4 (Débutant) | `True` | `[BracketType.BEGINNER, BracketType.INTERMEDIATE]` |
| D4 (Intermediate) | `False` | `[BracketType.INTERMEDIATE]` |
| B1 (Expert) | `True` | `[BracketType.EXPERT]` |

### [add_player_to_tournament(self, new_player: Player) -> None](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L72)

**Tableau des valeurs d'entrée / sortie :**
Données du joueur | Valeur de retour |
| :--- | :--- |
Tous les champs (non vide) | Aucune (ajoute un joueur dans la liste) |

### [licence_exists(self, licence_number: str) -> bool](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L53)

**Tableau des valeurs d'entrée / sortie :**
| Numéro de licence recherché | Liste des joueurs | Valeur de retour |
| :--- | :--- | :--- |
| `"12345678"` | Contient un joueur avec ce numéro | `True` |
| `"14785236"` | Ne contient aucun joueur avec ce numéro | `False` |


## Charles LECLERCQ

### [edit_player(self, self, p_licence_number: str, licence_number: str, firstname: str, lastname: str, birthdate: date, club: str, federation_ranking: str, email: str, phone_number: str,) -> None](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L95)

**Tableau des valeurs d'entrée/sortie :**
|Données du joueur|Valeur de retour|
|:---|:---|
|Tous les champs (non vide)|Aucunce (envoie du joueur après modification dans la fonction add_player)|

### [delete_player(self, licence_number : str) -> None](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L139)

**Tableau des valeurs d'entrée/sortie :**
|Licence du joueur|Valeur de retour|
|:---|:---|
|`"12345678"`|Aucune (Enlève le joueur la liste et du JSON)|

### [player_pointer(self, licence_number : str) -> Player](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L63)

**Tableau des valeurs d'entrée/sortie :**
|Licence du joueur|Valeur de retour|
|:---|:---|
|`"12345678`"|Retourne l'objet joueur avec la licence `"12345678"`