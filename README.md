# Environment library

Places for SimLAB, as text files. The models come from `asset-library`.

- **Prefab:** something put together from models, such as a workbench with its tools, a room or a whole building. It can hold other prefabs. They are in `prefabs/`.
- **Template:** a complete environment that SimLAB lists by its name. It says which prefab stands where, and what is around it. They are in `templates/`.
- **Number:** the same template with the same number is always the same place. Another number gives another one.

## Make a new one

1. Copy a file. For an environment: `templates/workshop.toml`. For things: a file in `prefabs/`.
2. Change what is in it. A new template needs a new `name`, in small letters.
3. To use a new prefab, name it in another file: `prefab = "my-bench"` for `prefabs/my-bench.toml`.
4. Start SimLAB again. The template is in the list of the Environments tab. A mistake is shown there with its file and line.

Any change to a prefab changes the places that use it.

## Every file

`format = 1` comes first. Metres, degrees and square metres. An unknown key is a mistake.

## A template: `templates/workshop.toml`

| Key | Says |
|---|---|
| `name`, `about` | Its name in SimLAB, and one line about it |
| `hills` | The hills around it, unless somebody chooses others: `"off"`, `"low"` or `"high"`. Left out: off |
| `seed` | The word before the number in the dice. Left out: the name and a space |
| `[open]` `building` | The prefab of the building |
| `[open]` `before_the_door` | m from the door to the middle of the place, where runs start |
| `[open]` `around` | m of open grass around the building |
| `[open]` `ground` | The material of the ground |
| `[forest]` `trees = "usual"` | A forest around it. Without `[forest]` there are no trees |

## A building: `prefabs/workshop.toml`

| Key | Says |
|---|---|
| `kind = "building"` | It has walls and a roof |
| `mess` | How messy, any between these two: 0 is tidy, 1 is very messy |
| `[size]` | `width`: one of these. `depth`: any between two. `height`: one of these |
| `[plan.often]` | How often each shape comes: `"box"`, `"corner missing"` or `"divided"` |
| `[rooms]` `main` | The prefab that furnishes the room |

## Things: a list of steps

The steps are done from top to bottom. Changing their order gives other places.

- `[[put]]`: large things, first. Then SimLAB fixes the ways between them.
- `[[then]]`: all else: on the walls, on top, on the floor. In a prefab inside another one it waits until all large things stand.

Every prefab has a `name`. That of a room can have a `colour = [red, green, blue]` for the map, which is not used yet.
A thing that finds no free spot is left out, and so are the steps that name it.

| Key | Says | Left out |
|---|---|---|
| `model` or `prefab` | What: a model of the asset library, or a prefab | One must be there. The rule `fill` has `models` |
| `rule` | How it finds a spot, see below | `against wall` in `[[put]]` |
| `many` | How many | 1 |
| `when` | Only if this is true | Always |
| `variant` | Which shape of the model, from 0 on | One that was used the least |
| `as` | A name for it, for steps below in this file | |
| `each`, `first` | Do the step for each thing of that name, or for the first so many | Once |
| `loose = true` | Light enough to be knocked about. Nothing moves yet | Fixed |

| Rule | Finds a spot | Its keys |
|---|---|---|
| `against wall` | At a wall, for large things that one walks up to | `beside`, `corner`, `spread`, `careless`, `tries`, `in_the_way` |
| `by a wall` | At the foot of a wall, for small things | The same |
| `hang` | On a wall | `height = [low, high]`, `over`, `spread`, `tries` |
| `on floor` | Anywhere free | `near`, `ahead`, `edge`, `tries`, `in_the_way` |
| `on top` | On another thing | `on`, `face = true` (looks to the front), `tries` |
| `fill` | Many things on another one | `on`, `models` (a name twice comes twice as often), and lists of names: `face`, `low` (lower shelves), `high` (upper ones) |
| `from ceiling` | Under the ceiling | `edge = true` (near a wall), `tries` |
| `at` | Exactly there, without a check | `at = [x, y, z]` from the middle of the room, `turn` |

- `on`, `over`, `beside` and `near` take a name from `as`. If there are several of that name, the first one counts, or with `each` the one whose turn it is.
- In a prefab that is put on something with `on`, that thing is called `host`.
- `corner`: how often in a corner, 0 to 1. `spread`: so many m to each side. `careless`: turned by up to so many degrees. `ahead`: so many m in front of it.
  `edge` of `on floor`: how often close to a wall, 0 to 1. `in_the_way = true`: it may stand where people walk.
- `set = "name"` with `to = "formula"` is a step of its own. It keeps a number for the steps below.

## A number can be a formula

`many = "2 + (space > 22)"`

| In it | Means |
|---|---|
| `+ - * /`, `< > <= >= ==`, `and or not`, `( )` | As usual. True counts as 1 |
| `space`, `mess`, `ceiling` | m2 of the room, how messy it is, its height |
| A name from `as` or `set` | How many of them there are, or its value |
| `has("rooms/store")` | The building has that room |
| `chance(0.8)` | True 8 times out of 10 |
| `between(a, b)` | Any number between |
| `one_of(1, 1, 2)` | One of these |
| `below(5)` | 0 to 4 |
| `round`, `floor`, `min`, `max` | As usual |

## Not supported yet

Roads, gardens, several rooms, settings of a template, `[room]`, `shape`, `solid`, `try`, `or`, `join`, and the rules `seat`, `on outer wall` and `in yard`.
SimLAB says so when a file uses one of them.
