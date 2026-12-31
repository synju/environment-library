# Environment library

Places for SimLAB, as text files. The models come from `asset-library`: `parts/parts.json` there lists their names and shapes, and the plants of forests are in its `grown/`.

- **Prefab:** something put together from models, such as a workbench with its tools, a room or a whole building. It can hold other prefabs. They are in `prefabs/`.
- **Template:** a complete environment that SimLAB lists by its name. It says which prefab stands where, and what is around it. They are in `templates/`.
- **Number:** the same template with the same number is always the same place. Another number gives another one.

## Make a new one

1. Copy a file. For an environment: one in `templates/`, `workshop.toml` for a single building or `street.toml` for roads. For things: a file in `prefabs/`.
2. Change what is in it. A new template needs a new `name`, in small letters. Take out the line `was` if there is one.
3. To use a new prefab, name it in another file: `prefab = "my-bench"` for `prefabs/my-bench.toml`.
4. The template is in the panel Environment library of SimLAB. A mistake is shown there with its file and line. While that panel or "Options" is open, a saved file counts at once.

All environments of SimLAB are here: Street, House, 4-way stop, Side streets, Workshop and Open field. Without this folder there is only a plain field with lines.
`prefabs/house.toml` and what it names make the houses of the first four. A mistake there stops all four, and the panel says where it is. A step that is added, taken out
or moved changes everything that comes after it in that house, because one row of dice serves all rooms.

Any change to a prefab changes the places that use it. A network keeps a copy of each template that it trains in, so its recordings stay right.

## Every file

`format = 1` comes first. Metres, degrees and square metres. An unknown key is a mistake.

## A template

It has one of these: `[open]` is a single building on open land (`workshop.toml`), `[roads]` is plots beside roads (`street.toml`), and `[ground]` is only land (`open-field.toml`).

| Key | Says |
|---|---|
| `name`, `about` | Its name in SimLAB, and one line about it |
| `hills` | The hills around it, unless somebody chooses others: `"off"`, `"low"` or `"high"`. Left out: off |
| `[settings.name]` | Something that can be chosen in SimLAB, see below |
| `seed` | The word before the number in the dice. Left out: the name and a space |
| `[open]` `building` | The prefab of the building |
| `[open]` `before_the_door` | m from the door to the middle of the place, where runs start |
| `[open]` `around` | m of open grass around the building |
| `[open]` `ground` | The material of the ground |
| `[roads]`, `[along]` | See "Roads" below |
| `[ground]` | `of`: the material. `free`: m from the middle to each side without trees |
| `[groves]` | Woods and rows of trees far apart, as around the open field. Each key has a note in `open-field.toml` |
| `[forest]` `trees = "usual"` | The forest of `prefabs/forests/usual.toml` around it. Without `[forest]` and `[groves]` there are no trees |
| `was` | What recordings from before this library call it, 0 to 3. A new template has no such line |

The template with the name "open field" is what SimLAB shows first and what a project without an environment gets. It needs `[ground]` and has no settings.

### Roads: `templates/street.toml`

| Key of `[roads]` | Says |
|---|---|
| `shape` | `"one road"`, `"crossing"` (a plot in each corner) or `"side roads"` (one road, and one more to each side) |
| `plot` | The building on each plot, such as `"house"`. It needs a `yard` |
| `plots` | How many on each side of a road. It can be the name of a setting, or a formula |
| `sides`, `other_side` | `sides = 1`: plots on one side only, and so many m without trees on the other |
| `side_plots`, `beyond` | For side roads: plots along each of them, and m that they go on |
| `sign`, `stop` | The sign where roads meet, such as `"stop-sign"`, and m from its line to the other road |
| `between` | m between two plots |
| `half`, `kerb`, `verge`, `pavement`, `plots_from` | Widths in m, see the notes in the file |
| `[roads.ground]`, `[roads.lines]` | What the road and the strips beside it are made of, and the lines on the road |

