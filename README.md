# Apple Blossom Village

*A turn-based farming game of seasons, crops and neighbours, in Python and Tk.*

Your grandmother Lily has left you her farm at the edge of Apple Blossom
Village. It has stood empty for years: the fields are full of weeds, stones
and fallen branches, but her tools are still good and the shipping bin by the
door still works. Clear the land, grow crops, and get to know the
twenty-four people of the village. Twelve of them might come to love you.

It's one executable script on the tilerpgs engine: a map of squares, people
you talk to by keyword, shops, and tiles, portraits and music all drawn in
code. There are no image or sound files.

## Running it

It needs only Python 3 with Tk, and nothing else to install.

```bash
./appleblossomvillage
```

If Python reports `No module named '_tkinter'`, install your Python's Tk
package (`brew install python-tk` with Homebrew Python, or
`sudo apt install python3-tk` on Debian and Ubuntu).

**With Kivy instead of Tk:** where [Kivy](https://kivy.org) is installed,
`./appleblossomvillage --kivy` (or `ABV_UI=kivy`) runs the same game in a
Kivy window; a Python without Tk uses Kivy by itself. The game never imports
Kivy by name, so Pydroid 3 on Android still runs it with Tk. To run it with
Kivy there, save this next to the game as `abv_kivy.py` and run that:

```python
import kivy  # Pydroid runs a script that imports Kivy with Kivy
import os, runpy, sys
here = os.path.dirname(os.path.abspath(__file__))
game = [os.path.join(here, n) for n in ("appleblossomvillage.py",
        "appleblossomvillage") if os.path.exists(os.path.join(here, n))][0]
sys.argv.append("--kivy")
runpy.run_path(game, run_name="__main__")
```

**As an Android app:** `./appleblossomvillage --build-android [DIR]` makes
a folder (`android/` by default) for [Buildozer](https://buildozer.readthedocs.io)
to turn into an APK: the game as `main.py`, its icon, a `buildozer.spec`,
and a `build.sh` for building in Docker. Run it again after changing the
game; it leaves your changes to the spec alone. The app is built for 64-bit
ARM phones, which is nearly all of them.

On Linux or WSL with Buildozer installed, build from inside that folder:

```bash
cd android && buildozer -v android debug
```

On a Mac, build in Docker. Homebrew's `docker` is only the command; it needs
an engine to talk to, such as [Colima](https://github.com/abiosoft/colima)
(or Docker Desktop). On an Apple-silicon Mac, start Colima with Rosetta,
since Android's build tools are made for Intel Linux:

```bash
brew install colima
```

```bash
colima start --vm-type vz --vz-rosetta --cpu 4 --memory 8 --disk 60
```

Then, from anywhere:

```bash
android/build.sh
```

It runs Buildozer's `kivy/buildozer` image with what it needs on a Mac
(its comments say why). Two Docker volumes, on Colima's Linux disk, keep
Android's SDK and NDK (`buildozer-home`) and python-for-android with all
it has compiled (`buildozer-platform`); they live there because the NDK
holds names a Mac's disk takes for the same file (`xt_RATEEST.h`,
`xt_rateest.h`). A small `tar` stands in for the image's own, which can't
unpack under Intel emulation, and python-for-android's pip venv is cleared
before each build, since it would otherwise be made again over the old one,
mixing two versions of pip.

The first build downloads a few gigabytes and compiles for the best part of
an hour; later ones reuse all that. The APK lands in `android/bin/`.
`colima stop` shuts the engine down afterwards, and
`docker volume rm buildozer-home buildozer-platform` frees the space.
Install the APK with `adb install -r android/bin/*.apk`, or copy it to the
phone and open it. The app has no Tk, so it runs with Kivy; it saves when you
switch away from it, and if it can't write to its home folder it keeps the
save in its own private one.

`build.sh` and `tar` hold nothing of this game, and the two volumes are
shared: copy the pair next to another Kivy project's `buildozer.spec` and
`build.sh` builds that too, without downloading or compiling Python, SDL2
or Kivy again. Build one project at a time, all for 64-bit ARM.

On macOS, `./appleblossomvillage --build-app [DIR]` builds an
`appleblossomvillage.app` with its own icon (an apple blossom), and
`--icon-png SIZE [OUT.png]` writes just the icon. `--selftest` builds the
valley, every room, portrait and tune and checks that the villagers'
schedules, gifts and scenes all fit together.

## Your farmer

A new game starts by asking who you are: your name, your farm's name, how
people should refer to you (they, she or he), and how you look. You pick your
build, hairstyle, hair colour, skin, eyes, shirt and trousers, or let
"Surprise me" pick. The screen shows both the small sprite you walk around as
and the large portrait. Move up and down the rows with the arrow keys, a tap
or the gamepad; left and right (or the arrows on each row) step through the
choices, and Return on a name opens the entry at the foot to type it.

## Time

Each step takes a minute and each swing of a tool three. Days run from six in
the morning until two at night. If you're still up at two you collapse, and Dr.
Thorne carries you home and sends a bill. Walk into your bed to sleep. There
are four seasons of 28 days, and the grass, trees, roofs and music change with
each one. Nights get dark: lamps and your own lantern light the way.

## The farm

Hold a tool and use it on the square in front of you, which is outlined when
the tool would do something there.

| Tool | What it does |
| --- | --- |
| Hoe | tills grass on your farm into soil, and clears dead plants |
| Watering can | waters soil; fill it at the well, the pond, the river or the lake |
| Seeds | go into tilled soil, in their season |
| Axe, pickaxe, scythe | clear branches and stumps, stones, and weeds (walking into debris uses the right one) |
| Axe, on a tree | three swings fell it, for 8 wood and a stump to clear (6 more); it grows back after a season |
| Fishing rod | ask Theo about FISHING; face water and cast |
| Magic wand | casts a spell straight ahead (see below) |
| Leash | from Mabel's: leads a villager the wand made into a hen, cow, sheep, cat, dog, horse or rabbit, and lets her go again (see below) |
| Milk pail | from Mabel's: milks a cow in your barn once a day, a sheep every other day |
| Shears | from Mabel's: shears a woolly sheep in your barn, every third day each |

Watered crops grow a day each night, and rain waters them for you (so does
snow, melting into the ground). When a crop
is ripe, use anything on it to pick it. Some crops (strawberries, tomatoes,
corn, blueberries, cranberries, eggplant, snow peas, frostberries, hay) keep
producing after picking. A crop
dies if its season ends before you pick it. There are 20 crops: turnip, potato,
strawberry, cauliflower and pea in spring; tomato, corn, melon, blueberry and
sunflower in summer; pumpkin, cranberry, yam, eggplant and corn in fall;
parsnip, kale, snow pea, red cabbage and frostberry in winter; and
hay in summer and fall. Frostberries make jam, and the other winter crops
pickle.

**Crop quality.** A crop that was watered every day it grew (rain counts)
may come up **gold**, worth half as much again; one watered most days may
come up **silver**, worth a quarter more. Fertilizer makes both likelier.
Silver and gold crops are still that crop to anyone you give them to, and
in Nell's preserves jar.

**The greenhouse.** Ivy will build you a glass greenhouse beside your coop
(6,000g, 100 wood and 100 stone). Inside are 24 beds, already dug, where
**any crop grows in any season**, out of the weather: no rain to water them,
so fill your can at the water butt by the door, and no frost to kill them.
Once it's up, Mabel sells every crop's seeds all year round. Maids on the
watering and picking chores see to the greenhouse too. You can also plant a
**fruit tree** sapling in an empty bed, or replant a tree the wand made
there (see Treeify): in the greenhouse a fruit tree is always in summer leaf
and **bears all year round**, a fruit every morning.

**Cooking.** Walk into Grandmother's **stove** in your cabin to cook. You
start with her recipe book (fried egg, baked potato, salad), and friends
send you their own recipes by letter once you reach 3 hearts with them:

| Recipe | Ingredients | From |
| --- | --- | --- |
| Pancakes | egg, milk | Marisol |
| Stew | potato, turnip, milk | Bernard |
| Apple pie | 2 apples, egg, milk | Granny Rose |
| Honey cake | honey, egg, milk | Amy |
| Fish supper | any fish, potato | Gus |
| Grilled fish | any fish | Theo |
| Cheese omelette | 2 eggs, cheese | Jonah |
| Blueberry muffins | blueberry, egg, milk | Juniper |
| Midnight cocoa | chocolate, milk | Dmitri |
| Miner's pasty | potato, turnip, egg (120 energy, for the mine) | Otto |
| Jam tarts | any jam, egg | Agnes |
| Pumpkin soup | pumpkin, milk | Wren |
| Vegetable curry | any 3 vegetables, spice berry | Nell |
| Fruit crumble | any 2 fruit, egg | Clara |

Monster maids have dishes of their own, and each teaches you hers when she
reaches 4 hearts: Gloopy's wobbly jelly, Frostine's ice cream, Umbra's
midnight blackberry pie, Flitter's dusk fruit bowl, Whiskers's cheese
toastie, Silke's spun-sugar cake, Bonnie's custard, Gobbelina's forest
goulash, Wisp's meringues, Pebble's rock cakes, Ember's fire-roasted
corn and Poopy's chocolate pudding ("Don't say it").

The **pantry** beside the stove keeps your ingredients: walk into it to
put away everything in your bag that's for cooking (your cooked food stays
in your bag), or to put away or take out one thing. Cooking takes from the
pantry first, then your bag, plain crops before silver and gold ones, and a
large egg does for an egg. A maid on the cooking chore cooks the heartiest
dish she can from the pantry each morning.

**The quarry.** Once your fields are clear there's no more stone on the
farm, so for more go up to the quarry, a gravel pit in the north-east of
the valley, by the Sky Tower (follow the path up between the Post Office
and Garrow's Workshop). It fills up with rocks overnight: stones (2 stone
each) and boulders (5 stone, and now and then a lump of copper or iron
ore), up to sixteen at a time. Break them with your pickaxe, or just walk
into them with it in your bag.

Put anything sellable in the **shipping bin** and you're paid overnight.
Grandmother's apple trees fruit in the fall. Wild things to forage turn up in
the woods, the meadows and on the beach every morning. Otto's **sprinklers**
water the four squares around them each morning.

**Crows.** A week after you arrive, the crows find your farm. On a dry
morning, when there are four or more crops out in the fields that no
scarecrow guards, they may come down at first light and eat one or two
(more, the bigger the field), leaving the beds bare; they've no taste for
hay, and they never get into the greenhouse. They sit about on the empty
beds till eleven, or till you come near, when they flap off over the
fence. A **scarecrow** keeps them off every crop within seven squares of
it, and a **scare-cat** within eleven. There's no buying a scarecrow: you
make one with the wand (see Scarecrowify), of a villager or of a monster
in the old mine that you carry home.

### The cabin wing

Once the **cabin extension** is up, Ivy will build a **cabin wing** for
6,000g, 250 wood and 100 stone (ask her about the **WING**). Overnight she
knocks through your bedroom's east wall into three new rooms, each opening
into the next:

| Room | What's in it |
| --- | --- |
| Parlour | a fireplace, a piano, a big rug and plants: plenty of floor to furnish |
| Study | bookshelves (walk into them for something to read), an easel, a desk and chair |
| Bathroom | a claw-footed tub, a flushing toilet, a washstand and a cabinet |

Walk into the **tub** for a long hot bath: 30 energy, once a day, and half an
hour gone. Walk into the **toilet** to do your business, as in an outhouse,
and pull the chain: it all goes down the pipe, so there's no pit to empty
and no fertilizer. Like the extension, the wing only grows the inside: from the farm
your cabin is the same size it always was. The new rooms are good places to
set down statues and chairified furniture.

### Chickens

Ivy will build you a **chicken coop** beside your cabin for 1,500g and 80
wood. Once it's up, Mabel sells **hens** at 800g each, up to eight. Each hen
arrives with a random name (Clucky, Henrietta, Lady Cluckington, Omelette,
and others) and a colour (white, brown, black or speckled). Hens potter about
the coop while you're there.

- **Eggs:** every hen lays an egg each night, somewhere on the coop floor.
  Walk over an egg to pick it up. Eggs sell for 50g, give 15 energy eaten,
  and Bernard and Granny Rose like them as gifts.
- **Your hens:** walk into a hen to pet her (once a day), give her a new
  name, or **squeeze past** her when she's in your way (she's set down where you
  were standing, or in a free corner if you were in the doorway). Type the name in the bar under the map and press Return; Esc keeps
  the old one. The Friends list (F) shows your hens and which you've petted
  today.

