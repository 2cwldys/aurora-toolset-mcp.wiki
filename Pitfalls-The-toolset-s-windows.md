<img src="images/header-Pitfalls-The-toolset-s-windows.svg" alt="Pitfalls: The toolset&#x27;s windows: 14 things that went wrong once, and what keeps them away" width="100%">

14 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [Ctrl+Alt+End did nothing while the agent only planned](#p1)
2. ["No toolset window takes input. It is busy", for ever, in the middle of a job](#p2)
3. ["A module must have at least one area to be valid" comes again and again](#p3)
4. [An object's right-click menu shows only "Focus on Object"](#p4)
5. [Next in a wizard is greyed out](#p5)
6. [Tabs can be scrolled out of sight](#p6)
7. [Script boxes hold over 4,000 names.](#p7)
8. [OneDrive marks folders read-only](#p8)
9. [Palette folders look like blueprints.](#p9)
10. [Several palette rows share a name.](#p10)
11. [Menus without readable text](#p11)
12. [Conversation lines can't be moved by key.](#p12)
13. [Adding a faction](#p13)
14. [A transition's arrival waypoint](#p14)

<a id="p1"></a>

### 1. Ctrl+Alt+End did nothing while the agent only planned

Where: (`panic.py`): the key was watched only while a toolset was open, and a large area is planned for a minute before that. It is watched from the start of the program now, without taking the key from other programs before a toolset is open. Tests: `test_the_key_works_before_a_toolset_is_open`, `test_it_holds_without_any_module_and_while_nothing_is_at_work`.

<a id="p2"></a>

### 2. "No toolset window takes input. It is busy", for ever, in the middle of a job

Where: (`forms.py`): somebody minimized the toolset, and then all its windows are hidden. They are shown again behind all others. Never with ShowWindow on the minimized window: the toolset then takes the focus from whoever is typing. Tried in the real toolset, `test_a_minimized_toolset_works_on_without_the_focus`.

<a id="p3"></a>

### 3. "A module must have at least one area to be valid" comes again and again

Where: (`jobs.py`, `driver.py`, `handover.py`): the toolset never saves a module without an area. Something was imported before its first area was there, and from then on each step began with a save that can't work: 55 times the same window, on the user's screen. Without an area `Jobs.imported` writes into the closed module, `Driver.save` doesn't press again, and what isn't in the file yet goes along when the toolset is opened anew (`handover.loose`). Haks are written into the closed module, too, and settings of the module are refused before anything is touched. A module on paper refuses that import, too, so a test notices it.

<a id="p4"></a>

### 4. An object's right-click menu shows only "Focus on Object"

If its area isn't the one in front. Open the area first.

<a id="p5"></a>

### 5. Next in a wizard is greyed out

Until everything on the page is chosen, such as a tileset.

<a id="p6"></a>

### 6. Tabs can be scrolled out of sight

As in the conversation editor. `choose_tab` scrolls the row and checks which tab opened.

<a id="p7"></a>

### 7. Script boxes hold over 4,000 names.

Let Windows search them (`find_choice`), never read them all.

<a id="p8"></a>

### 8. OneDrive marks folders read-only

So deleting needs `writable_then_again`.

<a id="p9"></a>

### 9. Palette folders look like blueprints.

"Area Transition" is a folder; "New Area Transition" in it is the thing to place.

<a id="p10"></a>

### 10. Several palette rows share a name.

Ask for `number`, don't guess.

<a id="p11"></a>

### 11. Menus without readable text

Are listed as #1, #2 and so on.

<a id="p12"></a>

### 12. Conversation lines can't be moved by key.

Cut and paste puts a line last.

<a id="p13"></a>

### 13. Adding a faction

Makes the next save rewrite many blueprints in today's format. Checked: no faction changed.

<a id="p14"></a>

### 14. A transition's arrival waypoint

May be made inside the trigger. `verify_transitions` reports it.

<br>

<div align="center">

⬅️ [Pitfalls: Other programs](Pitfalls-Other-programs)  ·  🏠 [Home](Home)  ·  [Pitfalls: Git, patch notes and GitHub](Pitfalls-Git-patch-notes-and-GitHub) ➡️

</div>