`[along.poles]`, `[along.trees]` and `[along.cars]` are what stands along a road. Each can be left out, and then it is not there.

### A forest: `prefabs/forests/usual.toml`

`kind = "forest"`. Copy the file, change it, and name the copy in the template: `trees = "my-forest"` for `prefabs/forests/my-forest.toml`.

| Table | Says |
|---|---|
| `[patches]` | Where it is thick and where there are clearings. For more trees, make `clear` lower |
| `[trees]` with `[[trees.kind]]` | How far apart they are, how large, and which |
| `[bushes]` with `[[bushes.kind]]` | At the edges. Can be left out |

`model` is a plant of the asset library. The last kind has no `below`. The forest goes on for ever: SimLAB does that.
Every environment with a forest also has two settings of SimLAB's own, `trees` (Amount of trees) and `patches` (Patch size), from 0 to 100. 50 is the forest as this file says.

### A sign: `prefabs/stop-sign.toml`

`kind = "sign"`: a pole with one or more plates and letters. The notes in the file say what each number is.

### Settings

At most four, in the order in which SimLAB shows them. `name` is what formulas and `options` in SimLAB call it: small letters, digits and _, but not `trees` or `patches`.

```toml
[settings.size]
says = "Size"
help = "How large the building is."
words = ["any", "small", "large"]

[settings.benches]
says = "Workbenches"
low = 1
high = 4
usual = 2
```

| Key | Says |
|---|---|
| `says` | What SimLAB calls it |
| `help` | One line about it. Can be left out |
| `words` | One of these can be chosen. The first is the usual one |
| `low`, `high`, `usual` | In place of `words`: a whole number between these, from 0 to 9999 |

All formulas of the template's prefabs know it by its name. A word is compared in quotes: `when = 'size == "small"'`.
A prefab that uses a setting can only be used by templates that have it.

## A building: `prefabs/workshop.toml` and `prefabs/house.toml`

| Key | Says |
|---|---|
| `kind = "building"` | It has walls and a roof |
| `seed` | The word before the number in the dice. Left out: its `name`. So a building with another name gets other rooms |
| `mess` | How messy, any between these two: 0 is tidy, 1 is very messy |
| `yard` | The plot around it, such as `"yards/house"`. A building on a plot needs one, a building in `[open]` cannot have one yet |
| `outer` | What is on its outer walls, such as `"outer-walls"`. Without it they are bare |
| `[size]` | `width`: one of these. `depth`: any between two. `height`: one of these. `scale`: how much larger the other rooms are. Width and depth are from 3 to 9 m, height from 2.5 to 4 |
| `[[size.or]]` | Other numbers if `when` is true. What it leaves out stays. The first that is true counts |
| `[plan.often]` | How often each shape comes, see below |
| `[plan]` `usual`, `usual_share` | The shape of most, and how many have it, 0 to 1. The others are drawn by `[plan.often]` |
| `[plan.rooms]` | Which rooms a shape has besides the main one, see below |
| `[rooms]` | Each room of the building with its prefab. `main` must be there. The map shows them in this order |
| `[walls]` | `main`: one of these covers the main room. `others`: one of these for another room, `same`: how often it is as the main one instead. `accent`: how often one wall differs. `outside`: the outer walls, one of the 4 kinds 0 to 3 |
| `[floors]` `same` | How often another room has the floor of the main one |
| `[doors]` | `big`: how often there is a roll-up door. `inside`: how often there is a door where no room says it. `shapes`: one of these |
| `[windows]` | `main`: on so many walls of the main room. `small`: the one for a room with small windows. `slim`: where the usual ones do not fit |
| `[roof]` | `often = { flat = 1, lean = 1, gable = 2 }`, and `windows`: how often it has some |

What is left out is as in the houses. Numbers such as `main = [0, 1, 1]` are shapes of the model, and one that is there twice comes twice as often.

