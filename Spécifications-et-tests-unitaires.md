# Spécifications et tests unitaires

## Méthode `put_players_in_brackets()` - Antoine URGER

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/tournament.py#L131)

```
def put_players_in_brackets(self) -> None:
        """Ajoute chaque joueur dans les tableaux où il est inscrit. Ensuite, il vérifie si il y a suffisament de joueurs dans chaque tableaux. Enfin, les poules de chaque tableau sont créée.
        PRE  : Aucune.
        POST : Les participants on été ajouter à leur bracket. Ensuite chaque tableau crée ses poules si il y a suffisament de joueurs.

        | valeur de départ | Données du joueur | Valeur de retour |
        | :--- | :--- | :--- |
        | Aucun | Les joueurs on été ajouter à leur tableau | Aucune |
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_tournament.py#L124)

| valeur de départ | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| 10 joueurs (dont 4 sans second_bracket) | Players in Junior | 10 |
| 10 joueurs (dont 4 sans second_bracket) | Pools in Junior | 3 |
| 10 joueurs (dont 4 sans second_bracket) | Players in Beginner | 6 |
| 10 joueurs (dont 4 sans second_bracket) | Pools in Beginner | 2 |
| 6 joueurs | Players in Junior | 6 |
| 6 joueurs | Pools in Junior | 2 |
| 6 joueurs | Players in Beginner | 6 |
| pas de joueurs | Players in Junior | 0 |
| pas assez de joueurs | Players in Junior | 5 |


## Méthode `is_player_in()` - Antoine URGER

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/bracket.py#L37)

```
def is_player_in(self, licence_number) -> int:
        """
        Pre : on reçoit licence_number (8 chiffres)
        Post : - renvoi l'index du player dont la licence est licence_number.
               - renvoi -1 si licence_number n'est pas présent.
        | licence_number | liste des joueurs | Valeur de retour |
        | :--- | :--- | :--- |
        | 78945123 | [Player(45879856),Player(87564521),Player(98562345)] | -1 |
        | 98562345 | [Player(45879856),Player(87564521),Player(98562345)] | 2 |
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_bracket.py#L66)

| licence_number | liste des joueurs | Valeur de retour |
| :--- | :--- | :--- |
| 78945123 | [Player(45879856),Player(87564521),Player(98562345)] | -1 |
| 98562345 | [Player(45879856),Player(87564521),Player(98562345)] | 2 |


## Méthode `create_pools()` - Antoine URGER

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/bracket.py#L38)

```
    def create_pools(self) -> None:
        """Crée la poule en serpentin.

        PRE : aucune.
        POST : Crée le nombre adéquat de poule de 4 et 3 joueurs. Ajoute ensuite les joueurs en fonction de leur niveau en serpentin.
        
        """...
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_bracket.py#L109)

| valeur de départ | Données du joueur | Valeur de retour |
| :--- | :--- | :--- |
| Aucun | Les joueurs sont répartis dans les poules en serpentin | Aucune |


## Méthode `add_player()` - Nathan GOSIAU

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/pool.py#L24)

```
def add_player(self, player: Player) -> None:
        """Ajoute un joueur à la poule.
        
        PRE : player est une instance de joueur valide (possédant au moins
              les attributs firstname et lastname).
        POST : ajoute player à la fin de la liste des joueurs de la poule
               (self.__players). Ne renvoie rien.
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_pool.py)


| Valeur de départ | Données d'entrée | Valeur de retour / état final |
| :--- | :--- | :--- |
| Poule vide | Un joueur valide | Aucune ; le joueur est ajouté à la fin de players |
| Un joueur déjà présent | Un deuxième joueur valide | Aucune ; le deuxième joueur est ajouté à la fin de players |
| Liste de joueurs existante | Un joueur déjà présent dans la poule | Aucune ; le joueur est ajouté une nouvelle fois, sans contrôle de doublon |


## Méthode `create_matches()` - Nathan GOSIAU

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/pool.py#L34)

