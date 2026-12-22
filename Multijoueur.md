# Multijoueur

À la fin de cette page, tu sauras comment fonctionne un jeu en ligne fait avec SimpleEngine, comment l'essayer sur ton ordinateur et quels réglages changer. Pour en construire un pas à pas, suis plutôt le [tutoriel de l'arène](Tutoriel-arene-multijoueur).

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ThomasGJack/SimpleEngine/images/multijoueur-deux-fenetres.jpg" alt="Deux fenêtres côte à côte montrent la même partie" width="760"></p>
<p align="center"><em>Deux joueurs dans la même partie, chacun dans sa fenêtre.</em></p>

## Essayer tout de suite

1. Sur l'écran d'accueil, choisis **Arène multijoueur**, puis **Créer le projet**.
2. Clique sur **Jouer à plusieurs**. L'éditeur lance un serveur local et deux fenêtres de jeu.
3. **Arrêter la partie** ferme tout.

Ce serveur d'essai n'est joignable que depuis ton ordinateur.

## Qui décide quoi

Le **serveur** exécute les règles du jeu, 20 fois par seconde. Lui seul connaît les vraies positions, les scores et les inventaires. Le **client**, c'est-à-dire le jeu sur l'ordinateur de chaque joueur, envoie les touches et affiche le résultat.

Un joueur qui modifie son jeu ne peut donc pas s'inventer de l'argent. En contrepartie, la réponse du serveur prend du temps. Pour que cette attente ne se sente pas :

- ton propre personnage avance tout de suite ; le client **prédit** ce que le serveur va répondre ;
- les autres joueurs sont affichés avec un léger retard, ce qui permet de les faire bouger sans à-coups ;
- ouvrir une porte, ramasser un objet (**E**) ou tirer (clic gauche) se voit à l'image suivante. Si le serveur refuse, le geste est défait.

L'IA pose une porte avec `nav_door_add` et un objet à ramasser avec `action_object_add`. `action_probe` mesure ce que ressent un joueur à la latence de ton choix.

## Régler le serveur

Les réglages sont dans un fichier `.seserver`. Ceux du modèle d'arène ressemblent à ceci :

```toml
version = 1
name = "Mon arène"
bind = "0.0.0.0"          # accepte les autres ordinateurs ; "127.0.0.1" : le tien seulement
port = 5000               # port UDP
slots = 16                # places
tick_rate = 20.0
scene = "scenes/arene.sescene"
player_speed = 5.0        # mètres par seconde
respawn_mode = "spawn"    # ou "last_position" : le joueur revient où il était
```

Les personnages sont solides sans réglage : murs, terrain et véhicules les arrêtent. La section `[character]` change leur taille et leur saut :

```toml
[character]
height = 1.8        # taille debout (m)
step_height = 0.35  # marche franchie sans sauter (m)
max_slope = 50      # pente la plus raide (degrés)
jump_height = 1.0   # hauteur d'un saut (m)
```

En 2D, `view = "side"` donne un jeu de plateforme et `view = "top_down"` une vue de dessus.

## Choisir ce que chacun reçoit

Le serveur n'envoie à un joueur que ce qui est près de lui, et seulement ce qui a changé. Le budget est de 8 000 octets par seconde et par joueur. Quand il est atteint, les joueurs proches passent avant le décor lointain. Pour le changer :

```toml
client_budget_bytes_per_sec = 8000
```

`bandwidth_report` montre ce qui prend de la place.

## Garder les joueurs et le monde

Avec une base de données PostgreSQL, le serveur retient les joueurs et le monde d'une partie à l'autre. Donne son adresse dans la variable `SE_DATABASE_URL` ou avec l'option `--database`. Sans base, les joueurs ne sont retenus que tant que le serveur tourne.

Un joueur coupé se reconnecte seul et retrouve sa position.

## Comptes, file d'attente et discussion

La section `[lobby]` règle l'entrée dans la partie :

```toml
[lobby]
queue_size = 256               # joueurs en attente quand c'est plein ; 0 : refus direct
password = "entre-amis"        # facultatif
accounts = ["steam"]           # steam ou discord ; absent : pas de compte demandé
```

Les outils `whitelist_add` et `whitelist_remove` gèrent une liste d'invités, et `list_queue` montre la file.

Le moteur fournit une discussion écrite et une voix de proximité, plus faible quand on s'éloigne. `set_voice_range` et `set_chat_filter` les règlent.

## Combien de joueurs ?

L'objectif est de **1000 joueurs par serveur**. Il a été mesuré avec des **bots**, des joueurs simulés par le serveur, et pas encore avec 1000 vraies personnes. Le serveur dispose de 50 ms pour calculer un tick.

| Essai avec 1000 bots | Temps par tick | Débit par joueur |
|---|---|---|
| Répartis sur la carte | 4 ms | 4 Ko/s |
| Tous visibles les uns des autres, PC fixe | 29 ms | 8 Ko/s |
| Même foule, machine à 4 cœurs | 62 ms, trop lent pour tenir 20 ticks par seconde | 8 Ko/s |

Tes scripts s'ajoutent à ces temps. Mesure ton propre jeu :

```bash
cargo run --release -p server -- --config mon_jeu/assets/serveur.seserver --resources mon_jeu/assets/resources --bots 200 --mcp
```

Puis demande à l'IA les `server_metrics`. Avec `spawn_bots`, elle en ajoute pendant la partie.

### Diviser une grande carte

Un fichier `.secluster` découpe la carte en zones, chacune avec son serveur, lancées ensemble par `server --cluster carte.secluster`. Un joueur passe d'une zone à l'autre sans écran de chargement.

<p align="center"><img src="https://raw.githubusercontent.com/ThomasGJack/SimpleEngine/main/docs/images/reseau_shards.jpg" alt="Une carte partagée en trois zones colorées, avec le trajet de joueurs qui passent de l'une à l'autre" width="560"></p>
<p align="center"><em>Trois zones et le trajet de quelques bots qui changent de serveur.</em></p>

Toutes les zones tournent aujourd'hui dans un seul programme, donc sur une seule machine. Les répartir sur plusieurs ordinateurs n'est pas encore possible.

## Rejoindre un serveur

Le bouton **Build** d'un projet en ligne crée `game`, pour les joueurs, et `serveur`, pour l'hébergement. L'adresse rejointe est dans `game/multijoueur.toml` :

```toml
version = 1
connect = "mon-jeu.fr:5000"
```

On peut aussi jouer depuis un navigateur : les réglages et les limites sont dans [Plateformes](Plateformes#navigateur).

**Suite :** [Tutoriel : arène multijoueur](Tutoriel-arene-multijoueur) · [Déployer un serveur](Deployer-un-serveur) · [Administrer un serveur](Administrer-un-serveur)