| Shape | Its rooms in `[plan.rooms]` |
|---|---|
| `"box"`, `"corner missing"`, `"divided"` | None |
| `"beside"` | A list, one is drawn |
| `"two beside"`, `"passage"` | A list, two are drawn |
| `"stacked"` | Two: the usual one, and the one if there is little space |
| `"row behind"` | A list of rows, each with two or three rooms. One row is drawn |
| `"hall beside"`, `"long passage"`, `"through hall"` | `{ behind = [...], beside = [...] }` |

A shape with a passage needs a room with `entrance = true`.

## A room: `prefabs/rooms/office.toml`

`name` is what the map calls it, and `colour = [red, green, blue]` its colour there. A room is a list of steps, see below. It can also have:

| Key of `[room]` | Says |
|---|---|
| `walls`, `floors`, `doors` | One of these shapes, instead of what the building says |
| `door` | How often there is a door to it, 0 to 1 |
| `windows = "small"` | It has the small ones |
| `small = true` | It needs less space than other rooms |
| `opens = "out"` | Its door opens away from it |
| `entrance = true` | One comes in here, and its lamps are always on |

## Things: a list of steps

The steps are done from top to bottom. Changing their order gives other places.

- `[[overhead]]`: lamps and beams, before all else. Only in the file of a room. A room without it has no lamps.
- `[[put]]`: large things, first. Then SimLAB fixes the ways between them.
- `[[then]]`: all else: on the walls, on top, on the floor. In a prefab inside another one it waits until all large things stand.

Every prefab has a `name`.
A thing that finds no free spot is left out, and so are the steps that name it.

| Key | Says | Left out |
|---|---|---|
| `model` or `prefab` | What: a model of the asset library, or a prefab | One must be there. The rule `fill` has `models` |
| `rule` | How it finds a spot, see below | `against wall` in `[[put]]` |
| `many` | How many | 1 |
| `when` | Only if this is true | Always |
| `variant` | Which shape of the model, from 0 on | One that was used the least |
| `again` | If it does not fit, so many tries, each with another shape | 1 |
| `try` | Shapes to try one after another until one fits, such as `[2, 3]`, `["shuffled(0, 1, 2)", 4]` or `["shuffled(0, 1) if chance(0.8)", 2]` | |
| `or` | Other spots or models if the first does not fit, such as `[{ on = "fridge", tries = 40 }]`. What one leaves out is as in the step, and an empty word such as `over = ""` takes that away. With `try`, each shape goes through all of `or` | |
| `join`, `with` | In place of a model: the things called `with` are also called `join` from here on | |
| `as` | A name for it, for steps below in this file | |
| `each`, `first` | Do the step for each thing of that name, or for the first so many | Once |
| `loose = true` | Light enough to be knocked about. Nothing moves yet | Fixed |

| Rule | Finds a spot | Its keys |
|---|---|---|
| `against wall` | At a wall, for large things that one walks up to | `beside`, `corner`, `spread`, `careless`, `tries`, `in_the_way`, `front` |
| `by a wall` | At the foot of a wall, for small things | The same without `front`, and `anywhere`, `elsewhere` |
| `hang` | On a wall | `height = [low, high]`, `over`, `aside`, `spread`, `tries` |
| `by a door` | On the wall beside each door | `height = [low, high]`, `tries`, `outside = true` (not beside an opening without a door) |
| `seat` | At a side of another thing, facing it | `near`, `side` (`"front"`, `"right"`, `"back"`, `"left"`) and `aside`, or `seats = [["front", -0.3], ["left", 0]]`: one for each |
| `on floor` | Anywhere free | `near`, `ahead`, `edge`, `tries`, `in_the_way` |
| `on top` | On another thing | `on`, `face = true` (looks to the front), `shelf` (`"lower"` or `"upper"`), `tries` |
| `fill` | Many things on another one | `on`, `models` (a name twice comes twice as often), and lists of names: `face`, `low` (lower shelves), `high` (upper ones) |
| `from ceiling` | Under the ceiling | `edge = true` (near a wall), `tries`, and `length = ["short", "long"]` (one of these, for pipes and the like) |
| `across` | Beams from wall to wall | |
| `at` | Exactly there, without a check | `at = [x, y, z]` from the middle of the room, `turn` |