### Cows and sheep

Ivy will also build you a **barn** up by your fields for 4,000g, 150 wood
and 50 stone. Once it's up, Mabel sells **cows** at 1,500g and **sheep** at
1,000g, up to ten animals in all, a **milk pail** (300g) and **shears**
(300g; you keep both). Each cow comes with a name
(Buttercup, Clover, Bessie, Custard, and others) and a coat (spotted, brown,
black or ginger), and wanders the barn while you're there. Each sheep has
her own name too (Woolly, Dumpling, Snowball, Nutmeg, and others) and a
fleece of white, cream, brown or black.

- **Milk:** with the pail in hand, use it on a cow or a sheep, or walk into
  her and choose Milk. A cow gives milk once a day; a sheep every other day
  (her menu says "tomorrow" in between). Milk sells for 125g and gives 25
  energy.
- **Wool:** a sheep grows a fleece in three days, and you can see it: a
  woolly sheep is a big, curly cloud, and a freshly shorn one is small and
  smooth. With the shears in hand, use them on a woolly sheep, or walk into
  her and choose Shear (her menu counts down the days till she's ready).
  Wool sells for 160g, and Granny Rose and Jonah like it as a gift. Sheep
  come to you woolly.
- **Your animals:** walk into a cow or sheep to pet her (once a day),
  rename her, milk or shear her, or **squeeze past** her when she's blocking
  the way (like hens, she never ends up in the doorway). The Friends list
  shows your cows and sheep, which have been milked today, and which are
  woolly.

### Fruit trees

Mabel sells **saplings** all year: cherry (1,000g), peach (1,200g), orange
(1,400g), apple (1,200g) and pomegranate (1,400g). Hold one and use it on
open ground on your farm to plant it. It grows from a sapling to a young
tree, and after 28 days it's grown; from then on it blossoms every spring,
and in its own season (cherries in spring, peaches and oranges in summer,
apples and pomegranates in fall) it bears a fruit each morning, up to
three. Walk into it to pick them, or to see how it's coming along; a maid
told to pick the crops picks the trees too. Fruit sells (cherries 60g,
peaches 110g, oranges 100g, pomegranates 140g), is good to eat, and makes
jam in the preserves jar. The axe will chop a tree down, if you're sure,
for wood. Trees stay put through every season, snow and all. Plant a
sapling in a bed in your greenhouse instead and it bears all year round.

**Fertilizer** round a tree (hold it and use it on the tree) feeds it for a
week: a young tree grows two days in every one, and a grown one bears two
fruit a morning, up to five, instead of one. That goes for the trees the
wand makes too, villagers and monsters (see Treeify).

### Happy, well-fed animals

Every hen, cow and sheep has **happiness**, up to five hearts, shown when
you walk into her. Petting her each day raises it, and so does being fed;
a day without a fuss lowers it a little, and going **hungry** lowers it a
lot (and a hungry hen doesn't lay). The happier she is, the more often
she gives something special: a **large egg** (95g), **large milk** (210g)
or **fine wool** (320g), all of which the machines take as well.

Animals need feeding every night, one of three ways:

- **Grazing:** walk into the feed trough in the coop or the barn and
  choose *Let them out to graze*. On a fine day (not in rain or snow, and
  never in winter) the animals wander out to the pasture in front of the
  building, where you can pet, milk and shear them, and they come back in
  by themselves at dusk. A day out is a full meal and a happy one. Grazing
  animals leave the odd **cow pat** or hen dropping behind them: click it
  (or face it and press Space) from the next square to scoop it up for
  **fertilizer**, and watch where you step, or it's *squelch*.
- **The trough:** put **hay** in it from your bag, one each.
- **The silo:** Ivy builds one for 1,000g, 60 wood and 40 stone; set it
  down like a machine. It holds 240 hay and keeps the troughs in the coop
  and the barn topped up by itself (one hay per animal, every morning and
  whenever you look), so nobody that didn't graze goes hungry while it
  lasts. Walk into it to fork in your hay.

Hay comes from cutting weeds with the scythe (half the time; straight
into the silo if there's room) or from Mabel at 40g, or you can **grow
it**: Mabel sells hay seeds (30g) in summer and fall. A bed of hay is ready
to cut in 7 days and grows back every 3 after that, giving 3 hay a cut
(sometimes 4) into your bag. Grown hay is plain hay, never silver or gold,
and nobody eats it but the animals. Cut plenty before winter: that's when
you'll need it most.

### Cats and dogs

Mabel sells **cats** (600g) and **dogs** (800g), up to four pets in all.
Each comes with a name (Whiskers, Marmalade, Smudge… or Rex, Scout,
Bramble…) and a coat: black, ginger, grey, white or tabby for a cat; brown,
black, golden or white for a dog, who wears a red collar. Cats wander
your cabin; dogs wander the farmyard in front of it. Walk into one to pet
her (once a day), give her a new name, or squeeze past.

Every pet has **affection**, up to five hearts, shown when you walk into
her and in the Friends list. Each day you pet her it grows; each day you
don't, it shrinks, and after a few days she sulks. A maid told to mind
the pets gives them a smaller fuss each morning. Keep their **water
bowl** full for a bigger boost: the cats' bowl is inside the cabin door,
the dogs' out in the farmyard by the mailbox. Fill it with the watering
can (rain fills the dogs' for you); it's empty again each morning.

A pet with two hearts or more brings you **presents** some mornings, more
often the more she adores you. A cat leaves something by your bed: a
feather, a fish, a forage find, or a mouse she's very proud of. A dog digs
in the farmyard: an old bone, something to forage, a purse of coins, and
now and then an old coin worth a good deal or a lost silver ring. Villagers turned into cats and dogs can become pets too:
see the magic wand.

### Horses

Ivy builds a **stable** west of the barn field for 3,000g, 100 wood and 30
stone: three stalls, a hay rack and a feed trough. Once it's up, Mabel
sells **horses** at 2,500g. Each comes with a name (Bramble, Pepper,
Willow, Nutmeg, and others) and a coat: bay, chestnut, black, grey or
palomino.

- **Riding:** walk into a horse and choose *Ride*. From her stall you lead
  her out of the stable door and swing up; out in the valley you climb on
  where she stands. On horseback every step carries you two squares for the
  time one takes on foot (tapping a square to walk there works too). Use
  anything, or tap yourself, to **get down**: she stands where you leave
  her, cropping the grass, and you can ride her again, pet her, or send her
  home to the stable. Ride through a door (your cabin, a shop, the mine)
  and you get down at it; she waits outside.
- **Feeding:** horses eat like the cows: hay in the stable's trough, the
  silo, or a day at grass in the pasture in front of the stable (the trough
  opens the doors). They leave the odd pile behind them, out at grass or
  under you, to scoop up for fertilizer.
- **Out at night:** a horse left out after dark walks home to the stable by
  herself in the night, and she likes you a little less for it. Pet her
  each day and she grows happier, up to five hearts.

### Rabbits

Ivy builds a **rabbit hutch** between your well and your coop for 1,200g
and 60 wood: room for twenty, with a hay rack and a feed trough. Once it's
up, Mabel sells **rabbits** at 400g, in white, brown, grey, black or sandy.

Rabbits give nothing but more rabbits:

- **Litters:** every 10 days each grown doe has a litter of one to five
  babies, plus one more for each heart she has past the first (so a doe at
  five hearts has five to nine). She skips it if she went hungry that
  night (and tries again the next), or if the hutch is full.
- **Babies** are drawn half the size of a grown rabbit. They grow up in 20
  days, and ten days after that have litters of their own. Walk into a
  rabbit to see how long she has to go, and whose she is: a rabbit born in
  your hutch remembers her mother's name (renaming the mother updates it),
  and it shows when you pet or sell her.
- **Feeding:** like the hens: hay in the hutch's trough, the silo, or a day
  at grass in front of the hutch. Pet each one daily to raise her hearts.
- **Selling:** walk into a rabbit and sell her to Mabel (250g grown, 100g a
  baby), or sell every baby at once from the trough. A villager you've
  bunnified isn't yours to sell, though she has litters like the rest, and
  her babies are.

### Machines

Nell at **Garrow's Workshop** builds machines that turn what your farm
makes into something worth more. Buy one across her counter, hold it, and
use it on open ground on your farm to set it down, just like a sprinkler.
Walk into it to load it, see how long it has to go, take what it's made,
or pick it up again (when it's empty). A machine with something ready
twinkles.

| Machine | Cost | Takes | Makes | How long |
| --- | --- | --- | --- | --- |
| Mayonnaise jar | 600g, 10 stone | an egg | mayonnaise (150g) | 3 hours |
| Preserves jar | 700g, 10 wood, 10 stone | a fruit, or a vegetable | that fruit's jam, or that vegetable pickled (twice its price, plus 50g) | by morning |
| Beehive | 900g, 30 wood, 20 fiber | nothing | honey (180g) | every third morning, but not in winter |
| Cheese press | 1,200g, 40 wood, 20 stone | milk | cheese (300g) | 6 hours |
| Loom | 1,500g, 60 wood | one wool, or two | cloth (420g), or a wool scarf | 4 hours, or 8 |

Jam is made from strawberries, blueberries, cranberries, melons, apples
and wild berries and plums; pickles from turnips, potatoes, cauliflower,
peas, corn, eggplant, pumpkins, tomatoes, yams, leeks and roots. Everything
a machine makes can be eaten (except cloth) or shipped, and people have
opinions: Bernard likes cheese, Agnes honey, Rusty cloth, and Marisol
anything handmade. The wool scarf is a gift Granny Rose, Jonah and Clara
love.

## The old mine

Up in the north woods, past the carpentry, a timbered cave mouth leads
down into the **old mine** the Brandts' grandfather worked before the
monsters moved in. It goes down ten floors of rooms and tunnels, each with
a ladder up, a ladder down, a few chests, and monsters that come for you
once they see your lantern.

Walk into a monster, or press Space facing it, to hit it. You fight with
the best thing you carry: your fists, a farm tool, or one of Otto's swords
(a short sword for 700g, a broadsword for 2,500g and 20 stone). Beaten
monsters leave gold, and now and then something old. **Chests** hold
gold, food, stone, or an **artifact**: old coins and clay pipes near the
top, crystal skulls, dragon scales and star shards near the bottom.

Every hit you take costs **energy**. Eat from your bag (`I`) to keep going.
If your energy runs out down there, everything goes black: Otto carries
you out to the Clinic, but your purse is empty and some of your bag is
gone.

The mine is **permanent**: every floor keeps its layout, and its monsters
stay where they are, hurt or not, until you come back (save down there and
you carry on from the same spot). Things come back slowly: a beaten
monster's place is taken by a new one after 3 days, an opened chest has
something new in it after a week, and a dug vein or crystal grows back in
4 days.

| Floors | Monsters |
| --- | --- |
| 1-3 (earth) | green slimes, cave bats, giant rats, and from floor 2 to 6 excrement blobs (slow, and they leave a sack or two of fertilizer behind; you can guess what they look like) |
| 4-6 (stone) | cave spiders, frost slimes, skeletons, goblins |
| 7-9 (crystal) | ghosts, rock golems (armoured, but slow), fire imps, shadow slimes |
| 10 (the deep) | the **Mine King**, once, who guards the Crown of the Deep, and the stair below his throne |
| 11-15 (the abyss) | magma slimes, wraiths, bone knights (armoured), obsidian golems (armoured, but slow) |

Beat the Mine King and two ways open. Behind his throne, a carved crown
in the rock swings aside on **the King's Secret Tunnel**, his own way out:
walk into it from floor 10 any time afterwards and you're back at the
mine's mouth in a moment. And the stair beneath his throne opens on five more
floors, darker than any above. At the very bottom, on a black stone
pedestal, lies the **winged key**: a golden key with a pair of white wings.
(A knockout never costs you the key.)

### The Sky Tower

In the woods in the north-east of the valley stands a white tower whose top
is lost in cloud, with a golden door and a keyhole shaped like a pair of
wings. The winged key opens it, for good, and inside a marble stair climbs
**up**: five floors of white halls in daylight, with grey stairs back down
and golden stairs on up. It's the mine turned upside down, and it keeps the
same way (monsters come back, chests refill), but the monsters are
**angels**: cherubs (quick, and flighty), angels, and six-winged seraphs.
Their chests hold **angel feathers** (300g), and they sometimes drop one.

At the top waits the **Archangel**, who believes your kind is cruel, and
who must be beaten. No spell changes the Archangel (each one stings
instead). Beaten, the Archangel kneels, wonders aloud whether the angels
were wrong about humans, and gives you a golden **halo** (8,000g).

The next morning there's a letter in your mailbox, sealed with gold: the
Archangel is sending one of the angels down to live in the valley and
learn what humans are. **Auriel** stands at the west edge of the village
square from nine till six, wondering aloud about pie, patience and
Tuesdays, and she sells what she's brought down from the tower, for gold
and angel feathers:

| Ware | Cost | What it does |
| --- | --- | --- |
| Feather bed | 1,500g, 15 feathers | you wake fully rested however late you went to bed, and have one more point of magic |
| Angel wings | 4,000g, 25 feathers | hold them and use them to fly home to your cabin door from anywhere outdoors, or from the mine or the tower, for a point of magic |

The other angels are changed by spells like any monster, and a maidified
angel, cherub or seraph can be invited home as an **angel maid**,
Seraphine. She comes to live among you to watch and to judge. Her heart
has a story: at 2, 4, 6, 8 and 10 hearts she tells you something more of
what she's coming to understand, that the angels in the tower believed
all humans cruel and heartless, and that, knowing you, she has found
humans can be good. At 4 and 8 hearts, the 4 and 8 of her story are heart scenes. She can be
courted and married like any monster maid
(her vows are about it), teaches you angel food cake, and her children have
soft little feathers on their shoulders, and float.

Reach floor 5 or 10 and you tie a rope there, so next time you can climb
straight down to it.

The wand works on monsters too, and a monster you change **stays changed
for good**, right where it stood on its floor. Walk into it once a day
for what it gives:

| Spell | It becomes | Once a day |
| --- | --- | --- |
| Petrify | a golden statue | chip a little gold off its toe; or pick it up (20 energy) and set it on your farm or in your cabin, where it still gives gold |
| Maidify | a little maid in the monster's colours | the gold she's swept up; or invite her to your cabin (see below) |
| Chickenfy | a hen | an egg |
| Treeify | a tree, growing in the dark | wood; or dig it up (12 energy) and plant it on your farm or in your greenhouse, where it keeps giving wood (twice as much for a week after you fertilize it) |
| Cowify | a cow | milk (with a pail) |
| Sheepify | a sheep | wool every third day (with shears) |
| Catify | a cat | a point of magic |
| Dogify | a dog | 20 energy |
| Horseify | a horse | a gallop round the cavern: 15 energy |
| Bunnify | a rabbit | a quiet sit with her in your lap: 10 energy |
| Chairify | a chair, armchair, rocking chair, table, lamp, bookcase or grandfather clock | what that piece of furniture does (see Chairify, below); or pick it up (8 energy) and set it on your farm or in your cabin, where it keeps on doing it |
| Looify | a working outhouse | go in and use it like any other (the almanac, the Gazette riddle and the carvings are all there); empty its pit with a hoe for fertilizer |
| Scarecrowify | a scarecrow | a handful of straw (1 hay); or pick it up (6 energy) and stand it on your farm, where it keeps the crows off the crops round it |
| Dollify | a little doll | it whispers what somebody in the village loves; or pick it up (2 energy) and set it on your farm or in your cabin, where it still whispers |

With Mabel's **leash** you can **lead a hen, cow, sheep, cat, dog, horse or rabbit home**:
she follows a step behind you, up the ladders, out of the mine and across
the valley (monsters leave her be). Lead her into your coop (a hen), barn
(a cow or sheep), stable (a horse), hutch (a rabbit, who has litters like any other) or cabin (a cat or dog, who then lives in the farmyard)
and she's one of your animals, named for what she was: Gobbles the
goblin, Bones the skeleton, Sparky the imp... Walk into her on the way
and you swap places; use a tool on her to let her go back to the mine,
which is also where she runs if you're knocked out or collapse.

They stand in the way, but walk into one you've already had from today
(or choose Squeeze Past) and you slip by. Monsters won't go near them.
Genderswap just leaves a monster baffled for a few turns. The Mine King is
too old and wicked to change, but every spell burns him.

**Monster maids.** Invite a maidified monster to your cabin and she comes
to live there (the cabin has room for four maids, or eight once Ivy's
built the extension, villagers and monster maids together; any more wait
in a row in the yard outside the door), with
a name of her own (Ember the fire imp, Bonnie the skeleton, Wisp the
ghost, Gobbelina the goblin, and Poopy the excrement blob, who very much
hopes she doesn't smell too bad...), and her hair the monster's colour.
Walk into her to talk, portrait and all: chat (she'll tell you about the
monster she was), give her a chore (the same chores as any maid, done
every morning; on a dry morning a maid watering, picking or clearing the
fields is out in the farmyard from six till nine, like the villager
maids), or squeeze past. Nothing turns her back, so instead you can
**dismiss** her (you're asked to make sure): she folds her apron and is
gone for good.

**Companions.** Ask a monster maid to **come with you** and she follows a
step behind you all day, into the mine and up the Sky Tower, fighting
whatever's beside her (monsters can't hurt her), each with a talent:

| Maid | Talent |
| --- | --- |
| Gloopy | sometimes throws herself in the way of a blow meant for you |
| Frostine, Wisp, Silke | freeze, chill or web the monsters they hit, so they miss a turn or two |
| Umbra | makes monsters lose track of you |
| Flitter | hears them coming: your lantern reaches further |
| Whiskers | scrounges half as much gold again from the fallen |
| Gobbelina | gets half as much gold again out of chests |
| Bonnie | hits hard |
| Pebble | hits hardest of all, but every other turn |
| Ember | throws fire, two squares |
| Poopy | makes monsters beside her gag and miss a turn |
| Seraphine | heals you as you go |

Walk into her to swap places; use a tool on her to talk to her, or to send
her home (she goes home anyway when you come back into the cabin with
her, or at the end of the day). An adventure
together gives her hearts, once a day. If you're knocked out with her
beside you, she carries you to the Clinic herself, and you lose nothing:
not a coin from your purse, nor anything from your bag. One companion at a time, and not with an
animal on the leash.

She has a heart, too, and **heart scenes** at 4 and 8 hearts: a moment
of her own the next time you talk to her (Ember's burnt supper, Bonnie at
the mirror getting used to having a face, Pebble standing still all day
with a bird nesting on her head), with a choice of what you do. Chat with
her once a day, **kiss** her (twice a
day, as good as a gift she likes) and give her gifts (one a day, two a
week): each kind of monster maid has her own favourites, from Bonnie's
milk ("Strong bones!") to Gobbelina's silver rings and Ember's coffee.
At 8 hearts give her a Blossom Bouquet to go steady; at 10, Otto will
sell you a Blossom Pendant, and she'll marry you in the square three days
later, with vows of her own about the monster she was. As your wife she
helps out of a morning in her own way. You can only court one person at
a time, villager or monster maid. Her hearts are on your friends list
(F).

### Ore and Otto's forge

Here and there the rock walls glint with **ore**: copper near the top,
iron from floor 3, gold from floor 6. Walk into a vein (or press Space
facing it) with a pickaxe to chip out a lump or two. Copper comes out with
any pickaxe; iron needs a copper one, and gold an iron one.

Otto smelts 3 ore into a **bar** (50g for copper, 150g iron, 400g gold),
and for 3 bars and a fee makes one of your tools copper, then iron, then
gold. A better tool costs less energy to use, and:

| Tool | Copper | Iron | Gold |
| --- | --- | --- | --- |
| Hoe | tills 2 squares in a row | 3 | 5 |
| Watering can | holds 40, waters 2 in a row | holds 70, 3 | holds 100, 5 |
| Axe | fells a tree in 2 swings | 2 | 1 |
| Pickaxe | cuts iron | cuts gold | more ore |
| Scythe | more fiber from grass | | twice the fiber |
| Swords | +1 damage | +2 | +3 |

Otto also makes **armour**, to wear down the mine and up the Sky Tower.
You put it on as soon as you buy it, and it takes a share of every blow
a monster lands (but never the whole of it). Better armour replaces the
old.

| Armour | Price | Takes off each blow |
| --- | --- | --- |
| Copper armour | 1,200g and 5 copper bars | a fifth |
| Iron armour | 3,500g and 5 iron bars | a third |
| Gold armour | 9,000g and 5 gold bars | half |

Upgrades cost 600g, 1,500g and 4,000g. (An old copper can counts as a
copper watering can.)

### Juniper's museum

The glass **cases in the library** are Juniper's museum. Walk into one to
donate the artifacts you're carrying, or to see what's still missing (and
how deep to look). The cases fill up as the collection grows. Juniper
thanks you with a parcel at 3, 6, 9 and 12 artifacts (500g, then 3
copper, iron and gold bars), and when all 15 are in, the Crown of the Deep
included, she hangs a plaque with your name on it and gives you 5,000g.

## The magic wand

Among Grandmother's tools is a **magic wand**. (Someday it will be the reward
for a quest; for now you start with it.) Hold it and use it (Space, E, the Use
button, or tap yourself) and choose a spell. Then pick a direction: an arrow
key, a tap on that side of you, or the d-pad. Anyone the spell would hit is
ringed in gold while you aim. Space zaps the way you're facing, and Esc lowers
the wand. With the wand in hand you can also just tap a villager who's in a
straight line from you, choose a spell, and it flies at them. The spell flies
up to eight squares until it hits someone or something solid.

Spells take **magic**, not energy: you have 5 magic points (the stars
under your energy bar), and every spell you cast uses one, hit or miss.
They come back while you sleep (fewer if you collapse instead). Snap
**magic crystals** off the old mine's walls (from floor 2), or find them in
chests, and crush one from your bag for 2 more. Dmitri loves them as a
gift.

- **Petrify** turns whoever it hits into a golden statue. A statue can't move
  or talk. Walk into one to polish it (rub its nose for luck, or knock on
  it to hear it ring), squeeze past it, or **pick it up** (it takes 20
  energy). A statue in your bag can be held and set down anywhere on your
  farm, or on your cabin floor, as decoration, and picked up again later.
  Petrify a statue again and it turns back into the villager, who has
  something to say about it (and walks home from wherever you left them).
- **Genderswap**, after Homeroom's Boy/Girl Gun, turns whoever it hits into the
  other sex. Their sprite and portrait change: face, build and hairstyle,
  beards and moustaches gone, and Granny Rose becomes Grandpa Rose. Each game
  some villagers like it and some hate it, and each says so in their own
  voice. They greet you accordingly and will tell you about the CHANGE. Liking
  it earns you friendship (once); hating it costs you. Cast it again to change
  them back, which pleases the ones who hated it and disappoints the ones who
  liked it. You can swap a statue too, but it doesn't mind.
- **Chickenfy** turns whoever it hits into a hen just like the ones Mabel
  sells, in a colour that suits their hair. The hen goes on with the
  villager's day: Theo the hen still minds the tackle stand, and Wren the hen
  still turns up at the inn. A hen can't talk. Walk into one and she clucks
  happily or clucks angrily, then scuttles past you, depending on whether
  this villager likes being a
  chicken (dealt each game, separately from genderswap). As with genderswap,
  liking it earns you friendship (once) and hating it costs you. Cast it again
  to turn them back, and they'll tell you all about it. Genderswap bounces off
  a chicken; petrify makes a golden hen.

  Mabel sells a **leash** (250g, and you keep it). Use it on a chickenfied
  villager and she follows at your heels wherever you go, instead of
  keeping to her day. Use any tool on her, the leash included, and you let
  her go. Lead her into your coop and she becomes one of your hens: she
  lays an egg each night and can be petted (a villager who likes being a
  chicken takes that as a liked gift), though she keeps her own name. Other
  spells fizzle in the straw; chickenfy her there and she's herself again,
  and off she goes back to her usual routine. The leash holds one hen at a
  time, and a villager-hen takes up a place in the coop like any other.
- **Cowify** turns whoever it hits into a cow like the ones Mabel sells, in
  a coat that suits their hair, and like a chickenfied villager she goes
  on with her day. Walk into her and she moos happily or angrily, depending
  on whether this villager likes being a cow (dealt each game), with
  friendship to match. Put the **leash** on her and she plods after you;
  lead her into your **barn** and she's one of your cows: pet her (a
  villager who likes being a cow takes it as a liked gift) and milk her
  once a day. She won't fit through the coop door. Cowify her again, in the
  barn or out, and she's herself, off back to her routine. Other spells
  bounce off a cow's hide (petrify makes a golden cow), cowify won't take
  on a statue, hen, sheep, maid, tree or outhouse, and Pip is too young for
  it.
- **Sheepify** works just like cowify, but makes a fluffy sheep with a
  fleece to suit their hair. She bleats happily or crossly when you walk
  into her, follows the **leash** (and won't be shorn out in the lane), and
  in your **barn** she's one of your sheep: pet her, milk her every other
  day, and shear her every third day, with her opinion of each to match
  whether she likes being a sheep. Sheepify her again to bring her back.
  Other spells sink into her fleece (petrify makes a golden sheep), and
  sheepify won't take on a cow, hen, statue, maid, tree or outhouse, or on
  the children.
- **Catify** and **dogify** turn whoever they hit (children too) into a
  cat or a dog, in a coat to suit their hair, and like the other animals
  she goes on with her day: walk into her and she purrs or hisses, wags or
  growls, depending on whether she likes it. Put the **leash** on her and
  lead her into your **cabin**: if she likes being a cat or dog she
  becomes one of your pets, just like the ones Mabel sells (a cat curls up
  in the cabin, a dog goes out to guard the farmyard), and petting her
  each day counts as a gift she likes. If she doesn't, she slips the leash
  and bolts back to her own routine. Cast the same spell again, at home or
  out, to bring her back. Other spells slide off her fur.
- **Horseify** turns whoever it hits into a horse, in a coat to suit their
  hair (black hair makes a black horse, brown a bay, red a chestnut, grey
  a grey, and the rest palominos). Walk into her and she whinnies or
  snorts, depending on whether this villager likes being a horse, and every
  one of them has something to say about it when you turn them back. Put
  the **leash** on her and lead her into your **stable**, and she's one of
  your horses: ride her (she's delighted, or she grumbles, with friendship
  to match, once a day), pet her, feed her. Horseify her again, in the
  stable, to bring her back. The children are too small for it: the spell
  won't stick, and they tell you what they think of that.
- **Bunnify** turns whoever it hits into a rabbit, white, brown, grey,
  black or sandy to suit their hair; the children too. Walk into her and
  she leaps for joy or thumps a foot, depending on whether this villager
  likes being a rabbit, and every one of them has something to say about it
  when you turn them back. Lead her on the **leash** into your **hutch**
  and she lives there with your rabbits: pet her and feed her, and she has
  litters like any doe (her babies are ordinary rabbits, yours to keep or
  sell), but she herself isn't yours to sell. Bunnify her again to bring
  her back; her babies stay.
- **Chairify** turns whoever it hits into a piece of furniture: a chair,
  an armchair, a rocking chair, a table, a lamp, a bookcase or a
  grandfather clock, with the wood grained a little like their hair, the
  cushions (or lampshade, or tablecloth, or clock case) the colour of their
  shirt, and their eyes and mouth still on it, blinking. It stays put, like
  a statue, until you **pick it up** (8 energy): then it's in your bag, and
  you can hold it and **set it down** on open ground on your farm or on the
  floor of your cabin, to furnish the place how you like. Walk into a piece
  for its good turn, once a day:

  | Furniture | Once a day |
  | --- | --- |
  | Chair | sit down a minute: 10 energy |
  | Armchair | sink into it: 20 energy |
  | Rocking chair | rock a while: 15 energy |
  | Table | a cup of tea at it: 15 energy |
  | Lamp | read by its light: a point of magic |
  | Bookcase | take down a book (with a flower pressed in it): a point of magic |
  | Grandfather clock | wind it, and it chimes the hour: 10 energy (and you can look at the time whenever you like) |

  A villager who likes being furniture creaks contentedly and likes you a
  little more each time you use them; one who doesn't creaks crossly, wobbles
  a leg at your shin, and likes you a little less. Friendship otherwise goes
  up or down as with the other spells, and every one of them has something to
  say when you chairify them again to stand them back up. Other spells soak
  into the polish without effect, and chairify won't take on a statue, hen,
  cow, sheep, cat, dog, horse, rabbit, maid, tree or outhouse. The children won't sit
  still long enough for it, and tell you so. In the mine, a chairified
  monster is a piece of furniture for good: use it there, or carry it home.
- **Maidify** turns whoever it hits into a maid: a young woman in a black
  dress, a white apron and a frilled cap, whoever they were before. She
  moves into your cabin and stops keeping shop. Her heart scenes change
  with her: while she's your maid, each is the same moment lived in your
  cabin, in her apron (Rowan carves her fox by your stove, Felix falls
  asleep over your accounts, Granny Rose takes over your kitchen); turn
  her back, and the rest are as they were. Ask her about her **CHORE**
  and she'll do it every morning before you wake:

  | Chore | What she does |
  | --- | --- |
  | Pick ripe crops | picks everything ripe and puts it in your bag |
  | Pick the fruit | picks every fruit tree on your farm and in the greenhouse: the trees you planted, Grandmother's apples, and anyone the wand made a fruit tree (who grumble, if they mind being picked) |
  | Clear the fields | clears up to a dozen weeds, stones and branches, and bags what they drop |
  | Water the crops | waters every crop (not needed when it rains) |
  | Collect the eggs | gathers the coop's eggs and pets every hen |
  | Mind the rabbits | pets every rabbit in the hutch and forks hay from your bag into their trough, enough for all of them, and says whose babies are due |
  | Milk the animals | milks every cow and sheep in your barn that has milk to give |
  | Shear the sheep | shears every woolly sheep (if you've the shears) |
  | Mind the pets | feeds your cats and dogs and gives them their daily fuss |
  | Tend the machines | takes out whatever's ready and fills the empty machines from your bag |
  | Collect fertilizer | scoops up the animals' droppings in the pastures, scrubs the outhouses clean, empties their pits, rights any the pranksters tipped, and bags it all as fertilizer for you |
  | Fertilize the fields | spreads fertilizer from your bag on every growing crop, one each, until it runs out |
  | Ship the harvest | takes the crops and fruit in your bag to the shipping bin |
  | Cook breakfast | leaves you pancakes, bread, honey cake or stew |
  | Just rest | nothing at all |

  You can also **KISS** your maid, twice a day. Each kiss counts as a gift
  she likes, on top of the usual two gifts a week. Ask her what to
  **WEAR** and her wardrobe opens: her uniform (in black, navy, wine,
  forest green, lavender or pink), a bikini (a random colour, sometimes
  polka dot), a woollen shawl over the uniform, a sundress and straw hat,
  a yukata with an obi, or a pirate costume (coat, tricorn hat with a
  skull, and an eyepatch). A maid dressed as a pirate talks like one, most
  of the time: "Yarr! So ye're the new one," "Aye, ye be me matey," and
  she drops her g's while she's cleanin' the galley deck. Or a **sailor
  school uniform** (white blouse, sailor collar, red neckerchief and a
  pleated skirt), in which you're suddenly *senpai*, and everything's
  *kawaii* or *sugoi*: "Hai! Ohayou, senpai. The bread is oishii,
  arigatou, senpai. Notice me~" Or a **cheerleading uniform** (a top
  with a white chevron, a pleated skirt, a bow in her hair and a pom-pom
  in each hand), in which she talks like a Valley Girl: things are
  *totally awesome* or *grody*, your friends are her *besties*, and
  there's an "Omigosh," a "like," or an "As if!" "Okay, so, the bread is,
  like, totally awesome. Go team!" Each new outfit comes in a colour of its own,
  and shows on her sprite and her portrait alike. Every maid likes some
  outfits and not others (dealt each game): one she likes earns
  friendship the first time; one she doesn't costs a little each time,
  and she wears it anyway, saying what she thinks. In winter, a maid in a
  bikini, a sundress or a cheer skirt will mention that it's awfully chilly, and greet
  you with chattering teeth until you let her change; in summer, a shawl
  is sweltering. A maid you could
  have courted anyway still can: she'll take the bouquet and the pendant
  with a word about the uniform, walk up the aisle in it (or in her
  bikini, to the village's astonishment), and after the wedding stay your
  maid as well as your spouse, with her own greetings and things to say,
  fond or rueful depending on whether she likes being a maid. Maids who'll be outdoors
  spend early mornings in the farmyard. As with
  the other spells, each game some villagers love being a maid and some hate
  it, and it costs or earns you friendship the same way. Either way, a maid
  does exactly what she's told: she just hums or grumbles while she does it.
  Cast it again to set her free. Genderswap and chickenfy glance off a
  maid's apron, maidify bounces off a hen, and Pip's too young for it. The
  Friends list shows each maid's chore.
- **Treeify** turns whoever it hits into a young tree, rooted to the spot,
  with their face peering out of the trunk and a hint of their hair colour
  in the leaves. The tree changes with the seasons: blossom in spring, fruit
  the colour of their shirt in summer, red and gold in fall, snow in winter.
  It stays put, day and night, until you change it back. Walk into it and it
  rustles happily or creaks crossly, depending on whether this villager
  likes being a tree (dealt each game), and says what they think of it: each
  villager has their own delight or disgust. Then you can push through the
  branches, or **dig them up** (12 energy) and carry them in your bag to
  **plant** on open ground on your farm or in an empty bed in your
  greenhouse, where they'll tell you what they think of their new home. About one time in three the spell makes a **fruit tree**
  instead (cherry, peach, orange, apple or pomegranate): in that fruit's
  season it's hung with fruit, a little more each morning, and walking into
  it picks them. A villager who likes being a tree giggles that it tickles;
  one who doesn't creaks that those are *theirs*, and likes you a little
  less for it. A fruit tree replanted in the greenhouse bears all year
  round. **Water** a tree once a day: one that likes it takes it as a
  gift it likes, one that doesn't shakes the water off at you. **Fertilize**
  one and it's fed for a week (see Fruit trees); one that likes being a
  tree, and doesn't mind manure, thanks you for it, and the rest are
  disgusted. You *can*
  take the axe to one: it screams at every swing, and on the third it falls,
  you get the wood, and the villager tumbles out of the trunk, whole but
  shaking and covered in sawdust. That costs a great deal of friendship,
  liked being a tree or not. (Nobody can bring themselves to chop Pip.)
  Friendship goes up or down as with the
  other spells. Cast it again to uproot them and hear about it. Other spells
  sink into the bark without effect, and treeify won't take on a statue, a
  hen or a maid.
- **Looify** turns whoever it hits into an outhouse: a little plank privy
  with a moon on the door, painted the colour of their shirt. It works only
  out of doors, and only where there's clear ground in front for the door to
  open; anywhere else it fizzles. The outhouse stays put until you change it
  back. Walk into it from the front and you go inside, where there's a bench
  with two holes and an old almanac. Walk into a hole and you do your
  business, sometimes to a comment from the walls. Walk into the side or
  back and you can knock, or **clean** it: once a day per outhouse, a scrub
  counts as a gift they like, and sometimes the outhouse answers back
  (happily if they enjoy being one, grudgingly if not). Villagers passing near an outhouse now and then pop in for
  a few minutes and come out again; if you're inside, they rattle the door
  and hurry off, and if they're inside, you'll hear "Occupied!" As ever,
  some villagers like being an outhouse and some don't, with friendship to
  match. Cast it again to turn them back (anyone inside tumbles out). Other
  spells splinter against the door, looify won't take on a statue, hen,
  maid or tree, and Pip laughs too hard for it to land.

  **Life in an outhouse.** Inside, beside the two holes, there's more to
  do:
  - The **almanac** on the bench gives tomorrow's weather and a tip for the
    season (and the odd old joke).
  - The **Gazette** pinned at the end of the bench has Amy's riddle of the
    day. Answer it right, once a day, for 50g, and Amy's pleased.
  - The **walls** are carved: initials, poems, Otto, and things that change
    with the village: your sweetheart's name and yours in a heart, an
    admirer's scrawl, "MABEL IS A COW NOW?!"
  - The **seasons** come in: a bee through the moon window in spring, a
    stifling summer, leaves under the door, and a seat so cold in winter you
    yelp.

  Every visit, yours or a villager's, leaves an outhouse a little
  **grubbier** and its **pit** a little fuller. A filthy one draws flies
  (you can see them, inside and out), nobody else will use it, and the
  villager grows grumpier each day until you **clean** it. From the side,
  you can also **empty the pit** for **fertilizer** (a sack for every three
  visits): hold it and use it on a growing crop for a day's growth, once a
  day per crop. Somebody who likes being an outhouse sighs with relief;
  somebody who doesn't calls it the worst day of their life.

  When an outhouse is busy, a second villager may **queue** outside,
  tapping a foot, until it's free (or give up and find a bush). On the
  night after the **Harvest Fair**, pranksters tip one outhouse onto its
  side: nobody can use it until you **set it upright**, which its villager
  is grateful for, whether they thought it was the best fun in weeks or
  utterly mortifying. And you can **decorate** an outhouse from the side:
  a jar of flowers on the bench, a holly wreath on the door, or cloth
  curtains for the moon window. Each shows inside and out, and counts as a
  gift: a liked one if they enjoy being an outhouse.
- **Scarecrowify** turns whoever it hits (children too) into a scarecrow:
  a sack face with their eyes stitched on, their shirt stuffed with straw,
  their trousers for a patch, and a straw hat with a band the colour of
  their shirt, all up on a pole. It stays put until you **pick it up** (6
  energy) and **stand it up** again on open ground on your farm (a
  scarecrow belongs in the fields). There it keeps the **crows** off every
  crop within seven squares (see Crows). Walk into one once a day to pull
  out a handful of **straw** (1 hay) for the rabbits. As ever, some like it
  (a cheerful flap of a sleeve, and friendship each time) and some don't
  (straw shed at you, pointedly), and every villager has something to say
  when you scarecrowify them again to bring them back.
- **Dollify** turns whoever it hits (children too) into a little doll,
  with button eyes, porcelain cheeks, their hair and their clothes in
  miniature. It stays put until you **pick it up** (2 energy) and set it
  down on your farm or the floor of your cabin. Once a day, hold it to
  your ear and it **whispers** a secret: what somebody in the village
  (somebody you've met, if there's anything left to learn about them)
  loves best, which you'll remember, and which shows in the gift menu.
  Those who like being a doll squeak happily and like you more each time;
  the rest glare with their button eyes. Dollify them again to bring them
  back, and hear about it.

  Other spells rustle over scarecrows and dolls without effect, except
  **genderswap**, which shifts the stuffing about, and the spells below.
  Scarecrowify and dollify won't take on a statue, hen, animal, maid,
  tree, outhouse or piece of furniture.

**Spells on spells.** A few spells, cast on somebody another spell has
already changed, make something new of them:

| Cast | On | It becomes | Once a day |
| --- | --- | --- | --- |
| Petrify | a tree | a **golden tree**, every leaf a thin chiming sheet of gold (no fruit, no wood, and the axe just rings off it; you can still dig it up and replant it) | shake down gold leaf: 60 to 120g |
| Horseify | any piece of furniture | a **rocking horse** | have a ride: 20 energy |
| Catify | a scarecrow | a **scare-cat**, with ears, whiskers, a tail and green eyes | straw, as before, and crows hate cats: it keeps them off for eleven squares round, not seven |
| Dollify | a scarecrow | a **corn dolly**, plaited straw with a ribbon the colour of their shirt | make a wish on it: a point of magic |

A corn dolly won't frighten a crow, but each one on your farm or in your
cabin (up to three) makes every crop you pick, or your maids pick, likelier
to come up two at once. Cast the same spell again to undo just that (the
golden tree goes green again, the rocking horse turns back into the piece
it was, and so on); the spell that made the first change turns them back
into themselves, all at once. Whoever it is likes or minds the new shape
just as they did the old one.

## The village

| Place | Who | What's there |
| --- | --- | --- |
| Pike's General Store | Mabel Pike | seeds for the season, fruit tree saplings, hay, hens, cows, sheep, cats and dogs, a milk pail, shears, a leash, gifts, the Blossom Bouquet |
| Blossom Inn | Bernard and Wren Calloway | meals that restore energy; Wren plays fiddle Friday and Saturday nights |
| The Clinic | Dr. Felix Thorne | energy tonics and a daily checkup |
| Brandt Smithy | Otto Brandt and Rowan Hale | sprinklers, swords and armour for the old mine, smelting ore and upgrading tools, fine gifts, the Blossom Pendant |
| Larkin Carpentry | Ivy Larkin (and her brother Pip) | wood, the chicken coop, the barn, a greenhouse, a silo, the cabin extension and the cabin wing |
| The dock | Theo Fairweather | fishing rods and lures, 10 till 3 |
| The Library | Juniper Marsh | books, Pip's schoolroom, and the museum of artifacts from the old mine |
| Mayor's House | Mayor Edmund Pell | festivals, history |
| Rose's Cottage | Granny Rose Applewood | your grandmother's cousin, and pie |
| Amy's Cottage | Amy Hartwell | the beekeeper, who sets the Gazette crossword |
| Rusty's Studio | Rusty Quinn | the seamstress and costume-maker, who puts on the play at the inn |
| Vega's Bakery | Marisol Vega | bread, pancakes, honey cake, pie and chocolate, seven till three |
| Silas's Studio | Silas Reed | the painter |
| The Observatory | Dmitri Orlov | the astronomer, up all night on the bluff |
| Jonah's Cottage | Jonah Brooks | the shepherd, with his flock on the east hill (and Duchess the goat) |
| The Post Office | Clara Ashford (and her son Benji) | the post, and all the news |
| Gus's Boathouse | Gus Pemberton | the old fisherman, Theo's rival |
| Whitlock House | Agnes Whitlock (and her niece Bea) | the retired schoolmistress's roses, and the valley's vet |
| Garrow's Workshop | Nell Garrow | the clockmaker and tinker, who builds machines for your farm, eight till five (shut for lunch) |

Past the woods on the east side of the village is the **east quarter**, a
newer neighbourhood of eight houses along the roads, with its own green.

Everyone keeps a daily schedule. They open their shops, take lunch by the
fountain, fish, read on benches, visit each other, gather at the inn in the
evening and go home to bed. Their routine changes on their day off and on
rainy days. You'll see them walk from place to place.

The village **talks about you**, too: your monster maids (Ember and the
smoke from your cabin window, Bonnie buying six pints of milk), whom
you're courting, the Mine King, the museum, your greenhouse, the golden
monster on your farm and the hen that used to be a goblin.

The **notice board** in the square posts requests (bring someone what they
need for a reward), and your **mailbox** gets letters: birthday reminders,
festival notices and news.

## People

Walk into someone to talk. Their **portrait** appears beside what they say,
and it smiles, blushes, frowns or looks surprised as they talk. Choose a word
from the menu or type one: everyone knows CHAT, GIFT, NAME, JOB, NEWS and FAVOURITE, and
ABOUT... asks what they think of the others, and SQUEEZE PAST asks them to
step aside so you can get by, if they're standing in a doorway. Words in CAPITALS are worth
asking about. Each villager has their own topics, opinions, secrets and
sense of humour.

**Learning what people like.** Every gift gets a reaction (loved, liked,
neutral, disliked or hated), and the game remembers it. Ask a friend
about their **FAVOURITE** once you're on two hearts and they'll tell you
something they love, one new thing a day; at three hearts they'll also
own up to what they can't stand, and at four to what they like.
Villagers sometimes let slip someone else's favourite when you CHAT,
especially family ("Between you and me, Dad adores tomatoes"). Whatever
you've learned shows in the Friends list (F), under *What they like*, and
in the gift menu, where each item is marked with what that person thinks
of it: ♥ loves, ✓ likes, ✗ dislikes, ✗✗ hates.

The village notices what your wand gets up to. When you CHAT, people
sometimes bring up somebody you've changed: the golden statue of Otto, the
hen that used to be Theo, Juniper keeping house at your farm, the tree
that's Wren, the outhouse that's Bernard. They wonder whether that person
likes their new life, and drop a hint they've picked up (singing from your
cabin, a branch that shook at them, a door rattling by itself) that tells
you whether they do. Family use their own names: Wren calls Bernard "Dad."

**Friendship** is counted in hearts, up to ten:

- Talk to someone every day.
- Give gifts, up to two a week each. Everyone has things they love, like,
  dislike and hate. A gift on their birthday counts five times over.
- At certain heart levels a friend shares a **moment** with you: a short scene,
  often with a choice to make. Rowan's wooden fox, Felix's dying lavender,
  Mabel's thieving cat, Pip's treasure hunt, and more.

**Romance.** Rowan, Felix, Theo, Juniper, Wren, Ivy, Amy, Rusty, Marisol, Silas,
Dmitri and Jonah can become more than
friends, whoever your farmer is. Each has four heart scenes leading up to a
confession at eight hearts.

1. Give a **Blossom Bouquet** (Mabel's store) to someone at 8 hearts to go
   steady. Sweethearts can reach 10 hearts and can be asked on a **DATE** in
   the evenings.
2. Have Ivy build a **cabin extension** (3,000g and 150 wood) so there's
   room for two. Overnight she knocks through the cabin's east wall into a
   new bedroom, with your bed, a bookshelf, a fireplace and room for four
   more maids.
3. Give a **Blossom Pendant** (Otto's smithy) to your sweetheart at 10 hearts
   to propose. The wedding is three days later in the square.
4. Your spouse moves into your cabin, still goes to work, and some mornings
   waters the crops or leaves you breakfast.

## Children

Once you've been married a week, your bed offers to **try for a baby**
with your spouse; a baby arrives a fortnight later, in a crib in your
cabin, with a name (give them another if you like). You can have two.

Walk into the crib to cuddle the baby once a day. At two weeks old the
baby is a child, walking about the cabin: play with them once a day (you
feel better for it, +10 energy), chat, or squeeze past. From four weeks
old, on a fine day they play out in the farmyard from ten till four.
Their hearts grow with every cuddle and game, and they're on your friends
list (F). They take after both of you: hair and eyes from one parent or
the other.

**If your wife was a monster maid,** your child takes after her: her
monster's hair colour and eyes, and something more besides. An imp's baby
has two tiny horns and warm hands; a ghost's goes see-through when she
sneezes; a goblin's has the pointiest ears; a golem's is very heavy for
such a little thing. They say things only they would ("Look! Sparks! Mum
showed me!"), and some mornings they get up to something: an imp's child
lights the stove before you're up (+15 energy), a goblin's brings you a
shiny coin (+25g), a skeleton's digs you up an old bone, a golem's carries
in the woodpile, a ghost's leaves a tingle of magic in the air. The
village has things to say about them, too.

## Festivals

| Day | Festival | What to do |
| --- | --- | --- |
| Spring 13 | Apple Blossom Festival, in the square | ask someone with 4+ hearts to DANCE |
| Summer 16 | Lakeside Picnic, on the beach | SHARE food with Bernard for everyone |
| Fall 16 | Harvest Fair, in the square | ENTER your best crop with the Mayor |
| Fall 27 | Lantern Night, in the square, 6 till 11 at night | LIGHT a lantern with a friend (2+ hearts), and ask for a STORY |
| Winter 24 | Long Night Feast, in the square | give a GIFT to your secret friend |

**Lantern Night.** The village sends paper lanterns up over the lake,
and anyone your wand ever made into something else, and turned back,
tells the crowd what it was like: the hen, the outhouse, the armchair,
the golden statue. Each tells it glad or cross, as they took it, and
ends with what they told you the day they changed back. Telling a cross
story out loud lets a little of the grudge go. Everyone else gets the
Mayor's tale of how the lanterns began.

## Keys

| Key | Action |
| --- | --- |
| Arrows / WASD | move; walk into people, doors, beds, the bin and the mailbox (and monsters, in the mine) |
| Space / E | use what you're holding on the square ahead (in the mine, hit what's there) |
| Q / Tab, 1-9 | hold the next tool, or a particular one |
| I | your bag: eat, hold, look |
| Z | wait (or sleep, at home) |
| F | friends and hearts |
| J | diary: calendar, birthdays, festivals, requests, letters |
| M | map of the valley |
| ? | help |
| V / B | sound effects / music |
| + / - | zoom |
| Esc | menu |

**Touch and mouse:** tap a square to walk there, tap next to you to step or
use your tool there, tap yourself to use your tool ahead. Menus are tapped.
**Gamepad** (Linux, Steam Deck): d-pad moves, A uses your tool, B backs out,
X next tool, Y bag, LB wait, RB friends, View map, Start menu.

**Screen size:** the whole window scales to fit, on a desktop or a phone
(Pydroid 3 on Android): text, panel, buttons, map tiles and portraits. Held
upright, a phone puts the side panel under the map and the buttons in rows.
Zoom in and out from the menu, and make the text bigger or smaller.

## Files

- `appleblossomvillage`: the game
- `abv_kivy.py` (yours to make, see above): runs it with Kivy in Pydroid
- `android/` (made by `--build-android`): the Android app's build folder,
  with `build.sh` to build it
- `~/.appleblossomvillage.json`: the saved game (written when you change
  place, sleep and quit)
- `~/.cache/appleblossomvillage/`: cached music

## Licence

MIT; see [LICENSE](LICENSE).
