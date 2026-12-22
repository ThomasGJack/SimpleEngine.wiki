# Physique et matières

Cette page t'apprend à faire tomber, rouler, casser et brûler des objets. Le moteur utilise les vraies grandeurs : une caisse en chêne pèse son poids, flotte et se fend comme du chêne.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ThomasGJack/SimpleEngine/images/destruction-mur.jpg" alt="Un mur de briques qui s'écroule en morceaux" width="760"></p>

## Corps et colliders

Un objet a besoin de deux composants pour obéir à la physique. Le **corps** (`RigidBody3d`) dit s'il bouge. Le **collider** (`Collider3d`) est sa forme simplifiée, celle qui sert aux contacts.

```json
"RigidBody3d": { "kind": "dynamic" },
"Collider3d": { "shape": { "box": { "half_extents": [0.5, 0.5, 0.5] } } }
```

| `kind` | Comportement |
|---|---|
| `dynamic` | Tombe et réagit aux chocs |
| `fixed` | Ne bouge jamais : sol, mur |
| `kinematic` | Déplacé par un script, pousse les autres : ascenseur, plateforme |

Pour un modèle 3D, demande « donne-lui une collision adaptée » : `collider_fit` essaie les formes et garde la plus simple qui convient. Évite `mesh` sur un objet qui bouge. En 2D, les composants s'appellent `RigidBody` et `Collider`.

En Luau, une impulsion pousse un objet d'un coup sec :

```lua
function on_start(self: EntityId)
    timer.after(0.1, "frapper")
end

function frapper(self: EntityId)
    physics.impulse(self, { 0, 0, -20 })
end
```

`physics.raycast` dit ce qui se trouve dans une direction. `physics.set_gravity({ 0, -1.62, 0 })` te met sur la Lune.

## Articulations

Une articulation relie deux objets, ou un objet au décor. Dis « fais une porte qui s'ouvre à 110 degrés » :

```json
{ "id": 12, "kind": "hinge", "at": [2, 1, 0], "limits": [0, 110] }
```

| `kind` | Pour |
|---|---|
| `hinge` | Porte, roue, levier |
| `slider` | Tiroir, ascenseur |
| `ball` | Rotule |
| `spring` | Ressort |
| `rope` | Corde, treuil |
| `fixed` | Soudure |

`joint_create` pose le lien et `joint_set` le motorise, par exemple avec `{ "id": 12, "motor": { "position": 90 } }`. `mechanism_create` fabrique d'un coup une porte, un pont de cordes, une grue ou une corde.

## Matières réelles

Plus de 730 matières sont décrites avec leur densité, leur frottement et leur résistance. « Mets cette caisse en chêne raboté » appelle `matter_apply`. Dans l'éditeur, c'est la section **Matière réelle** de l'inspecteur.

```lua
material.apply({ entity = self, material = "chêne", finish = "raboté" })
```

L'objet reçoit alors un composant `RealMaterial`, son poids, ses frottements et son apparence. `matter_list` cherche une matière, `matter_info` donne ses valeurs et `matter_contact` dit comment deux matières glissent l'une sur l'autre. `matter_define` ajoute la tienne.

## Casser

« Un mur de briques de 4 m que je peux casser » appelle `destruction_object`. En script :

```lua
local vase = destruction.object({ kind = "vase", position = { 0, 1, 0 } })
if destruction.hit({ id = vase, speed = 12, mass = 1 }) then
    log.info("cassé !")
end
```

Les sortes sont `wall`, `pane` (vitre), `floor`, `crate`, `vase` et `block`. L'objet cède quand le choc dépasse la résistance de sa matière, et le script reçoit `on_break`. Il porte le composant `Breakable` ; `"repair": true` le remet entier.

Dans l'éditeur, le menu **Autre** crée un **Objet cassable**. L'inspecteur a les boutons **Rendre cassable**, **Frapper** et **Réparer**.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ThomasGJack/SimpleEngine/images/destruction-verre.jpg" alt="Une vitre brisée en éclats" width="760"></p>

En ligne, tous les joueurs voient les mêmes morceaux. `destruction_settings` limite leur nombre : 800 débris au plus par défaut.

## Objets mous

`soft_body` crée un objet qui s'écrase puis reprend sa forme (composant `SoftBody`). Sa souplesse vient de sa matière, ou de `young` si tu veux un effet précis : 0,01 pour de la gelée, 0,5 pour de la mousse, 5 pour du caoutchouc.

```lua
destruction.soft({ shape = "box", size = { 0.6, 0.6, 0.6 }, position = { 0, 2, 0 }, young = 0.03 })
```

## Feu, fumée et explosions

`fire_create` part d'une phrase : « feu de camp », « fumigène rouge », « grosse explosion avec des étincelles ». La flamme éclaire autour d'elle, la fumée contourne les murs et suit le vent.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ThomasGJack/SimpleEngine/images/feu-de-camp.jpg" alt="Un feu de camp simulé, avec sa fumée" width="760"></p>

Le composant `SmokeFire` se règle avec la puissance du feu en kilowatts : 5 pour une torche, 100 pour un feu de camp.

```json
"SmokeFire": { "power": 100 }
```

Essaie `scenes/explosion_nuit.sescene`. Au plus huit effets sont simulés dans une image ; pour des dizaines de petites flammes, préfère les particules (`effect_from_text`).

## Limites

- Les métaux et les caoutchoucs ne peuvent pas être rendus cassables : en vrai, ils plient.
- Les objets mous coûtent plus cher que les autres. `cells`, de 2 à 10, règle leur finesse.

**Suite :** [Eau et liquides](Eau-et-liquides) · [Voitures réalistes](Voitures-realistes) · [Scripts Luau](Scripts-Luau)