- `on`, `over`, `beside` and `near` take a name from `as`. If there are several of that name, the first one counts, or with `each` the one whose turn it is.
- `near = "entrance"` of `on floor` is where one comes in.
- In a prefab that is put at something with `on` or `near`, that thing is called `host`.
- `corner`: how often in a corner, 0 to 1. `spread`: so many m to each side. `careless`: turned by up to so many degrees. `ahead`: so many m in front of it.
  `edge` of `on floor`: how often close to a wall, 0 to 1. `in_the_way = true`: it may stand where people walk.
- `front`: so many m must stay free before it, 0.45 if left out. `anywhere`: how often it just lies somewhere, 0 to 1. `elsewhere`: if there is no spot beside that thing, any wall, so often in a corner.
  `aside`: so many m along it from its middle.
- `set = "name"` with `to = "formula"` is a step of its own. It keeps a number for the steps below.

## A yard: `prefabs/yards/house.toml`

`kind = "yard"`. Copy the file, change it, and name the copy in the building: `yard = "yards/my-yard"`.
What you leave out is not there: without `[edges]` there is no fence, without `[shed]` no shed. But a table that is there needs all its keys. The notes in the file say what each means.

| Key | Says | Must be there |
|---|---|---|
| `full` | How much stands about, any between | Yes |
| `[size]` | How wide a plot is, and how much is free around the building. The street decides how deep it is | Yes |
| `[ground]` | What it is covered with. `[ground.shapes]` gives names to the shapes of the model Ground, and the other tables use these names. `[ground.strip]`: another one along an edge | Yes, but not `strip` |
| `[path]` | From the gate to the door | Yes |
| `[edges]` | Fences, walls, hedges and the gate | |
| `[drive]` | The driveway | Only for a garage |
| `[garage]`, `[garage.attached]` | On its own, or against the building | |
| `[shed]` | | |
| `[garden]` | See below | |
| `[cars]` | How often a car or trailer stands there | |
| `[[garage.inside]]`, `[[shed.inside]]` | What is in there | |
| `[[put]]`, `[[then]]` | What stands about: before the trees grow, and after | |

`[edges]` has `fences`, one line for each shape of the model Fence, and one `[[edges.kind]]` for each thing that an edge can be: `of = "fence"`, `"wall"`, `"low wall"`,
`"low fence"` or `"hedge"`. A topping of -1 is none. With a hedge it needs `hedges` too, one line for each shape of the model Hedge.

A step in `[[put]]` and `[[then]]` has these keys. Its formulas also know `full`, `garden` (how much of the plot is garden, 0 to 1), `neat`, `lived_in` and `overgrown` (1 if it is),
`space` (m2 without the building) and `patio` (1 if there is one).

| Key | Says | Left out |
|---|---|---|
| `model`, or `models` | What. With `models` one of these is drawn each time | One must be there |
| `variant`, or `variants = { "Drum" = 1 }` with `models` | Which shape | One that was used the least |
| `rule` | `in yard`, `against fence` (at each wall and close fence, `many` counts for each) or `where cars stand` | `in yard` |
| `many`, `when` | As for rooms | 1, always |
| `near` | By the `gate`, `drive`, `door` or `path`, by the first `heap`, at the `water` or the `garage`. A list such as `["door", "heaps"]`: one of these is drawn | Anywhere |
| `edge` | How often close to an edge, 0 to 1 | 0.8 |
| `tries` | So many | 40 |
| `flat = true` | It lies on the ground, and others can stand on it | |
| `on_drive = true` | It may also be on the driveway and the path | |

