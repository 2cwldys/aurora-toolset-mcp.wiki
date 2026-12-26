<img src="images/header-Pitfalls-The-toolset-s-windows.svg" alt="Pitfalls: The toolset&#x27;s windows: 13 things that went wrong once, and what keeps them away" width="100%">

13 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["No toolset window takes input. It is busy", for ever, in the middle of a job](#p1)
2. ["A module must have at least one area to be valid" comes again and again](#p2)
3. [An object's right-click menu shows only "Focus on Object"](#p3)
4. [Next in a wizard is greyed out](#p4)
5. [Tabs can be scrolled out of sight](#p5)
6. [Script boxes hold over 4,000 names.](#p6)
7. [OneDrive marks folders read-only](#p7)
8. [Palette folders look like blueprints.](#p8)
9. [Several palette rows share a name.](#p9)
10. [Menus without readable text](#p10)
11. [Conversation lines can't be moved by key.](#p11)
12. [Adding a faction](#p12)
13. [A transition's arrival waypoint](#p13)

<a id="p1"></a>

### 1. "No toolset window takes input. It is busy", for ever, in the middle of a job

Where: (`forms.py`): somebody minimized the toolset, and then all its windows are hidden. They are shown again behind all others. Never with ShowWindow on the minimized window: the toolset then takes the focus from whoever is typing. Tried in the real toolset, `test_a_minimized_toolset_works_on_without_the_focus`.

<a id="p2"></a>

### 2. "A module must have at least one area to be valid" comes again and again

Where: (`jobs.py`, `driver.py`, `handover.py`): the toolset never saves a module without an area. Something was imported before its first area was there, and from then on each step began with a save that can't work: 55 times the same window, on the user's screen. Without an area `Jobs.imported` writes into the closed module, `Driver.save` doesn't press again, and what isn't in the file yet goes along when the toolset is opened anew (`handover.loose`). Haks are written into the closed module, too, and settings of the module are refused before anything is touched. A module on paper refuses that import, too, so a test notices it.

<a id="p3"></a>

### 3. An object's right-click menu shows only "Focus on Object"

If its area isn't the one in front. Open the area first.

<a id="p4"></a>

### 4. Next in a wizard is greyed out

Until everything on the page is chosen, such as a tileset.

<a id="p5"></a>

### 5. Tabs can be scrolled out of sight

As in the conversation editor. `choose_tab` scrolls the row and checks which tab opened.

<a id="p6"></a>

### 6. Script boxes hold over 4,000 names.

Let Windows search them (`find_choice`), never read them all.

<a id="p7"></a>

### 7. OneDrive marks folders read-only

So deleting needs `writable_then_again`.

<a id="p8"></a>

### 8. Palette folders look like blueprints.

"Area Transition" is a folder; "New Area Transition" in it is the thing to place.

<a id="p9"></a>

### 9. Several palette rows share a name.

Ask for `number`, don't guess.

<a id="p10"></a>

### 10. Menus without readable text

Are listed as #1, #2 and so on.

<a id="p11"></a>

### 11. Conversation lines can't be moved by key.

Cut and paste puts a line last.

<a id="p12"></a>

### 12. Adding a faction

Makes the next save rewrite many blueprints in today's format. Checked: no faction changed.

<a id="p13"></a>

### 13. A transition's arrival waypoint

May be made inside the trigger. `verify_transitions` reports it.

<br>

<div align="center">

⬅️ [Pitfalls: Other programs](Pitfalls-Other-programs)  ·  🏠 [Home](Home)  ·  [Pitfalls: Git, patch notes and GitHub](Pitfalls-Git-patch-notes-and-GitHub) ➡️

</div>
