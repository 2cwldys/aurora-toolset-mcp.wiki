<img src="images/header-Tools.svg" alt="Tools: Every tool the agent has, and what it does" width="100%">

**On this page:** [🔌 Opening, stopping and going on](#-opening-stopping-and-going-on) · [⚡ Whole jobs in one call](#-whole-jobs-in-one-call) · [👀 Seeing](#-seeing) · [🖱️ Clicking and typing](#️-clicking-and-typing) · [🪟 Windows and forms, by name](#-windows-and-forms-by-name) · [🗺️ The area view](#️-the-area-view) · [💾 Saving and checking](#-saving-and-checking) · [⚔️ Gameplay](#️-gameplay) · [📦 Custom content](#-custom-content) · [Looking before anything is made](#looking-before-anything-is-made) · [Nothing new without a look, see rehearsal.py](#nothing-new-without-a-look-see-rehearsalpy) · [📓 Notes and skills](#-notes-and-skills) · [📚 Library](#-library-encounters) · [📚 Library](#-library-helper) · [📚 Library](#-library-levels) · [📚 Library](#-library-loading) · [📚 Library](#-library-memory) · [📚 Library](#-library-monsters) · [📚 Library](#-library-music) · [📚 Library](#-library-nwnx) · [📚 Library](#-library-pictures) · [📚 Library](#-library-portraits) · [📚 Library](#-library-rules) · [📚 Library](#-library-sculpting) · [📚 Library](#-library-sharing) · [📚 Library](#-library-skies) · [📚 Library](#-library-sounds) · [📚 Library](#-library-speech) · [📚 Library](#-library-textures) · [📚 Library](#-library-tilesets)

---

All 130 tools the server gives an agent. You never call them yourself: say what you want, and the agent picks them.

Click a name for the details.

**🔌 Opening, stopping and going on**

| Tool | What it does |
|---|---|
| [`guide`](#guide) | How to do one kind of task |
| [`open_module`](#open_module) | Start the toolset |
| [`fast_mode`](#fast_mode) | Only when the user asks for speed ("quickly", "fast mode", "just get it done") |
| [`mobile_mode`](#mobile_mode) | When the user says they are away from the PC or on their phone |
| [`resume`](#resume) | After a stop |
| [`close_toolset`](#close_toolset) | Close the toolset and answer all its questions about unsaved scripts, areas and the module |

**⚡ Whole jobs in one call**

| Tool | What it does |
|---|---|
| [`place`](#place) | Put things into an area |
| [`furnish`](#furnish) | Furnishes a room that is there already, each piece where it makes sense |
| [`shape_terrain`](#shape_terrain) | Shape the ground |
| [`where_fits`](#where_fits) | Every tile and turn where a feature or building of the tileset fits the saved ground |
| [`find_blueprints`](#find_blueprints) | Names in the palette that contain a word, at once |
| [`set_properties`](#set_properties) | Change settings |
| [`edit_blueprint`](#edit_blueprint) | Change a blueprint of the module, with its copies in the areas, or make one |
| [`color_chart`](#color_chart) | The toolset's chart of 176 colors with their numbers, as they look on what wears them |
| [`new_area`](#new_area) | Make a new area and save it |
| [`write_conversation`](#write_conversation) | A whole conversation, saved and given to its speaker, by name or tag |
| [`link_areas`](#link_areas) | Link two doors or transition triggers both ways, by their tags, save, and check all links of the module |

**👀 Seeing**

| Tool | What it does |
|---|---|
| [`look`](#look) | Picture of the whole toolset |
| [`list_controls`](#list_controls) | Windows, buttons, boxes and lists that Windows can name, with positions as [left, top, right, bottom] |

**🖱️ Clicking and typing**

| Tool | What it does |
|---|---|
| [`click`](#click) | Click |
| [`drag`](#drag) | Drag from (x, y) to (x2, y2) |
| [`scroll`](#scroll) | Turn the mouse wheel over a spot |
| [`type_text`](#type_text) | Type into the focused box |
| [`press_key`](#press_key) | Press a key or combination |
| [`wait`](#wait) | Wait, then return a picture |
| [`do_steps`](#do_steps) | Several steps at once |
| [`write_script`](#write_script) | Replace ALL text in the script tab that is in front |
| [`read_script`](#read_script) | Read any script with line numbers |
| [`look_up`](#look_up) | Stuck or unsure? Looks through all guides, notes, faults, functions, tables and the store at once, and answers with the few lines that matter |
| [`change_script`](#change_script) | Change parts of a script and leave the rest exactly as it is |
| [`make_script`](#make_script) | Write a script |
| [`compile_script`](#compile_script) | Save and compile the script tab that is in front, under this name, and read the compiler's answer |

**🪟 Windows and forms, by name**

| Tool | What it does |
|---|---|
| [`choose_menu`](#choose_menu) | Choose a main menu command by name, such as 'file save', 'area wizard', 'script editor' or 'undo' |
| [`choose_popup`](#choose_popup) | Pick a command by name from the right-click menu that is open now, such as 'Edit Copy' or 'Properties' |
| [`save_preview`](#save_preview) | Save a small, low-quality picture of the toolset for the user, when they ask for one |
| [`clear_previews`](#clear_previews) | Delete all pictures and videos that save_preview and stop_recording made, when the user asks |
| [`start_recording`](#start_recording) | Film the toolset, small, while you go on working, when the user asks for it |
| [`stop_recording`](#stop_recording) | End the video and save it as an animated AVIF, which any browser plays |
| [`read_lists`](#read_lists) | Rows of the trees and lists on screen, such as palettes and the module contents |
| [`choose_item`](#choose_item) | Click a row in a tree or list by its full path from the top, such as ["Terrain", "Water"] |
| [`read_form`](#read_form) | The front window's tabs, text boxes, choices, ticks and buttons, with values and ids for set_field |
| [`set_parameters`](#set_parameters) | In the conversation editor |
| [`pick_color`](#pick_color) | In the open color chart of a creature or item |
| [`choose_file`](#choose_file) | Finish an open Save or Open window, such as for exporting or importing |
| [`read_table`](#read_table) | Rows of a table in the front window, such as skills, feats, spells, variables, portraits or load screens |
| [`choose_cell`](#choose_cell) | Click a table cell |
| [`read_choices`](#read_choices) | What a choice box from read_form offers |
| [`set_field`](#set_field) | Fill in a text box, pick a choice by its exact text, set a tick with 'true' or 'false', a slider with a number, or a color with '#RRGGBB' |
| [`choose_tab`](#choose_tab) | Open a tab of the front window by name, such as 'Statistics' or 'Classes' |
| [`press_button`](#press_button) | Press a button of the front window by its text, such as 'OK' or 'Inventory', or an icon by its name from read_form, such as 'Paint Doors' |
| [`move_camera`](#move_camera) | Move the camera in the open area to see it better |
| [`fit_view`](#fit_view) | Open the area or bring it to the front, look straight down, zoom until the whole saved area is visible, and calibrate, so click_world is ready |

**🗺️ The area view**

| Tool | What it does |
|---|---|
| [`calibrate_view`](#calibrate_view) | Tell the server where the area's four grid corners are in the picture, so click_world can hit exact positions |
| [`click_world`](#click_world) | Click spots in the area with what is chosen in the palette |
| [`list_tilesets`](#list_tilesets) | Every tileset of the game and of the open module's haks, in a line each |
| [`describe_tileset`](#describe_tileset) | What a tileset can do |
| [`describe_tiles`](#describe_tiles) | What the single tiles of a tileset SHOW |
| [`original_areas`](#original_areas) | How the game's own makers used a tileset |
| [`area_map`](#area_map) | The ground of a SAVED area as text maps, north at the top |
| [`review_area`](#review_area) | Look at a SAVED area as a person would, before you call it finished |
| [`list_door_slots`](#list_door_slots) | Where doors can stand in a SAVED area |
| [`verify_terrain`](#verify_terrain) | Check saved terrain |

**💾 Saving and checking**

| Tool | What it does |
|---|---|
| [`save_module`](#save_module) | Save the module and wait until the module file on disk really changes |
| [`update_original`](#update_original) | Replace the user's own module with the saved work from its copy NAME_agent.mod |
| [`inspect_module`](#inspect_module) | Read the saved module |
| [`read_fields`](#read_fields) | Read a saved resource's fields |
| [`verify_field`](#verify_field) | Check one saved value, such as ('module.ifo', 'Mod_OnModLoad', 'my_load') |
| [`verify_script`](#verify_script) | Check that the saved module holds this script as last entered, and that it compiled |
| [`verify_object`](#verify_object) | Check that an object with this tag or resref is in the saved area, optionally near x, y in meters |

**⚔️ Gameplay**

| Tool | What it does |
|---|---|
| [`verify_transitions`](#verify_transitions) | List every door and trigger link between saved areas, and check that each leads to exactly one existing target and that linked doors lead back |
| [`verify_loot`](#verify_loot) | List the containers in a saved area with items, treasure scripts, locks and traps, and check they can work |
| [`inspect_monsters`](#inspect_monsters) | Creatures in a saved area with level, challenge rating and equipped items by slot, plus its encounters |
| [`verify_creature`](#verify_creature) | Check placed creatures with this tag or resref |

**📦 Custom content**

| Tool | What it does |
|---|---|
| [`list_custom_content`](#list_custom_content) | Installed haks, tlks and erfs, and which ones the saved module uses, in priority order |
| [`install_custom_content`](#install_custom_content) | Copy .hak, .tlk, .erf and .bmu from a folder, .zip or file the user named into the game's folders |
| [`look_in_hak`](#look_in_hak) | What an installed hak holds |
| [`read_2da`](#read_2da) | Read a .2da table as the game would use it |
| [`store`](#store) | How OTHER modules, haks, .erf, .2da, .tlk do it |
| [`study_2da`](#study_2da) | Understand a .2da table before you change it |
| [`check_haks`](#check_haks) | Find what is wrong in haks |
| [`merge_2da`](#merge_2da) | Make one table out of the versions of several haks, so that the rows of all of them count, and put it into a hak of your own |
| [`change_2da`](#change_2da) | Change rows of a .2da table or add new ones, and put the whole table into a hak of your own |
| [`make_hak`](#make_hak) | Make a hak of your own, or change one you made |
| [`show_in_game`](#show_in_game) | Haks for the user's own game |
| [`make_release`](#make_release) | Make a module ready for others |
| [`make_person`](#make_person) | A person or monster, from a plain sentence |
| [`make_thing`](#make_thing) | A new placeable, weapon, shield, armor or clothing with a look of its own, from a plain sentence |
| [`make_placeable`](#make_placeable) | Make a new placeable from a 3D model of your own (.glb, made in Blender), in a hak of your own, with walk map, table row and blueprint |
| [`make_item`](#make_item) | Make a new shape for an item from a 3D model (.glb), in a hak of your own |
| [`make_armor`](#make_armor) | Make armor or clothes of a new shape from a 3D model (.glb), in a hak of your own, fitted to both sexes of all six races, slim and heavy, with icons and a blueprint |
| [`armor_pieces`](#armor_pieces) | See every look of one piece of armor with its number, also those of the module's haks |
| [`change_armor`](#change_armor) | Change single pieces of an armor |

**Looking before anything is made**

| Tool | What it does |
|---|---|
| [`preview`](#preview) | Show in the user's browser how it will look in the game, and you one small picture |

**Nothing new without a look, see rehearsal.py**

| Tool | What it does |
|---|---|
| [`make_it`](#make_it) | Make exactly what preview showed, without sending it again, in the open module |
| [`look_at_tags`](#look_at_tags) | What the user tagged on the preview page ("look at my 3rd tag") |
| [`repair_model`](#repair_model) | Look for faults in a 3D model (.glb or .gltf) and repair them in a copy |
| [`study_movements`](#study_movements) | Understand how something moves before you change it |
| [`model_for_blender`](#model_for_blender) | Write a model of the game as a .glb to open in Blender, for size, style and fit |
| [`add_haks`](#add_haks) | Add installed haks to the open module by name, the highest first, save, and check |
| [`verify_custom_content`](#verify_custom_content) | Check that the saved module uses exactly these haks in this order (first wins), and that every file exists |

**📓 Notes and skills**

| Tool | What it does |
|---|---|
| [`save_skill`](#save_skill) | Keep what was just made as a script to repeat |
| [`run_skill`](#run_skill) | Repeat a saved script or skill |
| [`world`](#world) | The palette of the user's world |
| [`prefer`](#prefer) | Remember for all later talks what the user likes, when they say so |
| [`save_note`](#save_note) | Remember one short, lasting fact about the toolset's interface |

**📚 Library: encounters**

| Tool | What it does |
|---|---|
| [`make_encounter`](#make_encounter) | Ambushes, nests and waves of enemies in the user's words |

**📚 Library: helper**

| Tool | What it does |
|---|---|
| [`helper`](#helper) | Give a small, clear job to the local model of this computer while you do the bigger part |
| [`think_tank`](#think_tank) | Ideas from the local model, without credits |

**📚 Library: levels**

| Tool | What it does |
|---|---|
| [`grade`](#grade) | Make an area or some of its rooms fit a level, or tell how hard it is |

**📚 Library: loading**

| Tool | What it does |
|---|---|
| [`loading_screen`](#loading_screen) | What players see while an area loads |

**📚 Library: memory**

| Tool | What it does |
|---|---|
| [`story`](#story) | What was wished, made and decided in the open module, also in earlier talks, and what is still open |

**📚 Library: monsters**

| Tool | What it does |
|---|---|
| [`make_monster`](#make_monster) | Make a new monster, animal or person with a body, movements or sounds of its own, in a hak of your own |

**📚 Library: music**

| Tool | What it does |
|---|---|
| [`make_music`](#make_music) | Music of its own for an area |

**📚 Library: nwnx**

| Tool | What it does |
|---|---|
| [`nwnx_server`](#nwnx_server) | Run a module on a Linux server with NWNX:EE, which adds script functions and events |

**📚 Library: pictures**

| Tool | What it does |
|---|---|
| [`imagine`](#imagine) | Paint how something could look BEFORE you make it, and the user takes one |

**📚 Library: portraits**

| Tool | What it does |
|---|---|
| [`portrait`](#portrait) | Paints somebody's portrait with their own face, clothes and armor, and gives it to them |

**📚 Library: rules**

| Tool | What it does |
|---|---|
| [`make_rule`](#make_rule) | A spell, feat, class or race of your own, from the user's words, complete with scripts |

**📚 Library: sculpting**

| Tool | What it does |
|---|---|
| [`sculpt`](#sculpt) | Model a thing in Blender |

**📚 Library: sharing**

| Tool | What it does |
|---|---|
| [`share_work`](#share_work) | Several people on one module |

**📚 Library: skies**

| Tool | What it does |
|---|---|
| [`make_sky`](#make_sky) | A sky of its own over an area, painted from a sentence |

**📚 Library: sounds**

| Tool | What it does |
|---|---|
| [`find_sounds`](#find_sounds) | Sounds by what one hears, such as "old door creaks", of the game and made here |
| [`make_sound`](#make_sound) | A sound in an area, from a sentence |

**📚 Library: speech**

| Tool | What it does |
|---|---|
| [`give_voice`](#give_voice) | Speaks conversations aloud |

**📚 Library: textures**

| Tool | What it does |
|---|---|
| [`find_textures`](#find_textures) | Find pictures of the game for your models by what they show |
| [`sharpen_textures`](#sharpen_textures) | Make textures 2 or 4 times as large with an AI model, on the user's graphics card, only sharper |

**📚 Library: tilesets**

| Tool | What it does |
|---|---|
| [`change_tileset`](#change_tileset) | Make a new tileset based on an existing one, or change an existing one, in a hak of your own |
| [`study_places`](#study_places) | The difficult places of a tileset, for build_into |
| [`build_into`](#build_into) | Set a building into a difficult place of a tileset (cliff, castle wall, water) as a new building of it in your hak |
| [`make_tileset`](#make_tileset) | Make a new tileset from nothing with the tile maker, check it, and show it |
| [`use_tileset`](#use_tileset) | Put a finished tileset into the open module |

<br>

## 🔌 Opening, stopping and going on

### guide

```python
guide(topic: Topic | str)
```

How to do one kind of task. Read 'start' first; it also lists saved skills and notes. A tool's name gives all about that tool, 'study' the long lessons.

### open_module

```python
open_module(module: str, create: bool = False, attach: bool = False, use_real_mouse: bool = False, back_to: str = '')
```

Start the toolset. module is a path, or a name in the modules folder. Works on a copy called NAME_agent.mod.
back_to="20 minutes" (or "14:30", "last"): puts that copy back to how a backup of then has it.
create=true makes a new, empty module of that name and opens it, when the user wants a new one or named none. Then new_area.
attach=true reconnects to a toolset that already has the copy open.
use_real_mouse=true takes over the user's mouse and keyboard: only when they agreed to it. Normally they keep theirs.

### fast_mode

```python
fast_mode(on: bool)
```

Only when the user asks for speed ("quickly", "fast mode", "just get it done"): for that one request. Pauses become very short and
answers come without pictures; look still gives one. Saving, checks and questions stay. Turn it off when the request is done.

It also ends by itself after three minutes without a step.

### mobile_mode

```python
mobile_mode(on: bool)
```

When the user says they are away from the PC or on their phone: true; when they are back: false. For this session. Each change that was saved then comes with a small picture to
send them, preview also makes a page for the phone, and nothing opens on the PC.

### resume

```python
resume(user_said: str = '')
```

After a stop: asks the user how it goes on. user_said: what they wrote since, letter by letter, never your words.

### close_toolset

```python
close_toolset(keep_changes: bool)
```

Close the toolset and answer all its questions about unsaved scripts, areas and the module: keep_changes=true saves
everything, false throws unsaved work away. Ask the user which, unless they already said. Only when the user wants it
closed or wants another module: otherwise save_module and leave it open for their next request.

## ⚡ Whole jobs in one call

### place

```python
place(area: str, things: list[Thing])
```

QUICKEST way to put things into an area: opens it, places each thing from the palette, saves and checks. kind "building" (the default) is any
feature or group of the tileset: x and y are TILES from the southwest, turns rotates it by quarters counterclockwise. All other kinds: x and y are METERS (a tile
is 10 m). next_to, instead of x and y, puts an object beside something there, by name or tag: {"kind": "placeable", "what": "Barrel", "next_to":
"Well"}. A door goes to the nearest free doorway of a placed building.

### furnish

```python
furnish(area: str, what: str, where: str = '', anew: bool = False)
```

Furnishes a room that is there already, each piece where it makes sense: at the wall, chairs at their table, doorways and ways free. what: a whole room ("a poor
kitchen"), or pieces and their places ("a long table, two statues beside the throne, a chest in the corner, four stools at the bar"). where: "bedroom", "the last chamber", "each cell", a room's number, a thing in it, or "x, y" in meters. What is there stays; anew=true clears it first.

Styles come from the words, the name of the area and what stands there: royal, rich, plain, poor, holy, dark, dwarven, elven, drow, goblin. "no rugs" leaves something out.
Kinds of rooms: dining hall, throne room, kitchen, bedroom, guest room, library, study, classroom, theater, barracks, armory, smithy, temple, crypt, prison, treasury, laboratory, tavern, shop,
storage, council, entrance hall, music room, living room, workshop, stable, camp, lair. area_map lists the rooms with their numbers. Outside, where is needed: a spot or a thing.
New rooms of new_area are furnished already.
A name of the palette works for what, too.

### shape_terrain

```python
shape_terrain(area: str, steps: list[Ground], plan_only: bool = False)
```

QUICKEST way to shape the ground: water, trees and other terrain, hills and cliffs, flat building ground, roads, streams, walls, whole caves and houses. What is impossible changes nothing, and the answer says why. plan_only only shows it. rooms plans chambers, doors and stairs from words, mood and light the light, as in new_area. size makes a finished area larger or smaller.
Example: [{"do": "raise", "box": [6, 4, 9, 7]}, {"do": "path", "what": "Road", "tiles": [<span></span>[0, 2], [7, 5]]}]

A road from low to high ground makes a hill walkable. The toolset strews rocks, bushes and trees at random: clear gives tiles their plainest look, look chooses
what they show. size stands alone or is the first step, and all that is in the area stays.
size: {"do": "size", "what": "20 x 16"} (the old ground stays in the southwest), "20 x 16, the old ground in the middle", "4 more in the west, 2 in the north". The steps
after it count in tiles of the new size, so one call makes room for a harbor and paints it. Smaller: "8 x 8", and "8 x 8, drop what lies outside" if the user said so.
rooms: {"do": "rooms", "what": "a cave with five chambers, one large, a small pool, stairs down in the north", "box": [0, 0, 16, 16]}. Without a box it is the whole
area. It names each room with its number, its middle in meters and the rooms next to it. Words: number and size of rooms, bedroom, kitchen, library, jail, taproom;
lake, chasm, pit, lava, a bridge, tracks, ledges (Underdark); maze, in a row, loops; entrance in the south, stairs up; "over a chasm" for islands with bridges; "plan 2" for another one.
mood: {"do": "mood", "what": "stormy night"}, or "like Old Cave" (an area of this module or of the game's own). light: {"do": "light", "what": "red glow", "room": 3}, a
color, dim or bright, torchlight, lava, mushrooms, moonlight, none; for a box, tiles, or everywhere.
look: what is "ramp" gives a slope the look that can be walked up, if it has one.
clear, look and light without a place are for the whole area.
It is checked against the tileset's own tiles first.
Heights are levels from 0, each a steep step. A path finds its own way, and climbs where the tileset has a ramp.
Look at a plan before you build something larger.

### where_fits

```python
where_fits(area: str, what: str, near: list[int] | None = None)
```

Every tile and turn where a feature or building of the tileset fits the saved ground: free, inside, right terrain and height, matching
roads. Use it for cave mouths, ramps, gates, bridges and large buildings. near: [x, y] of a tile, to list the closest first.

### find_blueprints

```python
find_blueprints(kind: Literal['creature', 'door', 'encounter', 'item', 'merchant', 'placeable', 'sound', 'trigger', 'waypoint'], contains: str)
```

Names in the palette that contain a word, at once: with folder, blueprint name and, for creatures, challenge rating (CR,
their strength). For place: what = the name, or the blueprint name if several have the same name.

### set_properties

```python
set_properties(what: str, values: dict[str, str | int | float | bool] | None = None, wears: list[str] | None = None)
```

QUICKEST way to change settings: finds each one on its tab, fills it in, saves. what is "module", an area such as "millbrook", or a placed object as "millbrook
> ITS_TAG" ("... > CHAIR at 30, 41" is one of several). values by the labels in the window: {"No Rest": true, "Name": "Old Mill", "Tag": "MILL"}. An unknown
label changes nothing and lists all labels. Placed objects are also moved, turned and sized: {"X": 12.5, "Y": 30}, {"Next To": "Well"}, {"Facing": "south"} (or
90, or a name it shall look at), {"Scale": 1.5}. Colors, classes and wears as in edit_blueprint: {"Skin": "red"}, ["armor: black"]. An area is made larger with
{"Size": "20 x 16"}; where players begin: "module", {"Start": "Millbrook at the Well"}.

{"Z": 0.9} lifts a placed object to that height in meters.
An area: {"Size": "4 more in the west"}, with all that is in it, see shape_terrain; {"Mood": "stormy night"}: light, fog, weather, music and sounds from words.
Start: "Millbrook at the Well, facing south", "Old Mill > DOOR_TAG", "Millbrook at 45, 30", or only "Millbrook".

### edit_blueprint

```python
edit_blueprint(name: str, kind: Literal['', 'creature', 'door', 'item', 'merchant', 'placeable', 'sound', 'waypoint'] = '', values: dict[str, str | int | float | bool] | None = None, copy_of: str | None = None, effects: list[Effect] | None = None, remove_effects: list[str] | None = None, wears: list[str] | None = None)
```

QUICKEST way to change a blueprint of the module, with its copies in the areas, or to make one:
copy_of any blueprint, also a standard one. name: its file name or the one people see. values by the labels in its window: {"Item Name": "Frostbite", "Additional Cost": 200}. Items:
effects adds, [{"effect": "Damage Bonus > Cold", "value": "1d6 Damage"}], remove_effects takes away.
COLORS by words, not by repainting: creatures {"Skin": "red", "Hair": "black", "Tattoo": "blue"}; armor, helmets, cloaks {"Color": "black", "Metal 2":
"gold"}; weapons also Glow, Runes, Gem.
Creatures: {"Classes": "Fighter 6, Blackguard 4"} brings hit points, feats, skills and spells. wears dresses them: ["black full plate with gold trim", "left
hand: Torch", "armor: dark red" (dyes what it wears), "no helmet"].

Creatures: skills and feats by name, {"Hide": 8, "Cleave": true}. Creatures and placeables: {"Sounds": "attack: 14, growl; death: 15"}, {"Sounds": "open: 14;
close: creak"}, see find_sounds. More colors: {"Cloth": "dark red"}, {"Blade": "black steel"}.
Weapons: {"Color": "gold", "Glow": "green", "Runes": "glowing blue", "Gem": "ruby"}.

### color_chart

```python
color_chart(what: Literal['skin', 'hair', 'cloth', 'leather', 'tattoo', 'metal1', 'metal2'])
```

The toolset's chart of 176 colors with their numbers, as they look on what wears them. Words such as "dark red" mostly do without it.

### new_area

```python
new_area(name: str, tileset: str = '', width: int = 0, height: int = 0, rooms: str = '', mood: str = '', inside_of: str = '')
```

Make a new area and save it. A clear name is enough: "Castle Dining Hall", "Village School", "Forest Cave". tileset ("Rural", "Castle Interior"; a wrong one lists
them all), width and height in tiles of 10 m (2 to 32): leave out what the user didn't name. rooms plans an inside, with its furniture: "a royal dining hall with two thrones, a
kitchen", "a cave with five chambers, a lake with a bridge, the last one is a prison, a chest in each". mood gives light, fog, weather, music and sounds: "dark, blue mist, dripping water".
inside_of makes what lies behind a door, a cave mouth or stairs, linked both ways: "millbrook > Cave at 3, 4", "old_mine > Stairs Down". The rest then comes by
itself: give only what shall be different.

### write_conversation

```python
write_conversation(name: str, lines: list[dict[str, Any] | str], speaker: str = '')
```

QUICKEST way to a whole conversation, saved and given to its speaker, by name or tag. lines: what they may say first, the first whose condition is true,
so one without comes last. Each line is {"text": .., "replies": [..]}: after an NPC's line the player's choices, after a player's line what
the NPC says next. Optional: "if", "do": scripts that make_script made, no invented names, "if_values", "do_values": their parameters {"name": "value"}, "animation": "Greeting", "quest",
"quest_entry", "sound": "a_wav".
Example: [{"text": "Welcome! A bed?", "replies": [{"text": "Yes.", "replies": [{"text": "Sleep well."}]}, {"text": "No."}]}]

### link_areas

```python
link_areas(area: str, tag: str, to_area: str, to_tag: str)
```

Link two doors or transition triggers both ways, by their tags, save, and check all links of the module. Players
arrive beside a trigger, not in it. Both must be placed, saved, and have unique tags.

## 👀 Seeing

### look

```python
look(region: tuple[int, int, int, int] | None = None)
```

Picture of the whole toolset. Give region [left, top, right, bottom] to enlarge that part; x and y for actions always
refer to the full picture.

### list_controls

```python
list_controls()
```

Windows, buttons, boxes and lists that Windows can name, with positions as [left, top, right, bottom].

## 🖱️ Clicking and typing

### click

```python
click(x: int, y: int, button: Literal['left', 'right', 'middle'] = 'left', count: Literal[1, 2, 3] = 1, held: str | None = None)
```

Click. count=2 double-clicks. held is a modifier such as 'shift' or 'ctrl'.

### drag

```python
drag(x: int, y: int, x2: int, y2: int, button: Literal['left', 'right', 'middle'] = 'left', held: str | None = None)
```

Drag from (x, y) to (x2, y2).

### scroll

```python
scroll(x: int, y: int, direction: Literal['up', 'down', 'left', 'right'], amount: int = 3, held: str | None = None)
```

Turn the mouse wheel over a spot.

### type_text

```python
type_text(text: str)
```

Type into the focused box. For code use write_script.

### press_key

```python
press_key(keys: str, repeat: int = 1)
```

Press a key or combination: 'enter', 'ctrl+s', 'f7', 'num5', 'delete'.

### wait

```python
wait(seconds: float)
```

Wait, then return a picture.

### do_steps

```python
do_steps(steps: list[dict[str, Any]])
```

Several steps at once. Stops at a failure or a word of the user. Whole tools, in fast mode made in one go: [{"tool":"new_area","name":"Inn"},{"tool":"make_person",...}].
Or "action" (click, drag, scroll, type, key, wait, menu, popup, choose, tab, button, cell, field, camera) and its fields, with one picture at the end:
[{"action":"click","x":40,"y":60},{"action":"key","keys":"enter"}].

At the normal pace whole tools are shown first, each as a step of one preview. Not as a step: make_it, open_module, close_toolset, fast_mode, mobile_mode, do_steps and helpers, for what follows depends on
their answer.

### write_script

```python
write_script(name: str, code: str)
```

Replace ALL text in the script tab that is in front. Open the script editor first. name is what the script is or
will be saved as. After saving, verify_script compares the saved script with this text.

### read_script

```python
read_script(name: str, contains: str | None = None, first_line: int = 1)
```

Read any script with line numbers: from the module, else its haks, else the game's own, such as 'nw_c2_default7' or
the include 'nw_i0_generic'. contains shows only the lines with that text and a few around them, such as a function's
name; 'nwscript' holds every engine function. Long scripts come in parts: first_line starts further down.

### look_up

```python
look_up(question: str, where: Literal['all', *reference.PLACES] = 'all', web: bool = False)
```

Stuck or unsure? Looks through all guides, notes, faults, functions, tables and the store at once, and answers with the few lines that matter.
If nothing fits, the user is asked for the web; web=true asks at once.
where: only there, each line with that text, such as "nw_it_torch001"; functions also by plain words.

game: its standard scripts. campaigns: the scripts of all official modules. tables: rows of the .2da tables, or a whole one by its name, such as "armor.2da". utility: Finaldeath's helper functions (MIT license). nwnx: functions for servers. functions: notes, engine functions and constants by name or plain words ("make a creature sit"). read_script then shows a script.

### change_script

```python
change_script(name: str, changes: list[dict[str, str]], save_as: str | None = None)
```

Change parts of a script and leave the rest exactly as it is. Each change is {"old": text that is in the script exactly once, "new": its replacement}, copied
without line numbers. Also for one of the game's own scripts: save_as gives the changed copy another name. Then compile_script.

### make_script

```python
make_script(name: str, code: str)
```

QUICKEST way to write a script: opens the editor, puts in ALL of the code, compiles, saves the module and compares. For a new script,
or to replace one completely; for a few lines use change_script. If it doesn't compile, the answer says why and the editor stays
open: call make_script again with the corrected code.

### compile_script

```python
compile_script(name: str)
```

Save and compile the script tab that is in front, under this name, and read the compiler's answer. Errors come with
their line, the code around it and the likely cause. Use after write_script.

## 🪟 Windows and forms, by name

### choose_menu

```python
choose_menu(command: str)
```

Choose a main menu command by name, such as 'file save', 'area wizard', 'script editor' or 'undo'. An unknown name
lists them all.

### choose_popup

```python
choose_popup(command: str)
```

Pick a command by name from the right-click menu that is open now, such as 'Edit Copy' or 'Properties'.

### save_preview

```python
save_preview(name: str)
```

Save a small, low-quality picture of the toolset for the user, when they ask for one. Returns its path: give it to
them. It is deleted after a day.

### clear_previews

```python
clear_previews()
```

Delete all pictures and videos that save_preview and stop_recording made, when the user asks. Without this they are
deleted after a day, and never more than 20 (50 MB) are kept. To keep one, the user copies it elsewhere.

### start_recording

```python
start_recording(width: int = 1024, frames_per_second: int = 4)
```

Film the toolset, small, while you go on working, when the user asks for it. Up to 5 minutes, until stop_recording.

### stop_recording

```python
stop_recording(name: str)
```

End the video and save it as an animated AVIF, which any browser plays. Returns its path: give it to the user. It
is deleted after a day.

### read_lists

```python
read_lists(under: list[str] | None = None, contains: str | None = None)
```

Rows of the trees and lists on screen, such as palettes and the module contents. Without arguments: the top level.
under gives one branch, such as ["Weapons", "Bladed"]: go down step by step. contains searches everything, which can
take minutes in the item and creature palettes, so use under there.

### choose_item

```python
choose_item(path: list[str], count: Literal[1, 2] = 1, right_click_command: str | None = None, drag_onto: list[int] | None = None, number: int | None = None)
```

Click a row in a tree or list by its full path from the top, such as ["Terrain", "Water"]. count=2 opens it. right_click_command picks from its
right-click menu, such as 'Edit Copy' or 'Properties'. drag_onto=[x, y] drags the row to that spot of the picture, such as an item onto a slot. A name may
end in *. number picks one of several rows with the same name, from the top.

### read_form

```python
read_form()
```

The front window's tabs, text boxes, choices, ticks and buttons, with values and ids for set_field. Most fields
have their label, followed by the toolset's own name for it in brackets, which is unique: set_field and press_button take
either, such as press_button('bBrowseOnClosed') for one of many '...' buttons.

### set_parameters

```python
set_parameters(values: dict[str, str])
```

In the conversation editor: give the script of the selected line its parameters (the Name and Value table under it), on the
tab 'Text Appears When ...' or 'Actions Taken'. Replaces what is there; {} empties it. Choose the script first. The
script reads them with GetScriptParam("name"), always as text.

### pick_color

```python
pick_color(part: str, number: int)
```

In the open color chart of a creature or item: part is Skin, Hair, Leather 1 ... as in its list, number the square,
0 to 175, 16 in a row from the top left. The saved field (such as Color_Hair) holds the same number.

### choose_file

```python
choose_file(name: str, folder: str | None = None, replace: bool = False)
```

Finish an open Save or Open window, such as for exporting or importing: name is the file's name, folder the whole path
of the place the person asked for. Without a folder it stays in the one the window shows. Answers with the full path:
tell it to the person. An existing file is only replaced with replace=true, when the person wants that.

### read_table

```python
read_table(contains: str | None = None, table: str | None = None)
```

Rows of a table in the front window, such as skills, feats, spells, variables, portraits or load screens. contains
keeps rows with that text. table is its name from read_form, needed if there are several.

### choose_cell

```python
choose_cell(row: str, column: str | None = None, value: str | None = None, table: str | None = None, button: Literal['left', 'right'] = 'left', count: Literal[1, 2] = 1)
```

Click a table cell: row is the text of a cell in that row, such as 'Hide', or of several cells if names repeat, such as
'Animate Dead | Spells'. With value, make the
cell hold it: a number, or true and false for ticks. For example choose_cell('Hide', 'Rank', '8') or
choose_cell('Power Attack', 'Assigned', 'true').

### read_choices

```python
read_choices(id: int | str, contains: str | None = None)
```

What a choice box from read_form offers. In very long ones, such as script names, contains is needed and matches the
beginning of the name.

### set_field

```python
set_field(id: int | str, value: str)
```

Fill in a text box, pick a choice by its exact text, set a tick with 'true' or 'false', a slider with a number, or a color with '#RRGGBB'. id is the number from
read_form, or the field's label if only one has it, such as 'OnEnter' or 'Tag', or its name in brackets, such as 'eTag'.

### choose_tab

```python
choose_tab(name: str)
```

Open a tab of the front window by name, such as 'Statistics' or 'Classes'.

### press_button

```python
press_button(text: str, number: int = 1)
```

Press a button of the front window by its text, such as 'OK' or 'Inventory', or an icon by its name from read_form, such
as 'Paint Doors'. number picks among equal texts.

### move_camera

```python
move_camera(move: Literal['left', 'right', 'up', 'down', 'rotate_left', 'rotate_right', 'tilt_down', 'tilt_up', 'zoom_in', 'zoom_out', 'reset'], amount: int = 1)
```

Move the camera in the open area to see it better. amount is the number of small steps. 'reset' looks straight down
again. Afterwards calibrate again before click_world.

### fit_view

```python
fit_view(area: str)
```

Open the area or bring it to the front, look straight down, zoom until the whole saved area is visible, and
calibrate, so click_world is ready.

## 🗺️ The area view

### calibrate_view

```python
calibrate_view(area: str, southwest: Point, southeast: Point, northeast: Point, northwest: Point)
```

Tell the server where the area's four grid corners are in the picture, so click_world can hit exact positions.
Needs the whole grid in view (num5 looks straight down). The area must have been saved once.

### click_world

```python
click_world(spots: list[dict[str, float]], mode: Literal['corner', 'tile', 'meters'], keep_active: bool = False, outline: bool = False, turns: Literal[0, 1, 2, 3] = 0, button: Literal['left', 'right'] = 'left')
```

Click spots in the area with what is chosen in the palette. Each is {"x":..,"y":..} from the southwest, on raised ground also "z" in
meters. mode: 'corner' = grid corners for terrain, 'tile' = center of a tile for buildings, 'meters' = exact place of objects. keep_active: place it again and
again. outline=true: the corners of a trigger or encounter. turns: quarter turns of a building. button "right" lowers the ground with the
Raise/Lower brush.

### list_tilesets

```python
list_tilesets(contains: str = '')
```

Every tileset of the game and of the open module's haks, in a line each: its code such as ttr01, name, indoors or outdoors, kinds of
ground, number of buildings. contains: only those with this word in that line, such as "Water", "indoors" or "castle".

### describe_tileset

```python
describe_tileset(tileset: str, what: str = '', pictures: bool = False)
```

What a tileset can do: which kinds of ground can lie side by side, hills, where roads, streams, walls and corridors can run, and every building with its size, doors and the ground it needs. tileset: its code such as 'ttr01', or its name.
what: only buildings with this word or in this folder, such as "Barn". pictures shows them from above, to choose by look.

### describe_tiles

```python
describe_tiles(tileset: str, what: str = '', pictures: bool = False, note: dict[int, str] | None = None)
```

What the single tiles of a tileset SHOW: trees and how tall, rocks, a pond with reeds, a fallen log, graves, crates, mine timber ... Without what:
everything there is, and on how many tiles. what: the tiles that show it, such as "logs" or "mushrooms"; pictures draws up to 36 of them. The same words
work in shape_terrain's "look".

note: remember for good what you saw on a tile, in a few words about what it is and what it is good for, {131: "hollow log across a path, a hideout"}: later
you find it by these words.

### original_areas

```python
original_areas(tileset: str, show: str = '', contains: str = '')
```

How the game's own makers used a tileset: lists the areas of the original campaigns made with it, by name and size. show = one of these names shows it
from above, with its ground, roads, buildings and furniture. contains: only names with this word, such as "inn". Look at one or two before you design an
area in a tileset you don't know. Nothing is copied.

### area_map

```python
area_map(area: str, picture_too: bool = False, seen_from: Literal['south', 'west', 'north', 'east'] = 'south')
```

The ground of a SAVED area as text maps, north at the top: terrain and height at every corner, the roads, streams and walls tile by tile, its rooms, and its
buildings with their quarter turns counterclockwise. picture_too draws the whole area at an angle, with dots for doors (yellow), creatures (red) and
placeables (white).

### review_area

```python
review_area(area: str, wish: str = '')
```

Look at a SAVED area as a person would, before you call it finished: places and doors nobody can walk to, roads that end in the open, repeated tiles,
empty stretches, more or less than in the game's own areas. With a picture. Fix what isn't meant so, and judge the
picture: is there an entrance, a focal point, a reason for each thing? Is it what the user described? wish: their words; what they name and the area lacks is told, too.

### list_door_slots

```python
list_door_slots(area: str)
```

Where doors can stand in a SAVED area: the exact spots its buildings and walls have for them, in meters for
click_world, the tag of the door already there, and generic=false where the tile dictates the door's look.

### verify_terrain

```python
verify_terrain(area: str, corners: list[dict[str, Any]])
```

Check saved terrain. Each entry is {"x": corner, "y": corner, "terrain": name}, and "height": level if wanted.

## 💾 Saving and checking

### save_module

```python
save_module()
```

Save the module and wait until the module file on disk really changes. Lists what the save
changed.

### update_original

```python
update_original(module: str, user_said: str | None = None)
```

Replace the user's own module with the saved work from its copy NAME_agent.mod; a backup is made first. Call it when a piece of work is finished and saved,
first without user_said: that changes nothing and gives the question for the user, who must have tested the copy. After their yes call it again with user_said =
their own words, never yours. With a file dont_ask.txt of the user the first call replaces it at once. Never make that file.

### inspect_module

```python
inspect_module(name: str | None = None)
```

Read the saved module. No name: areas, scripts and what the latest save changed. With an area's name: what stands
there, with positions in meters. With somebody's name: what they wear, place by place. With a resource such as 'guard.utc' or 'area001.are': its contents. For scripts use
read_script.

### read_fields

```python
read_fields(resource: str, path: str | None = None)
```

Read a saved resource's fields: 'module.ifo' (module settings), 'guard.utc' (creature), 'area001.git' (placed
objects). path digs deeper, such as 'Creature List/0/Tag'.

### verify_field

```python
verify_field(resource: str, path: str, expected: str)
```

Check one saved value, such as ('module.ifo', 'Mod_OnModLoad', 'my_load').

### verify_script

```python
verify_script(name: str)
```

Check that the saved module holds this script as last entered, and that it compiled.

### verify_object

```python
verify_object(area: str, match: str, x: float | None = None, y: float | None = None, tolerance: float = 1.0)
```

Check that an object with this tag or resref is in the saved area, optionally near x, y in meters.

## ⚔️ Gameplay

### verify_transitions

```python
verify_transitions()
```

List every door and trigger link between saved areas, and check that each leads to exactly one existing target and
that linked doors lead back.

### verify_loot

```python
verify_loot(area: str)
```

List the containers in a saved area with items, treasure scripts, locks and traps, and check they can work.

### inspect_monsters

```python
inspect_monsters(area: str)
```

Creatures in a saved area with level, challenge rating and equipped items by slot, plus its encounters.

### verify_creature

```python
verify_creature(area: str, match: str, level: int | None = None, min_cr: float | None = None, max_cr: float | None = None, equipped: dict[str, str] | None = None)
```

Check placed creatures with this tag or resref. equipped maps a slot to an item resref, such as
{"right hand": "nw_wswls001", "chest": "nw_aarcl004"}.

## 📦 Custom content

### list_custom_content

```python
list_custom_content()
```

Installed haks, tlks and erfs, and which ones the saved module uses, in priority order.

### install_custom_content

```python
install_custom_content(source: str, into_module: bool = False)
```

Copy .hak, .tlk, .erf and .bmu from a folder, .zip or file the user named into the game's folders. Then add_haks.
into_module: what an .erf holds comes into the module, too.

A file that is there is never overwritten. Nothing that is in the module is replaced: what has the same name but is something else comes under a free one. With into_module the name of one in the erf folder is enough.
A .tlk is chosen in Module Properties.

### look_in_hak

```python
look_in_hak(hak: str, contains: str = '')
```

What an installed hak holds: its tilesets, which rows its .2da tables change compared with the game, which files of the game it replaces,
and what it fights over with the module's other haks (only the highest one counts). contains: list the files with this in their name.

### read_2da

```python
read_2da(table: str, contains: str = '', rows: list[int] | None = None, columns: list[str] | None = None)
```

Read a .2da table as the game would use it: from the open module's haks in their order, else the game's own. Says where it is from, and
which other haks have a version that loses. contains: only rows with this text. rows: [first, last]. columns: only these.
Example: read_2da("placeables", contains="barrel", columns=["Label", "ModelName"]).

### store

```python
store(do: Literal['look', 'add', 'clear', 'take', 'give'], what: str = '', keep: bool = False)
```

How OTHER modules, haks, .erf, .2da, .tlk do it. add: "Chapter1", a file or folder. look: words, then a NUMBER it gave.
take: "Chapter1 > Old Mill" with all it needs, shown first. give: an area into the store. clear: one or "everything", if asked.

look "Chapter1 > lever door": only in that one; without words: what is in the store. "NUMBER:60" goes on at line 60. keep: a copy, too, for a file that will go away.
take: areas, people, things or scripts, also several, "Chapter1 > Old Mill, Bob", or a NUMBER. A wish goes on with them. What is there already is only named; keep: once more, as a second one.
Only an index is kept, in workspace/store: clear never touches the files themselves. What others made stays theirs: name the source to the user.

### study_2da

```python
study_2da(table: str, row: int | str | None = None)
```

Understand a .2da table before you change it. Without row: what it is for, what each column means and points to, usual values, which tables use its rows,
and where there is room for your own. With row (a number or a name such as "Fireball"): every cell in words, what is broken, what a hak changed, what uses it.

### check_haks

```python
check_haks(hak: str | None = None)
```

Find what is wrong in haks: missing pictures, models and movements, table rows that point to nothing, blueprints without a row, doors without a walk
map, unused files, and what several haks fight over. Without hak: all of the open module, in their order. First of all when something looks white, invisible or wrong, and before you give a hak to anybody.

### merge_2da

```python
merge_2da(tables: list[str], hak: str, haks: list[str] | None = None)
```

Make one table out of the versions of several haks, so that the rows of all of them count, and put it into a hak of your own. Without haks: those of
the open module, the highest first, which also wins where two change the same cell. Then add_haks([hak], on_top=True).

It says which rows clash. Example: merge_2da(["appearance", "placeables"], "my_merged").

### change_2da

```python
change_2da(table: str, changes: list[Row], hak: str)
```

Change rows of a .2da table or add new ones, and put the whole table into a hak of your own; read guide('haks') first. It starts from the version
the module uses now. A hak of others is never changed: give a new name, then add_haks.
Example: change_2da("appearance", [{"row": "new", "copy_of": 6, "set": {"LABEL": "Frost_Giant_King", "WALKDIST": 1.8}}], "my_rules").

### make_hak

```python
make_hak(hak: str, files: list[str] | None = None, remove: list[str] | None = None)
```

Make a hak of your own, or change one you made. files: full paths of files or folders, or "other_hak > plc_x01.mdl"
(ask the user whether its maker allows that). Then add_haks. hak="mill.erf" with names of areas or people: parts for another module.

A hak made by someone else is never changed.
hak="mill.erf": instead an .erf for other modules, files: names of areas, people, things or scripts of this one; all that belongs to them comes along.

### show_in_game

```python
show_in_game(how: Literal['', 'now', 'every module', 'off'] = '', haks: list[str] | None = None)
```

Haks for the user's own game. "now": loose in its folder development, so a running game shows them, and later changes, at once. "every module": always, also on servers (only looks and
sounds). "off": takes all of it away. "": what is there. Without haks: those of the open module that were made here.

What is on the screen already changes when the area loads anew: go out and come back. Tables (.2da) count when the module is loaded anew. What lies in development wins over every module,
every server and the toolset, so use "off" when the user is done. prefer("development", "on") does it with every hak from then on.

### make_release

```python
make_release(version: str = '', about: str = '', leave_out: list[str] | None = None, module: str = '')
```

Make a module ready for others: a folder and a .zip with the module, haks, .tlk, music and so on where players put them, a text for players, and what is missing, broken or private.
Save first. about: some lines for players, else the module's description. leave_out: haks they get elsewhere, such as the CEP. Without version: 1.0, then 1.1. Without module: the open
one.

### make_person

```python
make_person(who: str, name: str = '', area: str = '', x: float | None = None, y: float | None = None, next_to: str = '', hak: str = 'my_things')
```

QUICKEST way to a person or monster, from a plain sentence: "a red skinned tiefling blackguard in black armor with a purplish red
glowing axe", "Old Marta: a fat innkeeper in a brown dress who says 'A bed?'", "two dwarf guards, level 5, in chainmail and red cloaks". Pass on
the user's own words: race, class, levels, head, colors, voice, clothes and weapons come by themselves, the rest gets something that fits. area
with x and y in meters, or next_to, also places it; so does "next to the well" in the sentence. Several people: one in each line. The name of somebody who
is there changes that one, also the placed copies: who="long red hair and a blue dress", name="Marta". Only the name with a place puts another one there.
What they do and how they react, too: "the king sits on the throne", "the guard greets dwarves with 'Hail!'", see guide life. "everybody has something to say" gives a line to all who are silent. Unused words are named.

### make_thing

```python
make_thing(what: str, name: str = '', area: str = '', x: float | None = None, y: float | None = None, next_to: str = '', size: list[float] | None = None, material: str = '', pattern: str = '', trim: str = '', use: Literal['', 'static', 'usable', 'container'] = '', solid: bool | None = None, parts: list[dict[str, Any]] | None = None, hak: str = 'my_things')
```

QUICKEST way to a new placeable, weapon, shield, armor or clothing with a look of its own, from a plain sentence: "a mossy stone altar with glowing blue
runes, 2 m wide", "a gravestone that says 'Here lies Bob'", "spiked black plate", "the Frostguard set: ice blue plate with runes". It goes into your own hak,
the open module and its palette. area with x and y in meters, or next_to, also places it. Several things: one sentence in each line; "Old Chest: a mossy oak chest" gives a name. The same name again changes that thing. Words not
used are named in the answer: say them another way, or use size [wide, deep, high] in meters, material, pattern, trim, use.

trim is the material of bands and frames. use: static, usable or container. A lid or lever moves and sounds, a flame gives light.
parts: a larger thing of your own from several ones, read guide('things') first.
For example also "an oak table with two candles and a book on it", "a black battleaxe with gold trim and a purplish red glow".
Look at the picture: is it what was wanted?

### make_placeable

```python
make_placeable(hak: str, code: str, name: str, model: str, height: float | None = None, use: Literal['static', 'usable', 'container'] = 'static', solid: bool = True, cells: dict[str, str | int | float | None] | None = None, movements: dict[str, dict[str, Any]] | None = None, sounds: str | dict[str, str] | None = None, repair: bool = True)
```

Make a new placeable from a 3D model of your own (.glb, made in Blender), in a hak of your own, with walk map, table row and blueprint; read
guide('models') and guide('make_placeable') first. Simple things: make_thing makes them from a sentence. code: its short file name, such as "my_well". use:
static is scenery, usable reacts to clicks, container holds items. height in meters, else as modeled. Then
add_haks([hak], on_top=True), and place(kind placeable, what = name).

solid false: people walk through. cells: other columns of placeables.2da.
movements: objects of the file turn, slide, glow or fade: idle (all the time), open (from closed to open), switch (from off to on), on (a loop while on):
{"open": {"seconds": 0.7, "parts": {"lid": [-105, 0, 0]}}}: degrees around Blender's x, y, z and the object's origin, or rows of [time, x, y, z]. Or
keyframed in Blender, with those names.
sounds: "chest_large", or {"open": "a.wav", "use": "growl", "like": "lever"}.
Faults of the model are repaired, and the answer says which; repair=false leaves them.
Look at the pictures in the answer.

### make_item

```python
make_item(hak: str, code: str, name: str, model: str, base: str, height: float | None = None, colors: dict[str, int | str] | None = None, description: str | None = None, icon_view: list[float] | None = None, repair: bool = True)
```

Make a new shape for an item from a 3D model (.glb), in a hak of your own: in the hand, on the body, on the ground, its icon and a blueprint; read
guide('models') and guide('make_item') first (only another color or a shape of the game: edit_blueprint; a weapon from a sentence: make_thing). base: a
base item such as longsword, smallshield, helmet, miscmedium, amulet: it decides damage, slot and size of the icon. Then add_haks([hak], on_top=True);
edit_blueprint gives it magic.

height in meters, else as modeled. Shields, weapons: the grip is the origin. Materials named metal1, metal2, cloth1, cloth2, leather1 or leather2 take the
item's colors on a helmet: colors {"metal1": "black"}.
icon_view: [turn, tilt] in degrees, if the icon should show it from another side.
A helmet covers the whole head and is closed on all sides, since the game takes the head away under it: open ones are refused. Faults of the model are
repaired, and the answer says which; repair=false leaves them.

### make_armor

```python
make_armor(hak: str, code: str, name: str, model: str, armor_class: int = 5, colors: dict[str, int | str] | None = None, model_woman: str | None = None, over: str | None = None, description: str | None = None, repair: bool = True)
```

Make armor or clothes of a new shape from a 3D model (.glb), in a hak of your own, fitted to both sexes of all six races, slim and heavy, with icons and
a blueprint; read guide('models') and guide('make_armor') first (only other colors: edit_blueprint; other pieces of the game: change_armor). Model it around
the figure from model_for_blender("man"). armor_class 0 to 8. Then add_haks([hak], on_top=True).

The name of every object begins with its part: chest, neck, belt, pelvis, and with l or r at the end sho, bicep, fore, hand, leg, shin, foot (shol, bicepr,
...). Parts that you leave out stay as on over, the file name of an armor of the game.
Materials named metal1, metal2, cloth1, cloth2, leather1, leather2 take the item's colors: colors {"metal1": "black"}. model_woman: one of its own for
women. Faults of the model are repaired, and the answer says which; repair=false leaves them.

### armor_pieces

```python
armor_pieces(piece: Literal['neck', 'torso', 'belt', 'pelvis', 'shoulder', 'bicep', 'forearm', 'hand', 'thighs', 'shins', 'feet', 'robe'], woman: bool = False)
```

See every look of one piece of armor with its number, also those of the module's haks. Armor in this game is put together from these pieces,
and each can be changed alone. For a torso also its armor class. Then change_armor.

### change_armor

```python
change_armor(name: str, pieces: dict[str, int], copy_of: str | None = None, values: dict[str, str | int | float | bool] | None = None)
```

QUICKEST way to change single pieces of an armor: shoulder pads, torso, biceps, forearms, hands, belt, pelvis, thighs, shins, feet, neck, robe. pieces
{"shoulders": 14, "left hand": 5, "torso": 30}: numbers from armor_pieces; without left or right it is both. name: file name of the blueprint; copy_of starts a
new one from any armor. values as in edit_blueprint. The torso decides the armor class. New pieces of your own: make_armor.

## Looking before anything is made

### preview

```python
preview(what: str = '', name: str = '', area: str = '', tileset: str = '', size: list[int] | None = None, steps: list[dict[str, Any]] | None = None, things: list[dict[str, Any]] | None = None, number: int = 0, tool: str = '', values: dict[str, Any] | None = None, wait: int = 0, drop: str = '')
```

Show in the user's browser how it will look in the game, and you one small picture. Nothing is made. The tools show what is new by themselves like this: go on as if it was there, all of
a wish is one preview, and make_it makes it after the user's yes. This is for the rest:
drop: takes steps of preview number out again: "3", "2-4" or "all".
area "NAME > DOOR" or "NAME > x, y, north" (meters): what a player sees there, "NAME > sky": looking up, "NAME > way in", "NAME > heart": the finished scene.
what: the sentence for make_person or make_thing, with name as there; each line is one of them, side by side. Or the name of anything: creature,
placeable, item, door, model, area, tileset, building of tileset, or what the list on the page has: "conversation Ann (mill.dlg)".
area with steps as in shape_terrain and things as in place: a plan; a new area: also tileset and size [wide, high] in tiles. number: go on with that plan; alone: shows it again.
tool with values: what that tool would make. wait: at most so many seconds for the user's answer.

tool is one of new_area, furnish, make_placeable, make_item, make_armor, make_monster, change_armor, edit_blueprint,
change_tileset or build_into. The others show it by themselves, except in fast mode. What only looks (area_map, review_area, find_blueprints, the verify tools) sees the module as it will be.

## Nothing new without a look, see rehearsal.py

### make_it

```python
make_it(number: int = 0, area: str = '', x: float | None = None, y: float | None = None, next_to: str = '', user_said: str = '')
```

Make exactly what preview showed, without sending it again, in the open module. area with x and y in meters, or next_to, also places it.
number: of an earlier preview, else the last. Only after the user's yes, by the page's button or in the chat.
user_said: their own words then, never yours.

### look_at_tags

```python
look_at_tags(number: int = 0, from_phone: str = '')
```

What the user tagged on the preview page ("look at my 3rd tag"): for each numbered flag what it stands on, where that is in meters, what they wrote on it, and a
picture. "tag 3" is then also a place for next_to, where, facing and what in the other tools.

from_phone: the user can also set tags on the page for the phone. That page can't reach this computer, so hand over what its store says (db_list(slug, "tags"), all of it) or the line
"Phone tags ...", "Phone wishes ..." or "Phone leaves out ..." that the user pasted.

### repair_model

```python
repair_model(model: str, triangles: int | None = None, from_below: bool = False)
```

Look for faults in a 3D model (.glb or .gltf) and repair them in a copy: faces that look inwards or flicker, gaps, holes, stray bits, too many triangles
(triangles: so many at most), pictures that are missing, stretched or with a seam. "left for you" in the answer is what only you can decide. The make_ tools and
build_into do this by themselves; use it to look closer. from_below: also seen from below.

Your file stays as it is. The copy keeps objects, origins, bones and movements. It also finds missing normals, and painted corners, which the game doesn't
show.

### study_movements

```python
study_movements(what: str, movements: list[str] | None = None)
```

Understand how something moves before you change it: every movement of a creature ("Troll"), a placeable or any other model: its length,
the moment of the blow and of the steps, which parts turn how far, and a film strip. movements: ["attack", "cwalk"]: these in full.

### model_for_blender

```python
model_for_blender(what: str)
```

Write a model of the game as a .glb to open in Blender, for size, style and fit: "man" or "woman" is the body to model armor and helmets around,
a creature such as "Troll" comes with its bones to model a monster around, else the name of a model, such as "plc_a02". Only to compare and measure: the
game's models belong to its makers.

### add_haks

```python
add_haks(haks: list[str], on_top: bool = False)
```

Add installed haks to the open module by name, the highest first, save, and check. They go below the ones it already
uses, or above them with on_top: the higher one wins if both have the same file.

What you made before its hak was in the module goes into the module itself with that, where edit_blueprint finds it. After you renewed a hak that the module
has, and opened the module again, it does the same, and brings new blueprints into the palette.
A tileset in one of them can then be used with new_area, a blueprint with place.

### verify_custom_content

```python
verify_custom_content(haks: list[str], tlk: str | None = None)
```

Check that the saved module uses exactly these haks in this order (first wins), and that every file exists.

## 📓 Notes and skills

### save_skill

```python
save_skill(name: str, description: str, first_action: int = 0, last_action: int = 0, params: dict[str, str] | None = None, calls: list[int] | None = None)
```

Keep what was just made as a script to repeat. Without calls: lists them. params {"where": "the well"}: words to change. first_action to last_action: clicks.

It is one file in workspace/scripts, for any module, and it can be given to others. calls: the numbers of the list, without wrong turns. They are kept as they were said, "two guards in chainmail", so they fit
the world they are repeated in. What an earlier call made, such as the area, is asked for by name. For clicks, params holds the exact values that were typed: start from a state that is easy to return to.

### run_skill

```python
run_skill(name: str, args: dict[str, str] | None = None, start: int = 1)
```

Repeat a saved script or skill. args fills in its names.

guide('start') lists them. A script is checked whole and shown first, then make_it runs it. start: go on at this step after one that failed. A skill is made of recorded clicks: it stops if the windows don't
match what was learned.

### world

```python
world(says: str = '', region: str = '')
```

The palette of the user's world: theme, light, colors, people, level, what never belongs there. Keep what they say of all of it, in their words, a line each: "a cold northern
kingdom", "guards wear black", "no elves", "forget the elves". Tools take from it what a wish leaves open. Empty tells it. region: only areas called so.

### prefer

```python
prefer(what: str, choice: str)
```

Remember for all later talks what the user likes, when they say so. preview: "browser" (the page opens by itself), "address" (you only tell where it is),
"off" (only small pictures in the chat). yes: "button" (only clicks count).

### save_note

```python
save_note(text: str)
```

Remember one short, lasting fact about the toolset's interface.

## 📚 Library: encounters

### make_encounter

```python
make_encounter(area: str, what: str)
```

Ambushes, nests and waves of enemies in the user's words: who, where, when. "four bandits at the bridge, two archers behind the rocks, only at night, comes back after 10 minutes". Then "make it harder", "add two wolves to the
ambush", "which are there?", "remove it".

## 📚 Library: helper

### helper

```python
helper(task: str = '', area: str = '', number: int = 0, stop: bool = False, user_said: str = '')
```

Give a small, clear job to the local model of this computer while you do the bigger part: helper(task="four drunken sailors at the tables", area="The Rusty Anchor"). It costs no credits.
It answers at once. helper(1) waits for it and tells what it made, helper(1, task="...") tells it more, stop ends it, helper() lists all. Only if the user wants that: guide("helper").

area: the only one that it may change, or several with commas. A new area gets just this name. Without one it may change any: for looking something up.
task: whole sentences, as you would tell somebody who sees nothing of this talk: who, what, where, how many, and what shall stay as it is.
All it makes is shown only, in the open preview, together with your own steps. You look at it, and the user says yes to all of it.

### think_tank

```python
think_tank(about: str, area: str = '', user_said: str = '')
```

Ideas from the local model, without credits: "five ideas for the smugglers' cave", "what could go wrong in this quest?", "ten names for dwarven smiths", "rumors for the inn".

area: for something that shall happen in this one. It then knows who and what is there.
Several short rounds with different roles, then the best of it, checked against the user's world. It takes up to a minute. They are suggestions: you decide, and say whose ideas they were.

## 📚 Library: levels

### grade

```python
grade(area: str, what: str = 'how hard is it?')
```

Make an area or some of its rooms fit a level, or tell how hard it is: "make this fit for a level 5 party of four, but the last chamber for level 8", "harder from chamber to chamber, level
3 to 8", "better loot, the chest at the back is the best one", "fill the chests again after 20 minutes", "three traps in the first chamber and one on the chest, no gas", "how hard is it?".
"leave the altar as it is", "also the goblins" who stood there before.

## 📚 Library: loading

### loading_screen

```python
loading_screen(area: str, how: str = '', picture: str = '', hak: str = 'my_things')
```

What players see while an area loads: a view of the area itself, in a frame like the game's own. area: a name, several with commas, or "everywhere".
how: "of the throne", "by night", "without people", "with the monsters", "closer", "darker", "like an old painting", "sepia", "with its name", "without frame"; "the game's own" takes it back.
picture: a file of the user's instead, or one of the game's, such as "Castle03".

## 📚 Library: memory

### story

```python
story(ask: str = '', keep: str = '')
```

What was wished, made and decided in the open module, also in earlier talks, and what is still open. ask: only what is about these words: "cellar". keep: what the user decided, in their words.

keep="the cellar comes later" is told in each talk that opens this module, until keep="forget the cellar". It is for this module and what shall become of it. How all of their world looks and who lives
there belongs into world(), and what they like everywhere into prefer.
keep="wish: a dining hall with the king and his loyal servants" puts the user's own words above what was just made, or above what you make next. What is made is written down by itself.

## 📚 Library: monsters

### make_monster

```python
make_monster(hak: str, code: str, name: str, moves_like: str = '', model: str | None = None, size: float = 1.0, description: str | None = None, textures: dict[str, str] | None = None, movements: dict[str, dict[str, Any]] | None = None, movements_file: str | None = None, sounds: dict[str, str | list[str]] | None = None, cells: dict[str, str | int | float | None] | None = None, repair: bool = True)
```

Make a new monster, animal or person with a body, movements or sounds of its own, in a hak of your own; read guide('new_monsters') first
(colors of skin, hair and clothes: edit_blueprint). moves_like: the creature of the game whose bones, movements and abilities it gets, such as "Troll". model: a
.glb modeled around model_for_blender of that creature; without it it keeps that body, and textures {"all": "#5a9ad0"} repaint it. size 0.5: half as large. It
comes into the open module by itself; then place(kind creature, what = name).

model: in the same pose as that creature. textures: single ones, too: {"c_troll": "ice.png"}. It gets a row in appearance.2da, a portrait and a blueprint. The model needs no rigging: an object named after a bone moves only with that one, all others
bend like skin.
movements: that creature's own, changed: {"idle": {"seconds": 4, "bones": {"torso_g": [<span></span>[0,0,0,0], [2,20,0,0], [4,0,0,0]]}}}: rows of time, degrees of
nodding forward, leaning right, turning left. Or keyframed in Blender on the empties bone_...: movements_file, or in model.
sounds: {"attack": ["growl", "roar.wav"], "death": "moan", "like": "Wolf"}: files (.wav, .mp3), voices made here (growl, roar, grunt, screech, hiss, moan,
squeal, rumble, chitter), or another creature's.
Without moves_like it is the creature that comes nearest to its name.
cells: other columns of appearance.2da. It is checked to be compatible with the creature it moves like. Faults of the model are repaired, and the answer
says which; repair=false leaves them.

## 📚 Library: music

### make_music

```python
make_music(what: str, area: str = '', hak: str = 'my_things')
```

Music of its own for an area: "a merry tavern dance with a fiddle", "by night: a quiet lute", or a file of the user's.

Several at once: "by day a merry dance, by night a quiet lute, and war drums in a fight". What can be said: the kind of place or scene, sad, merry, slow, fast, who plays (lute, harp, flute, fiddle, horns, choir,
organ, bagpipe, drums ..), without somebody, "two minutes long", "without a pause". Then for the same area: "another one", "slower by night", "with a flute" change what plays there; "the game's own" takes it back.
area: a name, several with commas, or "everywhere"; without it the music is only made. A file: its whole path, .mp3 or .wav, "C:/music/inn.mp3, by night".
One of the game's pieces without a word about who plays: shape_terrain with "mood".

## 📚 Library: nwnx

### nwnx_server

```python
nwnx_server(what: str, module: str = '')
```

Run a module on a Linux server with NWNX:EE, which adds script functions and events. what, in the user's words: "run my module for 20 players, port 5122, called \"Old Harbor\"", "stop",
"what went wrong", "get the includes", "check my scripts", "which function renames players?", "when a player drops an item". Read guide('nwnx') before you write such a script.
Without module: the open one.

## 📚 Library: pictures

### imagine

```python
imagine(what: str = '', like: str = '', place: str = '', different: str = '', many: int = 3, take: int = 0)
```

Paint how something could look BEFORE you make it, and the user takes one: imagine("a dwarven war hammer with glowing runes"). Then build after that. Only if image help is on: guide("pictures").

what: ALL of the user's words for it: a weapon, armor, a thing, a creature, a building, a room, a landscape, a sign.
like: what it goes by: a picture file of the user's, the name of a thing, creature or model of the game ("Chest"), or an area of the open module, for its build and proportions.
place: where it belongs, the name of a tileset or words: "Drow Interior", "a snowy pass".
different: what the user wants otherwise than on the last pictures, in their words.
take: the number of the one that they took, if they said it in the chat.
The answer says in numbers and words what is on the picture, also for a model that sees none.

## 📚 Library: portraits

### portrait

```python
portrait(of: str, how: str = '', picture: str = '', hak: str = 'my_things')
```

Paints somebody's portrait with their own face, clothes and armor, and gives it to them: players see it when they talk to them. For people who are in the module;
for a new one say it in make_person: "an old smith with a portrait of his own".

of: a name, several with commas, "everybody in Royal Hall", or "everybody". Of a crowd each gets the picture of their own face.
how: "closer", "to the waist", "whole body", "without helmet", "from the front", "looks to the right", "on dark red". picture: a file of the user's to take instead.

## 📚 Library: rules

### make_rule

```python
make_rule(what: str, name: str = '', hak: str = 'my_things')
```

QUICKEST way to a spell, feat, class or race of your own, from the user's words, complete with scripts: "Ice Burst: a ball of blue fire,
wizard 3, 5d6 cold damage, reflex half", "a storm knight: a class like a fighter with lightning powers", "a race of frost dwarves, +2 constitution". Several: one in
each line. preview shows it first.

name: a spell made here, to change it: "8d6 and green". A feat, class or race is said again as a whole, under the same name.
Then people can have it: make_person("a frost dwarf storm knight, level 8, who knows Ice Burst").

## 📚 Library: sculpting

### sculpt

```python
sculpt(name: str = '', steps: list[str] | str = '', begin: str = '', look_at: str = '')
```

Model a thing in Blender. name: ALL of the user's words for it, as they were said, and NO steps: name="a wooden signpost with a skull on top and rusty fittings". The steps are made of these words, on the nearest thing of the game. The answer
shows it, and names what was LEFT OUT because the game has no such thing or no place for it: tell the user, and add no ideas of your own. With its place in the words ("a crypt with a stone coffin") it is brought there at once, else: make_thing("sculpted NAME", area=...).

steps: only for a change of it that the user asks for (name: as the answer calls it), or to build what the game has nothing like, the largest piece first. One sentence each, NAME is a piece:
"add a cylinder called body, 0.5 m across, 1.2 m high, green glass", "add a ring around the top of the NAME, bronze", "add four legs under the corners of the NAME, 0.1 x 0.1 x 0.2 m, oak", "add 8 spikes in a circle around the NAME, steel",
"add a spear in the right hand", "round the edges of the NAME by 2 cm", "bend the top of the NAME forward", "bend the NAME 40 degrees to the left", "twist the NAME 90 degrees", "taper the top of the NAME to 60%",
"hollow out the NAME, walls 4 cm, open on top", "cut off the top 0.1 m of the NAME", "make the NAME 0.8 m wide", "make the NAME round", "add two cracks to the NAME", "move the NAME 0.1 m up", "tilt the NAME 20 degrees to the back",
"repeat the NAME 3 times to the right, 0.5 m apart", "mirror the NAME from left to right", "paint the NAME dark red leather", "paint the bands brass", "the lid opens at the back", "the wheel turns", "undo".
begin: only to choose it yourself: a blueprint or name of the game ("plc_chest2"), a .glb file, or a sentence for make_thing; "?" shows the three nearest things of the game; "from scratch" only if the user wants no original.
look_at: "back", "top", or a piece by its name, for another picture.

## 📚 Library: sharing

### share_work

```python
share_work(what: str)
```

Several people on one module: "pack the harbor for Anna", "take in bens.zip", "I work on the harbor".

pack: areas, people, things, scripts, conversations by name, several with commas, "all since yesterday", "all since the last pack" or "everything". All they need comes along, also rows, models and texts
of the user's own haks. The answer says what is missing, and what others made: the user has to ask them before it goes on to somebody.
take in: the file of another. It is shown first, and nothing of the user's is replaced without their word. What only they changed comes in, what both changed is asked with a number, both sides beside each
other: ask the user, then call it once more with their answer, "take in bens.zip: his for 1 and 3, mine for the rest". What nobody decides stays as the user has it.
"I work on the harbor", "the harbor is done", "who works where": a small list in the folder that all of them share, prefer("shared folder", ...). Whoever changes something there is told about it.
Names, tags and numbers that both used for different things get out of each other's way by themselves. If both take in the other's pack, both have the same in the end.

## 📚 Library: skies

### make_sky

```python
make_sky(what: str, area: str = '', hak: str = 'my_things')
```

A sky of its own over an area, painted from a sentence: "a red evening sky with two moons", "a storm over the harbor with lightning".

What can be said: morning, day, evening or night, or several: "by day blue with small clouds, by night northern lights"; colors of the sky, the clouds, the stars and the moons; how many moons, planets (with rings),
comets, suns; an eclipse, the milky way, falling stars, a rainbow; clouds, storm, rain, snow, mist; what stands on the horizon: hills, mountains, woods, the sea, a desert, a town, a village, a castle, a volcano.
The area gets the light, the mist and the weather that belong to it; "only the sky" leaves them, "keep the light" that alone. Then for the same area: "with three moons", "darker", "without clouds", "another one" change it.
"the game's own, a storm" or "no sky" takes it away.
area: a name, several with commas, or "everywhere"; without it the sky is only painted. Skies of the game without anything special: shape_terrain with "mood".

## 📚 Library: sounds

### find_sounds

```python
find_sounds(words: str, where: Literal['', 'game', 'made', 'online'] = '', wait: int = 0)
```

Sounds by what one hears, such as "old door creaks", of the game and made here; where="online": free ones from the internet, if the user likes none of these or prefers those.
The page plays them, and the user takes one there: wait up to so many seconds for it, or go on and hear it later. What a line begins with is what make_sound,
make_placeable, make_monster and edit_blueprint take. 14.2 is the second part of 14.

### make_sound

```python
make_sound(what: str, sounds: list[str] | None = None, name: str = '', area: str = '', x: float | None = None, y: float | None = None, next_to: str = '', hak: str = 'my_things')
```

QUICKEST way to a sound in an area, from a sentence: "a waterfall, heard 30 m far, next to the mill", "crows now and then by day, everywhere", "whispers around the tomb at
night, quietly, every 20 to 40 seconds", "a deep bell for scripts". What is not said gets what fits. sounds: from find_sounds, such as ["14.2", "as_an_crow1"], or .wav
and .mp3 files; without them the best there is. area with x and y in meters, or next_to, also places it.

The same name again changes it, also the placed ones, and only what is said: "quieter, heard 8 m far". How it goes: on and on, now and then, every 20 to 40 seconds, once or for
scripts. When: by day, at night, at dawn, in the evening, from 20 to 5 o'clock. Where: everywhere, heard 30 m far, around something. How loud: loud, quietly, very quietly.
Several sounds play in turn, by chance. One that ends is made into a loop for "on and on". Several sentences: one in each line, without sounds.
For scripts: PlaySound("code") by a creature or a thing, or SoundObjectPlay(GetObjectByTag("TAG")) and SoundObjectStop for one that is placed.
What creatures and placeables sound like: edit_blueprint with {"Sounds": "attack: 14, growl; death: 15"} or {"Sounds": "open: 14; close: creak"}.

## 📚 Library: speech

### give_voice

```python
give_voice(who: str, area: str = '', hak: str = 'my_things')
```

Speaks conversations aloud: "the king", "Marta: older".

"the king and his servants": each person gets a voice that fits them. One sentence in each line, also "everybody", "voice 2 for Marta". Whom you name must have a conversation; all that they say in it is spoken, brackets and *gestures* aren't: [whispers], [shouts], [laughs], [sad], [tired] tell how it is said. "the guard whispers 'Halt!'" is for one line.
What can be said of a voice: old, young, child, deep, high, gruff, gentle, slow, quick, a dwarf, a giant, a ghost, a man, a woman, and older, younger, deeper, higher, rougher, slower, faster than now.
The voice stays with the person. Call it again after their conversation has changed: only new lines are spoken. "Marta: silent" takes it away, and "say Xvim as Zvim" teaches a name for good.
A line that has a sound of the user's own keeps it, unless you add "instead of their own". area: only those who stand there.

## 📚 Library: textures

### find_textures

```python
find_textures(what: str = '', tileset: str | None = None, write: list[str] | None = None)
```

Find pictures of the game for your models by what they show: "dark oak planks", "rusty iron", "church window", "ivy"; also by file name, "ttr01_wood*". The
answer has a numbered sheet of them, best first, their names, and how many meters one covers. In Blender call the material game:NAME, such as game:tcn01_wood05,
and lay it at that scale: the make_ tools and build_into then use the game's own picture.

tileset: only pictures that it uses, so that something new matches its houses; without what, those it uses most. write: names to get as .png files, to see
them in Blender, too.

### sharpen_textures

```python
sharpen_textures(what: list[str], hak: str | None = None, times: Literal[2, 4] = 4, largest: Literal[512, 1024, 2048] = 1024)
```

Make textures 2 or 4 times as large with an AI model, on the user's graphics card, only sharper. what: a model ("c_troll", "Ogre"), a picture, "wswls_*",
"tileset:tcn01", "hak:my_things" (all you made there), or "all faces", "all armor", "all weapons" and so on. A long job stops after a minute and says how
long the rest takes: tell the user, and call it again. Then add_haks([hak], on_top=True).

Colors, pattern, seams and dye colors stay the same.
what: also "pmh0_head001", "tcn01_roof01", "all monsters", "all placeables", "all tilesets".
They go into your hak under the same names, so everything that uses them gets sharp, and the originals stay. Without hak: as .png, to paint on or to use in
Blender. largest: pixels of a side. Look at the picture: old, new, and both from near.

## 📚 Library: tilesets

### change_tileset

```python
change_tileset(base: str, hak: str, add: list[Added] | None = None, hide: list[str] | None = None, code: str | None = None, title: str | None = None, pictures: dict[str, str | list[float]] | None = None)
```

Make a new tileset based on an existing one, or change an existing one, in a hak of your own; read guide('tilesets') and guide('change_tileset') first. add:
buildings from other tilesets. hide: buildings to take out of the palette. pictures: a new look for the ground. With code (3 to 8 letters and digits) and title
it becomes a new tileset, else the base gets the change, in this module only. Then add_haks([hak], on_top=True).

add: [{"from": "village_green", "what": ["Cottage"], "ground": {"Floor": "Grass"}}]. pictures: {"ttr01_grass02": [1.3, 0.8, 0.4]} to tint it red, green, blue, or a
picture file. code: such as "myr01". from is a hak made with make_tileset, an installed hak, or a tileset's code; without what it adds all; ground only if the base has no such ground.
Buildings from the tile maker get the ground around them and the base's own roofs, plaster, brick, stone and wood, so that they look like its houses;
"blend": false keeps their own look, and "blend": {"ztf10_m5": "ttr01_roof02", "ztf10_m1": null} decides for single pictures (the answer names them).
If the base itself gets the change, its areas stay as they are and can use the new buildings.

### study_places

```python
study_places(tileset: str, place: str | None = None, wide: int = 1, front: int = 0, behind: int = 0)
```

The difficult places of a tileset, for build_into: in a cliff, against a castle or city wall, at or in the water, over a road or bridge.
Without place: every kind it has. With place, such as "cliff", "Goodcastle", "Water beside Grass" or the number of a tile: its heights, its steep face or wall,
and a .glb of it to model the building around in Blender.

It also names the pictures there and of the tileset's houses, and shows how it looks. wide: so many tiles side by side; front, behind: rows of open ground
before and after it.

### build_into

```python
build_into(base: str, hak: str, name: str, place: str, model: str, wide: int = 1, front: int = 0, behind: int = 0, doors: list[Doorway] | None = None, at: tuple[float, float, float] = (0, 0, 0), turn: float = 0, foundation: bool | str = True, keep_all: bool = False, code: str | None = None, title: str | None = None, repair: bool = True)
```

Set a building into a difficult place of a tileset (cliff, castle wall, water) as a new building of it in your hak; first
study_places, guide('tilesets') and guide('build_into'). model: a .glb modeled around the place, or a model of the game; at and turn (degrees) move it.
place, wide, front, behind as in study_places. Then add_haks([hak], on_top=True), and
where_fits and place like any building.

Objects of the .glb with these names are help and not seen: "door..." a thin box where the game's door stands; "cut..." a box in which the rock, wall or
ground is taken away; "walk_wood...", "walk_stone..." a floor, ramp or steps people walk on; "block..." where nobody gets through.
Where the ground falls away under the walls a foundation goes down to it (foundation: false, or a picture's name). Faults of the model are repaired. The
answer checks doors and paths. The same name again renews it. code and title: a new tileset, else the base gets it in this module only.
The picture in the answer shows green where people can walk.

### make_tileset

```python
make_tileset(design: dict[str, Any], files: dict[str, str] | None = None, repair: bool = True)
```

Make a new tileset from nothing with the tile maker, check it, and show it. Read guide('tilesets') and guide('make_tileset') first. design is its
tileset.json; files: models and pictures to use, {"art/house.glb": "house.glb"}. Then use_tileset.

What you leave out of design comes from a neutral starter, or from the tileset with the same prefix if you change one. Example: {"name": "Red Desert",
"description": "Sand and ruins", "interior": false, "floorSurface": "Sand", "features": [{"name": "House", "strref": 63344, "size": [1, 1], "parts":
[{"shape": "model", "file": "art/house.glb"}], "doors": [{"part": 0, "side": "S"}]}]}. Faults of the models are repaired, and materials called game:NAME
work here, too.

### use_tileset

```python
use_tileset(name: str)
```

Put a finished tileset into the open module: copies its .hak to the game's hak folder, adds it to the module, saves and checks. The
toolset then builds the whole module again, which can take minutes. After that new_area can use it.

<br>

<div align="center">

⬅️ [How it works](How-it-works)  ·  🏠 [Home](Home)  ·  [Quality](Quality) ➡️

</div>