- `heaps = "one_of(1, 1, 2)"` is a step of its own: in so many corners the rough things are kept. `heap`, `heaps`, `water` and `garage` need it above them.
- `set` and `to` are as for rooms.
- In `[[garage.inside]]` and `[[shed.inside]]`, `often` is how often each of the `models` is there, and `rule = "hang"` with `height` is for the wall. `full` is at most 1.6 there.

### The garden of a yard

`[garden]` says how many plots have one (`often`), how much of the plot it is (`garden`, `part`), and how many are neat, lived in or overgrown (`kept`).
A table such as `{ neat = 0.03, "lived in" = 0.05, overgrown = 0.085 }` has one number for each of these. Each table below can be left out, and then that does not grow.

| Table | Says |
|---|---|
| `[garden.lawn]` | How high the grass is. This one must be there |
| `[garden.patio]` with `.table` and `.pots` | A paved place against the house |
| `[garden.beds]` with `.flowers`, `.shrubs` and `.weeds` | Along the edges and against the walls |
| `[garden.trees]` with `.leaves` | How many, which, how large. `trunk` and `from_edge` keep them clear of a hedge. `.leaves` are the fallen ones under them |
| `[garden.bushes]` | On their own, on the lawn |
| `[garden.climbers]` | On house walls, and on walls and close fences of the yard |
| `[garden.pots]` | Beside each door |
| `[garden.wild]` with `.weeds`, `.long_grass` and `.patches` | What nobody planted |

- `model` is a plant of the asset library, and `shapes` are the numbers of its shapes. The notes in `prefabs/yards/house.toml` say what each number looks like.
- `size = [0.8, 1.9]`: any between, times the size of its model.
- One row of dice serves the whole plot. Changing how many plants there are also moves things that come after them.

## Outer walls: `prefabs/outer-walls.toml`

`kind = "outer walls"`. `[awnings]` and `[shutters]` say how often there are some. All else are lists:

| List | Its things | Its formulas also know |
|---|---|---|
| `[[at_door]]`, `[[at_big_door]]` | At each door, at each roll-up door | `wide`, `tall` of the opening, `awning` (1 if one is above it) |
| `[[at_drainpipe]]` | At each drainpipe | |
| `[[on_wall]]` | Anywhere on the walls | `length`: m of all walls |
| `[[in_gap]]` | One of these, where at least `gap` m of wall are empty | |

- `standing = true`: at the foot of the wall. Else `height` says how high it hangs, in `[[on_wall]]` as `[low, high]`, or `heights` with one such pair for each shape.
- `along`: so many m beside the middle. `must = true`: it is there even if something is in the way. `lift`: so many m above the ground.
- `ceiling` is known in all of them, and `nth` with `many`.

## A number can be a formula

`many = "2 + (space > 22)"`

| In it | Means |
|---|---|
| `+ - * /`, `< > <= >= ==`, `and or not`, `( )` | As usual. True counts as 1 |
| `space`, `mess`, `ceiling` | m2 of the room, how messy it is, its height |
| `plain_ceiling` | 1 if nothing is in the way there: no beams, roof windows, pillars or low parts |
| `nth` | With `each`: which one it is, from 0 on |
| A name from `as` or `set` | How many of them there are, or its value |
| A setting of the template | Its number. With words: `size == "small"` |
| `has("rooms/store")` | The building has that room |
| `variant("desk")` | The shape of the thing of that name |
| `least_used("Stool")` | The shape of that model that was used the least |
| `chance(0.8)` | True 8 times out of 10 |
| `between(a, b)` | Any number between |
| `one_of(1, 1, 2)` | One of these |
| `below(5)` | 0 to 4 |
| `about(1.3)` | 1, and 2 three times out of 10. For `many` |
| `round`, `floor`, `min`, `max` | As usual |

## Not supported yet

`solid`, `size`, `material` and own shapes of roads.
SimLAB says so when a file uses one of them.
