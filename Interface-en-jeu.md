# Interface en jeu

Tu sauras afficher un score, ouvrir un menu, réagir à ses boutons et traduire tes textes.

L'interface se compose de deux briques : le composant `UiLabel` pour un simple texte, et les **écrans**, des fichiers `.seui` pour les menus et tout ce qui se clique. Les écrans se parcourent à la souris, au clavier et à la manette sans travail de ta part.

## Un texte à l'écran

```json
{
  "Name": "score",
  "UiLabel": { "text": "Score : 0", "position": [24, 24], "size": 30, "role": "score" }
}
```

L'écran fait toujours 720 unités de haut : la position reste juste quelle que soit la fenêtre. Un script change le texte :

```lua
entity.patch(self, "UiLabel", { text = "Score : 12" })
```

Ajoute `"anchor": "center"` pour partir du centre de l'écran, et `"background": false` pour retirer le fond sombre.

## Un menu

Demande-le à l'IA :

> Fais un menu de pause avec Reprendre, Options et Quitter.

Elle écrit `assets/ui/pause.seui` (`ui_write_screen`), l'ouvre et le parcourt comme un joueur à la manette pour vérifier qu'il fonctionne. Un écran est un fichier JSON lisible :

```json
{
  "version": 1,
  "name": "pause",
  "focus": "pause.resume",
  "overlay": true,
  "root": {
    "type": "panel", "align": "center", "justify": "center", "gap": 10,
    "background": "scrim@0.6",
    "children": [
      { "type": "text", "text": "Pause", "size": 30 },
      { "type": "button", "id": "pause.resume", "text": "Reprendre", "action": "back", "variant": "primary", "width": 320 },
      { "type": "button", "id": "pause.quit", "text": "Quitter", "action": "quit", "variant": "danger", "width": 320 }
    ]
  }
}
```

`overlay` dessine l'écran par-dessus le jeu. Les éléments se rangent en colonne, ou en ligne avec `"direction": "row"`.

Dans l'éditeur, l'onglet **Éditeur d'UI** montre l'écran : clique sur un élément dans l'aperçu, change ses réglages, puis **Enregistrer l'écran**.

### Les éléments

| Type | Rôle |
|---|---|
| `panel` | Cadre qui range ses enfants |
| `text`, `image` | Texte, image PNG |
| `button` | Bouton, avec une `action` |
| `toggle`, `slider`, `choice` | Interrupteur, curseur, choix dans une liste |
| `setting` | Ligne d'options : un libellé et un contrôle |
| `bar` | Barre de vie ou de progression |
| `slot`, `slots` | Case ou grille d'inventaire |
| `radial`, `hints` | Menu en cercle, rappel des touches |

### Les actions d'un bouton

| Action | Effet |
|---|---|
| `back` | Ferme l'écran |
| `open:options.audio` | Ouvre un autre écran par-dessus |
| `replace:nom`, `reset:nom` | Remplace l'écran, ou vide toute la pile puis ouvre |
| `saves`, `quit` | Parties enregistrées, quitter le jeu |
| un mot de ton choix | Envoyé à tes scripts |

## Relier l'écran au jeu

```lua
function on_tick(self: EntityId, dt: number)
    if input.just_pressed("pause") then ui.open("pause") end
end

function on_ui_action(self: EntityId, action: string, screen: string)
    if action == "play" then ui.close() end
end

function on_ui_change(self: EntityId, key: string, value: UiValue)
    log.info(key, value) -- un curseur ou un interrupteur a changé
end
```

Une barre ou un texte peut suivre une valeur du jeu sans script : `"bind": "Joueur.Data.vie"` lit le champ `vie` du composant `Data` de l'entité nommée « Joueur ».

## Des écrans d'options tout faits

« Ajoute un menu d'options » importe des écrans prêts à l'emploi pour les graphismes, le son, les commandes et l'accessibilité (`ui_import_template options`). L'écran des commandes reçoit une ligne par action de ton jeu, neuf au plus.

## Traduire son jeu

Range un fichier par langue dans `assets/i18n/`, par exemple `fr.json` :

```json
{
  "version": 1,
  "language": "fr",
  "name": "Français",
  "strings": { "menu.play": "Jouer", "score": "{points} points" }
}
```

```lua
entity.patch(self, "UiLabel", { text = i18n.t("score", { points = 3 }) })
i18n.set_language("en")
```

« Traduis mon jeu en allemand et en japonais » : l'IA cherche les textes manquants (`list_missing_translations`), les écrit (`set_translations`), change la langue (`set_language`) et regarde le résultat sur une capture.

## Limites

- Un écran affiche et transmet des choix. En ligne, c'est le serveur qui doit vérifier qu'un achat est possible.
- Les menus ne s'affichent pas encore dans un casque de réalité virtuelle.
- Quand les traductions sont faites par une IA, fais-les relire avant de vendre ton jeu.

Suite : [Commandes et manettes](Commandes-et-manettes) · [Systèmes de jeu](Systemes-de-jeu) · [API Luau](API-Luau#ui)