```
def create_matches(self) -> None:
        """Génère les matchs de la poule.

        PRE :
            - self.__matches est vide.
        POST :
            - 3 joueurs : ajoute 3 Match (MatchType.POOL, id "poule_id_match_1" à "match_3") pour chaque paire unique.
            - 4 joueurs : ajoute 6 Match (MatchType.POOL, id "poule_id_match_1" à "match_6") pour chaque paire unique.
            - Autre nombre de joueurs : aucun match ajouté.
            - Ne renvoie rien.
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_pool.py)...

| Nombre de joueurs dans la poule | Valeur de départ | Valeur de retour / état final |
| :--- | :--- | :--- |
| 0 joueur | Aucun match | None ; aucun match n'est créé (matches == [ ]) |
| 1 joueur | Aucun match | None ; aucun match n'est créé (matches == [ ]) |
| 2 joueurs | Aucun match | None ; aucun match n'est créé (matches == [ ]) |
| 3 joueurs | Aucun match | None ; 3 matchs de type MatchType.POOL sont créés (poule_id_match_1 à match_3) |
| 4 joueurs | Aucun match | None ; 6 matchs de type MatchType.POOL sont créés (poule_id_match_1 à match_6) |
| 5 joueurs ou plus | Aucun match | None ; aucun match n'est créé (matches == [ ]) |


## Méthode `ranking()` - Nathan GOSIAU

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/pool.py#L75)

```
def ranking(self) -> list[tuple]:
        """Calcule le classement des joueurs de la poule.

        PRE :
            - Les joueurs des matchs de self.__matches appartiennent à self.__players.
            - Chaque match terminé a un winner dans match.players et un attribut scores de 2 nombres.
        POST :
            - Renvoie une liste de tuples (player, played, wins, losses, points) pour chaque joueur de self.__players.
            - Liste triée par points décroissants (ordre d'inscription conservé si égalité).
            - Les matchs dont winner vaut None sont ignorés.
            - Ne modifie pas l'état de la poule.
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_pool.py)

| État de la poule (joueurs et matchs) | Valeur de retour |
| :--- | :--- |
| Poule vide (0 joueur, 0 match) | [ ] |
| Joueurs inscrits, aucun match joué (ou tous les matchs ont winner is None) | (player, 0, 0, 0, 0) pour chaque joueur, dans l'ordre d'inscription |
| Matchs partiellement joués (certains terminés, d'autres avec winner is None) | Seuls les matchs terminés sont comptabilisés ; liste triée par points décroissants |
| Tous les matchs joués avec des totaux de points distincts | Liste des (player, played, wins, losses, points) triée par points décroissants |
| Plusieurs joueurs avec le même nombre de points | Joueurs à égalité conservés dans leur ordre d'inscription dans players |


## Constructeur `__init__()` de la classe `Player` - Jennifer THIERY

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/player.py#L44)

```
def __init__(
    self,
    licence_number: str,
    firstname: str,
    lastname: str,
    birthdate: date,
    club: str,
    federation_ranking: str,
    email: str,
    phone_number: str,
    second_bracket: bool,
):
    """Créer un nouveau joueur.
    PRE  :  Tous les éléments sont remplis.
    POST :  Un nouveau joueur est créé.
            Lève InvalidLicenceFormatError si la licence (licence_number) n'est pas composé  de 8 chiffres.
            Lève InvalidBirthdateError si la date de naissance n'est pas dans le bon format (JJ/MM/AAAA).
            Lève InvalidRankingError si le classement fédéral (federation_ranking) n'est pas une valeur valide (RM-01).
            Lève InvalidEmailError si le mail est invalide.
            Lève InvalidPhoneNumberError si le numéro de téléphone est invalide.
    """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_player.py#L73)

| Données du joueur | Problème | Valeur de retour |
| :--- | :--- | :--- |
| Tous les champs (non vide et valide) | - | Aucune (créer un nouveau joueur) |
| Licence invalide (`12345`) | Format invalide (8 chiffres attendus) | Lève InvalidLicenceFormatError |
| Date de naissance invalide (`32/06/2000` ou `17-05-2005`) | Date inexistante ou date au mauvais format (format JJ/MM/AAAA attendus) | Lève InvalidBirthdateError |
| Classement fédéral invalide (`Z0`) | Classement pas présent dans la liste des classements valides | Lève InvalidRankingError |
| Email invalide (`test.com` ou `test@example` ou `test`) | Format valide: `@` et `.` présents | Lève InvalidEmailError |
| Numéro de téléphone invalide (`0456`) | Format valide: numéro de téléphone au format belge | Lève InvalidPhoneNumberError |


## Méthode `get_brackets()` - Jennifer THIERY

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/player.py#L151)

```
def get_brackets(self) -> list:
    """Détermine dans quel(s) tableau(x) le joueur est éligible de jouer en fonction de son classement et du nombre de tableaux qu'il souhaite jouer.
    PRE  :  Le joueur a un classement fédéral valide.
            Le joueur a défini s'il voulait jouer dans un deuxième tableau.
    POST :  Renvoie la liste de types de tableaux (1 ou 2 types) dans lesquels le joueur va jouer.
            Le choix des tableaux est déterminé par le classement et l'âge du joueur (RM-01):
                - Les jeunes (moins de 15 ans)
                - Débutants (classement NC à E0)
                - Intermédiaires (classement D6 à D0)
                - Confirmés (classement C6 et au-dessus)

    """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_player.py#L63)

| Classement | Age | Un deuxième tableau ? | Valeur de retour |
| :--- | :--- | :--- | :--- |
| NC (Jeune) | `15` | `False` | `[BracketType.JUNIOR]` |
| E4 (Jeune et débutant) | `13` | `True` | `[BracketType.JUNIOR, BracketType.BEGINNER]` |
| NC (Débutant) | `20` | `False` | `[BracketType.BEGINNER]` |
| E4 (Débutant) | `20` | `True` | `[BracketType.BEGINNER, BracketType.INTERMEDIATE]` |
| E0 (Débutant) | `20` | `False` | `[BracketType.BEGINNER]` |
| D6 (Intermédiaire) | `20` | `False` | `[BracketType.INTERMEDIATE]` |
| D4 (Intermediate) | `20` | `True` | `[BracketType.INTERMEDIATE, BracketType.EXPERT]` |
| D0 (Intermédiaire) | `20` | `False` | `[BracketType.INTERMEDIATE]` |
| C6 (Confirmé) | `20` | `False` | `[BracketType.EXPERT]` |
| B1 (Expert) | `20` | `True` | `[BracketType.EXPERT]` |


## Méthode `check_licence_exists()` - Jennifer THIERY

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/main/domain/tournament.py#L33)

```
def check_licence_exists(self, licence_number: str, ignore: str | None = None) -> bool:
    """Vérifie si la licence est déjà présente dans la liste des participants.
    PRE  :  La licence introduite doit être composé de 8 chiffres.
    POST :  Lève ExistingLicenceError si la licence est déjà présente, sauf si on choisie de l'ignorer (pour l'édition du joueur).
    """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_player.py#L114)

| Numéro de licence recherché | Liste des joueurs | Valeur de retour |
| :--- | :--- | :--- |
| `"14785236"` | Ne contient aucun joueur avec ce numéro | None |
| `"12345678"` | Contient un joueur avec ce numéro | Lève ExistingLicenceError |


## Méthode `edit_player()` - Charles LECLERCQ

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L95)

```
def edit_player(
        self,
        p_licence_number: str,
        licence_number: str,
        firstname: str,
        lastname: str,
        birthdate: date,
        club: str,
        federation_ranking: str,
        email: str,
        phone_number: str,
        second_bracket: bool,
    ) -> None:
"""Modifie le joueur spécifié.
        PRE : tout les paramètres non vide et qui suivent les formats spécifique à chaque élément.
        POST : Met à jour l'objet player spécifié. Ne renvoie rien.
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_tournament.py#L135)

