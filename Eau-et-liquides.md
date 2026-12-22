# Eau et liquides

Tu vas apprendre à poser un lac, à remplir une cuve et à faire flotter des objets selon leur matière.

<p align="center"><img src="https://raw.githubusercontent.com/wiki/ThomasGJack/SimpleEngine/images/flottaison.jpg" alt="Une cuve d'eau où flottent ou coulent des objets de matières différentes" width="760"></p>

## Quel composant choisir

| Besoin | Composant | Outil MCP | Menu Autre |
|---|---|---|---|
| Océan ou lac dont le niveau ne change pas | `Water` | `liquid_surface` | Étendue d'eau |
| Bidon, aquarium, citerne avec robinet | `LiquidTank` | `liquid_tank` | Cuve d'eau |

Le menu **Autre** se trouve dans la Hiérarchie de l'éditeur.

## Un lac

Dis « mets un lac de 40 m avec 5 m de fond ». En script :

```lua
local lac = liquid.surface({ position = { 0, 0, 0 }, size = { 40, 40 }, depth = 5, liquid = "eau" })
```

La hauteur de `position` est le niveau de l'eau. Le fond n'est pas créé : creuse le terrain ou pose un sol dessous. `wave_height` règle les vagues et `flow` le courant.

## Une cuve

```lua
local cuve = liquid.tank({ size = { 1, 1, 1 }, contents = { { liquid = "eau", liters = 200 } } })
liquid.tank({ id = cuve, add = { { liquid = "huile de tournesol", liters = 50 } } })
```

L'huile se place au-dessus de l'eau, car elle est plus légère. Dans l'inspecteur, la section **Liquide réel** ouvre le robinet et vide la cuve. `outlet` décrit le trou de sortie : la cuve se vide plus vite quand elle est pleine, comme en vrai.

## Faire flotter

Donne une vraie matière à l'objet avec `matter_apply` : le chêne flotte, l'acier coule. Un objet dont la matière est inconnue flotte selon la densité de son collider. `liquid_state` indique quelle part de chaque objet est sous l'eau :

```lua
for _, corps in liquid.state({}).bodies do
    log.info(corps.id, corps.submerged_percent)
end
```

Les couleurs et les reflets viennent aussi de mesures réelles ; `liquid_optics` les donne pour chaque liquide.

## Limites

- Un lac `Water` garde toujours le même niveau : il ne déborde pas et ne se vide pas.
- Un objet qui tombe dans un lac ou une cuve ne fait pas d'éclaboussure.

**Suite :** [Physique et matières](Physique-et-matieres) · [Monde et génération](Monde-et-generation) · [API Luau](API-Luau)
