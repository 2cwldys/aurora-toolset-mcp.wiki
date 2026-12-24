<img src="images/header-Tools.svg" alt="Tools: Every tool the agent has, and what it does" width="100%">

**On this page:** [🔌 Opening, stopping and going on](#-opening-stopping-and-going-on) · [⚡ Whole jobs in one call](#-whole-jobs-in-one-call) · [👀 Seeing](#-seeing) · [🖱️ Clicking and typing](#️-clicking-and-typing) · [🪟 Windows and forms, by name](#-windows-and-forms-by-name) · [🗺️ The area view](#️-the-area-view) · [💾 Saving and checking](#-saving-and-checking) · [⚔️ Gameplay](#️-gameplay) · [📦 Custom content](#-custom-content) · [📓 Notes and skills](#-notes-and-skills)

---

All 89 tools the server gives an agent. You never call them yourself: say what you want, and the agent picks them.

Click a name for the details.

**🔌 Opening, stopping and going on**

| Tool | What it does |
|---|---|
| [`guide`](#guide) | How to do one kind of task |
| [`open_module`](#open_module) | Start the toolset |
| [`fast_mode`](#fast_mode) | Only when the user asks for speed ("quickly", "fast mode", "just get it done") |
| [`resume`](#resume) | Continue after the user stopped you |
| [`close_toolset`](#close_toolset) | Close the toolset and answer all its questions about unsaved scripts, areas and the module |

**⚡ Whole jobs in one call**

| Tool | What it does |
|---|---|
| [`place`](#place) | Put things into an area |
| [`shape_terrain`](#shape_terrain) | Shape the ground |
| [`where_fits`](#where_fits) | Every tile and turn where a feature or building of the tileset fits the saved ground |
| [`find_blueprints`](#find_blueprints) | Names in the palette that contain a word, at once |
| [`set_properties`](#set_properties) | Change settings |
| [`edit_blueprint`](#edit_blueprint) | Change a blueprint of the module, or make a new one |
| [`new_area`](#new_area) | Make a new area with the size the user wants, in tiles of 10 m (2 to 32), and save it |
| [`write_conversation`](#write_conversation) | Write a new conversation |
| [`link_areas`](#link_areas) | Link two doors or transition triggers both ways, by their tags, save, and check all links of the module |

**👀 Seeing**

| Tool | What it does |
|---|---|
| [`look`](#look) | Picture of the toolset |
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
| [`do_steps`](#do_steps) | Several actions at once, with one picture at the end |
| [`write_script`](#write_script) | Replace ALL text in the script tab that is in front |
| [`read_script`](#read_script) | Read any script with line numbers |
| [`search_scripts`](#search_scripts) | Find how the original game does something |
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
| [`start_recording`](#start_recording) | Start a small, low-quality video of the toolset while you go on working, when the user asks for one |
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
| [`click_world`](#click_world) | Click positions in the area with the brush or object already chosen in the palette |
| [`list_tilesets`](#list_tilesets) | Every tileset of the game and of the open module's haks, in a line each |
| [`describe_tileset`](#describe_tileset) | What an existing tileset can do and how it is meant to be used |
| [`describe_tiles`](#describe_tiles) | What the single tiles of a tileset SHOW |
| [`original_areas`](#original_areas) | How the game's own makers used a tileset |
| [`area_map`](#area_map) | The ground of a SAVED area as text maps, north at the top |
| [`review_area`](#review_area) | Look at a SAVED area as a person would, after building it and before you call it finished |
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
| [`install_custom_content`](#install_custom_content) | Copy .hak, .tlk, .erf and .bmu files from a folder, .zip or file the user named into the game's folders |
| [`look_in_hak`](#look_in_hak) | What an installed hak holds |
| [`read_2da`](#read_2da) | Read a .2da table as the game would use it |
| [`change_2da`](#change_2da) | Change rows of a .2da table or add new ones, and put the whole table into a hak of your own |
| [`make_hak`](#make_hak) | Make a hak of your own, or add and remove files in one you made |
| [`make_placeable`](#make_placeable) | Make a new placeable from a 3D model (.glb, made in Blender |
| [`make_item`](#make_item) | Make a new look for an item from a 3D model (.glb |
| [`make_armor`](#make_armor) | Make armor or clothes from a 3D model (.glb |
| [`make_monster`](#make_monster) | Make a new monster, animal or person from a 3D model (.glb |
| [`model_for_blender`](#model_for_blender) | Write a model of the game as a .glb to open in Blender, for size, style and fit |
| [`change_tileset`](#change_tileset) | Make a new tileset based on an existing one, or change an existing one, and put it into a hak of your own |
| [`make_tileset`](#make_tileset) | Make a new tileset from nothing with the tile maker, check it, and show it |
| [`use_tileset`](#use_tileset) | Put a finished tileset into the open module |
| [`add_haks`](#add_haks) | Add installed haks to the open module by name, the highest first, save, and check |
| [`verify_custom_content`](#verify_custom_content) | Check that the saved module uses exactly these haks in this order (first wins), and that every file exists |

**📓 Notes and skills**

| Tool | What it does |
|---|---|
| [`save_skill`](#save_skill) | Save a range of numbered actions to replay later |
| [`run_skill`](#run_skill) | Replay a saved skill |
| [`save_note`](#save_note) | Remember one short, lasting fact about the toolset's interface |

<br>

## 🔌 Opening, stopping and going on

### guide

```python
guide(topic: Topic)
```

How to do one kind of task. Read 'start' first; it also lists saved skills and notes.

### open_module

```python
open_module(module: str, create: bool = False, attach: bool = False, use_real_mouse: bool = False)
```

Start the toolset. module is a path, or a name in the modules folder. Works on a copy called NAME_agent.mod.
create=true opens the toolset empty, for making a new module with that name through its wizard.
attach=true reconnects to a toolset that already has the copy open.
The toolset normally gets its own pointer and the user keeps theirs. use_real_mouse=true takes over the user's mouse
and keyboard instead: only when they agreed to it.

### fast_mode

```python
fast_mode(on: bool)
```

Only when the user asks for speed ("quickly", "fast mode", "just get it done"): for that one request. Pauses become very short and
answers come without pictures; look still gives one. Saving, checks and questions stay. Turn it off when the request is done.
It also ends by itself after three minutes without a step.

### resume

```python
resume()
```

Continue after the user stopped you. Only call this once the user has said to go on in a new message.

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

QUICKEST way to put things into an area: opens the area, takes each thing from the palette, places it, saves and checks.
kind "building" (the default) is any feature or group of the tileset: x and y are TILES from the southwest, and turns
rotates it by quarters counterclockwise. All other kinds: x and y are METERS (a tile is 10 m), and tag gives
it its own tag. next_to, instead of x and y, puts an object beside a building or object that is already there, by its name or
tag, such as {"kind": "placeable", "what": "Barrel", "next_to": "Well"}. A door goes to the nearest free doorway of a building that is already placed.

### shape_terrain

```python
shape_terrain(area: str, steps: list[Ground], plan_only: bool = False)
```

QUICKEST way to shape the ground: water, trees and other terrain, hills and cliffs, flat building ground, roads, streams, walls,
corridors. Everything is checked against the tileset's own tiles first: if something is impossible nothing is changed, and the answer
says where and why. Then it paints, saves and compares. plan_only shows the result as a map without changing anything.
Heights are levels from 0, each a steep step; next to a raised corner the ground follows. A path finds its own way and climbs
slopes by itself where the tileset has a ramp for it, so a road from low to high ground makes a hill walkable.
The toolset strews rocks, bushes and trees at random. clear gives tiles their plainest look, to empty the floor for building. look chooses on purpose
what the tiles show, without changing the terrain. plan_only also draws what it would look like: look at it before you build something larger.
Example: [{"do": "raise", "box": [6, 4, 9, 7]}, {"do": "path", "what": "Road", "tiles": [<span></span>[0, 2], [7, 5]]}]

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
set_properties(what: str, values: dict[str, str | int | float | bool])
```

QUICKEST way to change settings: opens the properties, finds each setting on its tab, fills it in, saves. what is
"module", an area such as "millbrook", or a placed object as "millbrook > ITS_TAG". values by the labels in the window,
such as {"No Rest": true, "Name": "Old Mill", "Tag": "MILL"}. An unknown label changes nothing and lists all labels.

### edit_blueprint

```python
edit_blueprint(kind: Literal['creature', 'door', 'item', 'merchant', 'placeable', 'sound', 'waypoint'], name: str, values: dict[str, str | int | float | bool] | None = None, copy_of: str | None = None, effects: list[Effect] | None = None, remove_effects: list[str] | None = None)
```

QUICKEST way to change a blueprint of the module, or to make a new one: opens it, fills everything in, saves. name is its file name
(at most 16 characters). For a new one give copy_of: the name in the palette or file name of any blueprint to start from, also a
standard one. values by the labels in its window, as in set_properties, such as {"Item Name": "Frostbite", "Tag": "FROSTBITE",
"Additional Cost": 200}. Items: effects adds effects, such as [{"effect": "Damage Bonus > Cold", "value": "1d6 Damage"}], and
remove_effects takes some away. Objects that are placed or carried already are copies and stay as they are.

### new_area

```python
new_area(name: str, tileset: str, width: int, height: int)
```

Make a new area with the size the user wants, in tiles of 10 m (2 to 32), and save it. tileset as in the wizard, such as
"Rural", "Forest", "City Exterior", "City Interior", "Crypt", "Mines and Caverns". A wrong one lists them all.

### write_conversation

```python
write_conversation(name: str, lines: list[dict[str, Any]])
```

QUICKEST way to write a new conversation: all lines at once, then it saves and compares. lines are what the NPC may say first; the first
one whose condition is true is said, so put the one without a condition last. Each line is {"text": .., "replies": [..]}: replies to
an NPC line are the player's choices, replies to a player's line are what the NPC says next, and so on. Optional for each line:
"if": a compiled condition script, "do": a compiled script to run, "if_values" and "do_values": their parameters {"name": "value"},
"animation": such as "Greeting", "quest" and "quest_entry": a journal category and entry.
Example: [{"text": "Welcome! A bed?", "replies": [{"text": "Yes.", "do": "inn_rent", "replies": [{"text": "Sleep well."}]}, {"text": "No."}]}]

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

Picture of the toolset. Give region [left, top, right, bottom] to enlarge that part; x and y for actions always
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

Several actions at once, with one picture at the end. Stops at the first failure, or when the user
says something. Use when you know each result.
Each step has "action" (click, drag, scroll, type, key, wait, menu, popup, choose, tab, button, cell, field or camera) and that action's fields, for example
[{"action":"click","x":40,"y":60},{"action":"type","text":"Inn"},{"action":"key","keys":"enter"}].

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

### search_scripts

```python
search_scripts(text: str, where: Literal['game', 'campaigns', 'tables', 'utility'] = 'game')
```

Find how the original game does something: every line that contains the text, such as "SurrenderToEnemies" or "nw_it_torch001".
game: its standard scripts. campaigns: the scripts of all official modules. tables: rows of the .2da tables, or a whole one by its name,
such as "armor.2da". utility: Finaldeath's helper functions (MIT license). read_script then shows a script it names.

### change_script

```python
change_script(name: str, changes: list[dict[str, str]], save_as: str | None = None)
```

Change parts of a script and leave the rest exactly as it is. Each change is {"old": text that is in the script
exactly once, "new": its replacement}, copied without line numbers. Takes the script as read_script finds it, also one of
the game's own, and puts the result into the script tab that is in front: have the right tab open. save_as gives the result
another name, for a changed copy. Then compile_script.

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

Start a small, low-quality video of the toolset while you go on working, when the user asks for one. Up to 5
minutes. End it with stop_recording.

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

Click a row in a tree or list by its full path from the top, such as ["Terrain", "Water"]. (Less than the full path
also works, but slowly.) count=2 opens it. right_click_command opens
its right-click menu instead and picks that command, such as 'Edit Copy', 'Edit' or 'Properties'.
drag_onto=[x, y] drags the row to that spot of the last picture, such as an item onto an equipment slot.
A name may end in * to give only its beginning, such as a long line of dialogue.
number picks one of several rows with the same name, from the top.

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

Click positions in the area with the brush or object already chosen in the palette. Each spot is {"x":..,"y":..}
from the southwest. mode: 'corner' = grid corners for base terrain, 'tile' = center of a tile for features and
buildings, 'meters' = exact ground position for objects. keep_active holds Shift to place an object repeatedly.
outline=true draws a trigger or encounter: the spots are its corners in order, and the last one finishes the shape.
turns rotates a feature or building before it is placed, in quarter turns counterclockwise: one spot, mode 'tile'.
button "right" lowers the ground with the Raise/Lower brush. On raised ground give z, its height in meters, with each spot.

### list_tilesets

```python
list_tilesets(contains: str = '')
```

Every tileset of the game and of the open module's haks, in a line each: its code such as ttr01, name, indoors or outdoors, kinds of
ground, number of buildings. contains: only those with this word in that line, such as "Water", "indoors" or "castle". Use it to choose.

### describe_tileset

```python
describe_tileset(tileset: str, what: str = '', pictures: bool = False)
```

What an existing tileset can do and how it is meant to be used: which kinds of ground can lie side by side, hills, where roads, streams,
walls and corridors can run, and every building with its size, doors and the ground it needs. tileset: its code such as 'ttr01', or its name.
what: only buildings with this word or in this folder, such as "Barn". pictures shows them from above, to choose by look.

### describe_tiles

```python
describe_tiles(tileset: str, what: str = '', pictures: bool = False, note: dict[int, str] | None = None)
```

What the single tiles of a tileset SHOW: trees and how tall, rocks, a pond with reeds, a fallen log, graves, crates, mine timber ...
Without what: everything there is, and on how many tiles. what: the tiles that show it, such as "logs" or "mushrooms"; pictures draws up to 36 of
them at an angle from the south. The same words work in shape_terrain's "look". note: remember for good what you saw on a tile, in a few words
about what it is and what it is good for, {131: "hollow log across a path, a hideout"}: later you find it by these words.

### original_areas

```python
original_areas(tileset: str, show: str = '', contains: str = '')
```

How the game's own makers used a tileset: lists the areas of the original campaigns made with it, by name and size. show = one of
these names shows it from above, with its ground, roads, buildings and furniture, as an example to learn from. contains: only names with this word, such
as "inn". Look at one or two before you design an area in a tileset you don't know. Nothing is copied into the module.

### area_map

```python
area_map(area: str, picture_too: bool = False, seen_from: Literal['south', 'west', 'north', 'east'] = 'south')
```

The ground of a SAVED area as text maps, north at the top: terrain and height at every corner, and the roads, streams and walls
tile by tile. Also its features and buildings, with their quarter turns counterclockwise. picture_too draws the whole area at an angle, as seen
from one side, with dots for doors (yellow), creatures (red) and placeables (white). It takes a second and doesn't need the toolset's view.

### review_area

```python
review_area(area: str)
```

Look at a SAVED area as a person would, after building it and before you call it finished: places and doors nobody can walk to, roads that
end in the open, the same tile again and again, empty stretches, and too much or too little of something compared with the original areas made
with this tileset. With a picture. The remarks are questions: fix what isn't meant so, and judge the picture yourself: is there an entrance, a
focal point, a reason for each thing, and does it look like the place the user described?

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

Replace the user's own module with the saved work from its copy NAME_agent.mod. A backup is made first. Call it when a
piece of work is finished and saved, first without user_said: it changes nothing and gives the question for the user,
who must have tested the copy. After their yes call it again with user_said = their own words, never yours. If the
user has turned the question off with a file dont_ask.txt, the first call replaces it at once. Never make that file.

### inspect_module

```python
inspect_module(name: str | None = None)
```

Read the saved module. No name: areas, scripts and what the latest save changed. With a resource such as
'guard.utc' or 'area001.git': its contents (.git gives placed objects with positions in meters). For scripts use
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
install_custom_content(source: str)
```

Copy .hak, .tlk, .erf and .bmu files from a folder, .zip or file the user named into the game's folders. Never
overwrites. This makes them available; adding them to the module is done in Module Properties.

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

### change_2da

```python
change_2da(table: str, changes: list[Row], hak: str)
```

Change rows of a .2da table or add new ones, and put the whole table into a hak of your own; read guide('haks') first. It starts from the version
the module uses now, so nothing of its haks is lost. A hak made by someone else is never changed: give a new name, then add_haks puts it into the
module. Example: change_2da("appearance", [{"row": "new", "copy_of": 6, "set": {"LABEL": "Frost_Giant_King", "WALKDIST": 1.8}}], "my_rules").

### make_hak

```python
make_hak(hak: str, files: list[str] | None = None, remove: list[str] | None = None)
```

Make a hak of your own, or add and remove files in one you made. files: full paths of files or folders, or a file of another installed hak as
"other_hak > plc_x01.mdl" (ask the user whether its maker allows that). A hak made by someone else is never changed. Then add_haks.

### make_placeable

```python
make_placeable(hak: str, code: str, name: str, model: str, height: float | None = None, use: Literal['static', 'usable', 'container'] = 'static', solid: bool = True, cells: dict[str, str | int | float | None] | None = None)
```

Make a new placeable from a 3D model (.glb, made in Blender; read guide('models') first), in a hak of your own: model, pictures, walk map, its
row in placeables.2da, and a blueprint. code: its short file name, such as "my_well". height in meters, else as modeled. use: static is scenery,
usable reacts to clicks, container holds items. solid false: people walk through. cells: other columns of placeables.2da. Look at the picture in
the answer. Then add_haks([hak], on_top=True), and place(kind placeable, what = name).

### make_item

```python
make_item(hak: str, code: str, name: str, model: str, base: str, height: float | None = None, colors: dict[str, int] | None = None, description: str | None = None, icon_view: list[float] | None = None, face: str | None = None)
```

Make a new look for an item from a 3D model (.glb; read guide('models') first), in a hak of your own: the model in the hand, on the body and on
the ground, the inventory icon in the right size, and a blueprint. base: a base item such as longsword, smallshield, helmet, miscmedium, amulet:
it decides the damage, the slot and the size of the icon. height in meters, else as modeled. Shields, weapons: the grip is the origin. Materials
named metal1, metal2, cloth1, cloth2, leather1 or leather2 take the item's colors on a helmet: colors {"metal1": 3}. icon_view: [turn, tilt] in
degrees, if the icon should show it from another side. The game takes away the head under a
helmet. So every helmet with an opening gets a face inside, by itself: face chooses "man", "woman" or a head of the game such as "pmd0_head002"; or
model one, in an object named face. Then add_haks([hak], on_top=True); the item is in the palette. edit_blueprint with copy_of=code gives it magic.

### make_armor

```python
make_armor(hak: str, code: str, name: str, model: str, armor_class: int = 5, colors: dict[str, int] | None = None, model_woman: str | None = None, over: str | None = None, description: str | None = None)
```

Make armor or clothes from a 3D model (.glb; read guide('models') first), in a hak of your own, fitted to both sexes of all six races, slim and
heavy: every part of the body, icons, table rows and a blueprint. Model it around the figure from model_for_blender("man"). The name of every
object begins with its part: chest, neck, belt, pelvis, and with l or r at the end sho, bicep, fore, hand, leg, shin, foot (shol, bicepr, ...).
armor_class 0 to 8. Parts that you leave out stay as on over, the file name of an armor of the game. Materials named metal1, metal2, cloth1,
cloth2, leather1, leather2 take the item's colors: colors {"metal1": 3}. model_woman: one of its own for women. Then add_haks([hak], on_top=True).

### make_monster

```python
make_monster(hak: str, code: str, name: str, model: str, moves_like: str, size: float = 1.0, description: str | None = None, cells: dict[str, str | int | float | None] | None = None)
```

Make a new monster, animal or person from a 3D model (.glb; read guide('models') first), in a hak of your own: it has the bones and all
animations of a creature of the game, a row in appearance.2da, a portrait, and a blueprint with that creature's abilities. moves_like: "Troll",
"Wolf", "Golem_Stone": model it around model_for_blender of the same one, in the same pose. No rigging is needed. An object whose name begins with
the name of a bone moves only with that one; all others bend like the skin of the creature. size 0.5: half as large as modeled. cells: other columns
of appearance.2da. Then add_haks([hak], on_top=True), and place(kind creature, what = name).

### model_for_blender

```python
model_for_blender(what: str)
```

Write a model of the game as a .glb to open in Blender, for size, style and fit: "man" or "woman" is the body to model armor and helmets around,
a creature ("Ogre", "Troll", its label, model or number in appearance.2da) comes with its bones to model a monster around, else the name of a
model, such as "plc_a02" or "wswls_t_011". Only to compare and measure: the game's models belong to its makers.

### change_tileset

```python
change_tileset(base: str, hak: str, add: list[Added] | None = None, hide: list[str] | None = None, code: str | None = None, title: str | None = None, pictures: dict[str, str | list[float]] | None = None)
```

Make a new tileset based on an existing one, or change an existing one, and put it into a hak of your own; read guide('tilesets') first.
add: buildings from other tilesets, [{"from": "village_green", "what": ["Cottage"], "ground": {"Floor": "Grass"}}]. from is a hak made with
make_tileset, an installed hak, or a tileset's code; without what it adds all; ground only if the base has no such ground. Buildings from the tile maker get the ground around them and the base's own
roofs, plaster, brick, stone and wood, so that they look like its houses; "blend": false keeps their own look, and "blend": {"ztf10_m5":
"ttr01_roof02", "ztf10_m1": null} decides for single pictures (the answer names them). hide: buildings to
take out of the palette. pictures: a new look for the ground, {"ttr01_grass02": [1.3, 0.8, 0.4]} to tint it red, green, blue, or a picture file.
With code (3 to 8 letters and digits, such as "myr01") and title it becomes a new tileset beside the old one. Without them the base itself gets
the change, in this module only: its areas stay as they are and can use the new buildings. Then add_haks([hak], on_top=True).

### make_tileset

```python
make_tileset(design: dict[str, Any], files: dict[str, str] | None = None)
```

Make a new tileset from nothing with the tile maker, check it, and show it. Read guide('tilesets') first. design is its tileset.json;
what you leave out comes from a neutral starter, or from the tileset with the same prefix if you change one. files: models and
pictures to use, {"art/house.glb": "C:/where/it/is/now.glb"}. Example: {"name": "Red Desert", "description": "Sand and ruins",
"interior": false, "floorSurface": "Sand", "features": [{"name": "House", "strref": 63344, "size": [1, 1],
"parts": [{"shape": "model", "file": "art/house.glb"}], "doors": [{"part": 0, "side": "S"}]}]}. Then use_tileset.

### use_tileset

```python
use_tileset(name: str)
```

Put a finished tileset into the open module: copies its .hak to the game's hak folder, adds it to the module, saves and checks. The
toolset then builds the whole module again, which can take minutes. After that new_area can use it.

### add_haks

```python
add_haks(haks: list[str], on_top: bool = False)
```

Add installed haks to the open module by name, the highest first, save, and check. They go below the ones it already
uses, or above them with on_top: the higher one wins if both have the same file. A tileset in one of them can then be used with new_area,
a blueprint with place. After you renewed a hak that the module has, and opened the module again, it brings new blueprints into the palette.

### verify_custom_content

```python
verify_custom_content(haks: list[str], tlk: str | None = None)
```

Check that the saved module uses exactly these haks in this order (first wins), and that every file exists.

## 📓 Notes and skills

### save_skill

```python
save_skill(name: str, description: str, first_action: int, last_action: int, params: dict[str, str] | None = None)
```

Save a range of numbered actions to replay later. params maps a parameter name to the exact example value that
was typed. Start from a state that is easy to return to, and leave out wrong turns.

### run_skill

```python
run_skill(name: str, args: dict[str, str] | None = None)
```

Replay a saved skill. It stops if the windows don't match what was learned.

### save_note

```python
save_note(text: str)
```

Remember one short, lasting fact about the toolset's interface.

<br>

<div align="center">

⬅️ [How it works](How-it-works)  ·  🏠 [Home](Home)  ·  [Status](Status) ➡️

</div>
