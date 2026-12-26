<img src="images/header-Pitfalls-The-toolset-s-windows.svg" alt="Pitfalls: The toolset&#x27;s windows: 15 things that went wrong once, and what keeps them away" width="100%">

15 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [Ctrl+Alt+End did nothing while the agent only planned](#p1)
2. ["Not in the saved module as wanted: ...", and the window Import Resources is in front](#p2)
3. ["No toolset window takes input. It is busy", for ever, in the middle of a job](#p3)
4. ["A module must have at least one area to be valid" comes again and again](#p4)
5. [An object's right-click menu shows only "Focus on Object"](#p5)
6. [Next in a wizard is greyed out](#p6)
7. [Tabs can be scrolled out of sight](#p7)
8. [Script boxes hold over 4,000 names.](#p8)
9. [OneDrive marks folders read-only](#p9)
10. [Palette folders look like blueprints.](#p10)
11. [Several palette rows share a name.](#p11)
12. [Menus without readable text](#p12)
13. [Conversation lines can't be moved by key.](#p13)
14. [Adding a faction](#p14)
15. [A transition's arrival waypoint](#p15)

<a id="p1"></a>

### 1. Ctrl+Alt+End did nothing while the agent only planned

Where: (`panic.py`): the key was watched only while a toolset was open, and a large area is planned for a minute before that. It is watched from the start of the program now, without taking the key from other programs before a toolset is open. Tests: `test_the_key_works_before_a_toolset_is_open`, `test_it_holds_without_any_module_and_while_nothing_is_at_work`.

<a id="p2"></a>

### 2. "Not in the saved module as wanted: ...", and the window Import Resources is in front

Where: (`jobs.py`): each import ends with a page for the remarks of the file, the one with "< Back", and after the file window the main window is alone and takes input for a moment before the first page comes, half a second on a busy computer. That was taken for the end. The program goes on only when the last page is answered and the title has its star: `through_import`, `test_blueprints_come_in_through_the_import`. Before you wait for a window, write down what the toolset shows and when: every title, twenty times a second, from outside.

<a id="p3"></a>

### 3. "No toolset window takes input. It is busy", for ever, in the middle of a job

Where: (`forms.py`): somebody minimized the toolset, and then all its windows are hidden. They are shown again behind all others. Never with ShowWindow on the minimized window: the toolset then takes the focus from whoever is typing. Tried in the real toolset, `test_a_minimized_toolset_works_on_without_the_focus`.

<a id="p4"></a>

### 4. "A module must have at least one area to be valid" comes again and again

Where: (`jobs.py`, `driver.py`, `handover.py`): the toolset never saves a module without an area. Something was imported before its first area was there, and from then on each step began with a save that can't work: 55 times the same window, on the user's screen. Without an area `Jobs.imported` writes into the closed module, `Driver.save` doesn't press again, and what isn't in the file yet goes along when the toolset is opened anew (`handover.loose`). Haks are written into the closed module, too, and settings of the module are refused before anything is touched. A module on paper refuses that import, too, so a test notices it.

<a id="p5"></a>

### 5. An object's right-click menu shows only "Focus on Object"

If its area isn't the one in front. Open the area first.

<a id="p6"></a>

### 6. Next in a wizard is greyed out

Until everything on the page is chosen, such as a tileset.

<a id="p7"></a>

### 7. Tabs can be scrolled out of sight

As in the conversation editor. `choose_tab` scrolls the row and checks which tab opened.

<a id="p8"></a>

### 8. Script boxes hold over 4,000 names.

Let Windows search them (`find_choice`), never read them all.

<a id="p9"></a>

### 9. OneDrive marks folders read-only

So deleting needs `writable_then_again`.

<a id="p10"></a>

### 10. Palette folders look like blueprints.

"Area Transition" is a folder; "New Area Transition" in it is the thing to place.

<a id="p11"></a>

### 11. Several palette rows share a name.

Ask for `number`, don't guess.

<a id="p12"></a>

### 12. Menus without readable text

Are listed as #1, #2 and so on.

<a id="p13"></a>

### 13. Conversation lines can't be moved by key.

Cut and paste puts a line last.

<a id="p14"></a>

### 14. Adding a faction

Makes the next save rewrite many blueprints in today's format. Checked: no faction changed.

<a id="p15"></a>

### 15. A transition's arrival waypoint

May be made inside the trigger. `verify_transitions` reports it.

<br>

<div align="center">

⬅️ [Pitfalls: Other programs](Pitfalls-Other-programs)  ·  🏠 [Home](Home)  ·  [Pitfalls: Git, patch notes and GitHub](Pitfalls-Git-patch-notes-and-GitHub) ➡️

</div>
