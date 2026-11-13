# Spécifications

## Antoine URGER

### [def get_brackets(self) -> list:](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/tournament.py#L51)

### [def get_brackets(self) -> list:](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/bracket.py#L53)

### [def get_brackets(self) -> list:](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/bracket.py#L28)

## Nathan Gosiau

### [add_player(self, player)](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/pool.py#L23)
### [left_matches(self)](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/pool.py#L42)
### [create_matches(self)](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/pool.py#L62)


## Jennifer Thiery

### [def get_brackets(self) -> list:](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/player.py#L106)

**Tableau des valeurs d'entrée / sortie :**
| Classement | Option 2 tableaux | Valeur de retour |
| :--- | :--- | :--- |
| NC (Débutant) | `False` | `[BracketType.BEGINNER]` |
| E4 (Débutant) | `True` | `[BracketType.BEGINNER, BracketType.INTERMEDIATE]` |
| D4 (Intermediate) | `False` | `[BracketType.INTERMEDIATE]` |
| B1 (Expert) | `True` | `[BracketType.EXPERT]` |

### [def add_player(self, new_player: Player) -> None:](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/player.py#L167)

**Tableau des valeurs d'entrée / sortie :**
| Numéro de licence | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| `12345678` (Valide, 8 chiffres) | Tous les champs valides et uniques | Aucune |

### [def licence_exists(self, licence_number: str) -> bool:](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/player.py#L152)

**Tableau des valeurs d'entrée / sortie :**
| Numéro de licence recherché | Liste des joueurs | Valeur de retour |
| :--- | :--- | :--- |
| `"12345678"` | Contient un joueur avec ce numéro | `True` |
| `"14785236"` | Ne contient aucun joueur avec ce numéro | `False` |