| Données du joueur | Valeur de retour |
| :--- | :--- |
| Tous les champs (non vide et respectant les différents formats) | Aucune (Joueur spécifié est modifié dans le tournoi) |
| Licence non présente dans l'objet | Aucune (Rien n'est modifié étant donné que le joueur n'est pas trouvé) |

## Méthode `delete_player()` - Charles LECLERCQ

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L139)

```
def delete_player_from_tournament(self, licence_number: str) -> None:
"""Supprime un joueur de la list all_player.
        PRE  : licence_number est une licence existante dans all_player.
        POST : Le joueur est supprimé de all_player. Ne renvoie rien.
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_tournament.py#L129)

| Licence du joueur | Valeur de retour |
| :--- | :--- |
| `"12345678"` | Aucune (Enlève le joueur la liste) |


## Méthode `player_pointer()` - Charles LECLERCQ

### PRE/POST
* [Lien vers la méthode](https://github.com/jennifer-thiery/projet-dev2/blob/backup_mvp_21-11-2026/domain/tournament.py#L63)

```
def player_pointer(self, licence_number: str) -> Player | None:
"""Renvoie le joueur spécifié
        PRE : licence_number suit le format de numéro de licence.
        POST : Retourne le joueur spécifié ou None si aucun joueur ne correspond
        """
```

### Tests unitaires
* [Fichier test](https://github.com/jennifer-thiery/projet-dev2/blob/main/tests/test_tournament.py#L124)

| Licence du joueur | Valeur de retour |
| :--- | :--- |
| `"12345678"` | Retourne l'objet joueur avec la licence `"12345678"` |
| `"12345692"` (licence n'existant pas dans l'objet) | Retourne `None` |