<img src="images/header-Pitfalls-On-paper-kept-results-and-tests.svg" alt="Pitfalls: On paper, kept results and tests: 38 things that went wrong once, and what keeps them away" width="100%">

38 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. ["it took too long", and nobody can say what was waited for](#p1)
2. [The user heard a tone again and again while the tests ran](#p2)
3. [A result that changed after two branches came together was nearly accepted as "the new clothes"](#p3)
4. [A kept result said nothing about the clothes of a crowd](#p4)
5. [A test is green on this computer and red on GitHub, for it needs the game and doesn't say so](#p5)
6. [Tests that wait until a game is closed are no fault](#p6)
7. [A count left out what nothing could make yet](#p7)
8. [A word inside another word was counted](#p8)
9. ["No tool may change \\\\.\\nul"](#p9)
10. [A kept result is red only when another one came before it](#p10)
11. [A kept result can't be made, and alone it is green](#p11)
12. ['Module' object has no attribute, and not what really went wrong](#p12)
13. [A method is gone, or gone after the first plan](#p13)
14. ["The kitchen" takes as long as "the last chamber"](#p14)
15. [A test is red only on GitHub: "stopped after 4 s" instead of 3](#p15)
16. ["TimeoutExpired" for a script that needs a tenth of a second](#p16)
17. ["Timed out after 300 seconds", and the test is sound](#p17)
18. [All tests are green on Windows, and the job for Linux is red: "[WinError 2] File not found"](#p18)
19. [A test is green alone and red after another one](#p19)
20. [A test is red only while the computer is busy](#p20)
21. ["Its text was changed by hand", though only the reason was mended](#p21)
22. [A kept result is red for something on this computer](#p22)
23. [It comes out right alone, and wrong after another one](#p23)
24. [After a module on paper each library is asked twice](#p24)
25. [A picture can't be saved while a module on paper is open](#p25)
26. [A test is green, and nobody ever ran it](#p26)
27. [Checks take four times as long](#p27)
28. ["Somebody changed them by hand", though nobody did, or what was there before is the same as what is there now](#p28)
29. [A script with a mistake is green on paper](#p29)
30. ['Module' object has no attribute 'pitfalls'](#p30)
31. [A test of a library on paper fails with "No tool may change .../data", and alone it is green](#p31)
32. [A script of ours was changed, and a test of the made-up game is red: "VARIABLE DEFINED WITHOUT TYPE"](#p32)
33. [Every test and kept result of a tool is green, and with the preview on it only answers with an error](#p33)
34. [Keeping a new result is stopped after ten minutes, and half a file is left](#p34)
35. [On paper each file that is opened costs a little, and together they are the most](#p35)
36. ["0 of 0 kept results are as they were", and all is green](#p36)
37. [A new kept result is there, and test_every_kept_wish_is_on_it is red](#p37)
38. [On paper it works, and in the toolset the hak is in use](#p38)

<a id="p1"></a>

### 1. "it took too long", and nobody can say what was waited for

Where: (`phone_browser.mjs`): two tests of the page for the phone were red on GitHub like that, each after 100 seconds, and green everywhere else. A page or a browser that crashes never answers again, and the script waited on. Every wait has its own limit and its own words now (`within`), a crash is noticed at once (`Inspector.targetCrashed`, the end of the program), and then another browser is tried once. A fault of the page itself is told at once and never tried twice. Test: `test_a_browser_that_never_answers_is_named_and_another_one_tried`.

<a id="p2"></a>

### 2. The user heard a tone again and again while the tests ran

Where: (`panic.tone`): they press the stop key, and Windows played its sound for real each time. Whatever is heard or seen outside of the program goes through a function of its own, which `test_harness.py` replaces for all tests. Test: `test_no_test_is_heard`.

<a id="p3"></a>

### 3. A result that changed after two branches came together was nearly accepted as "the new clothes"

Where: (`kept.py`): four of five were, and in the fifth the wrong servants bowed. Read each line of each one, above all right after a join.

<a id="p4"></a>

### 4. A kept result said nothing about the clothes of a crowd

Where: (`digests.py`): each of eight villagers wore the coat of the first one in colors and pieces of their own, and a copy was compared by the name of the item alone. What differs is told as "wears coat as: ..." now.

<a id="p5"></a>

### 5. A test is green on this computer and red on GitHub, for it needs the game and doesn't say so

Where: (`workflow_harness/as_github.py`): it asked for the picture of a metal, for the hit dice of the classes or for an ogre in the palette, and the message was about the picture, not about the game. `runtime\python.exe workflow_harness\as_github.py . windows FILE` runs one test file without the game: do that with each new test, and make up what it needs (`mock.patch.object`).

<a id="p6"></a>

### 6. Tests that wait until a game is closed are no fault

Where: (`workflow_harness/as_github.py`): those with the real Blender leave themselves out beside a running game, and the harness said "skips tests although the game is here". Nothing could be pushed while somebody played. A reason with "game runs" in it now counts as owed: it is noted, told, and done first as soon as no game runs.

<a id="p7"></a>

### 7. A count left out what nothing could make yet

Where: (`hardones.py`): the banners in blue and gold, the thief who kneels, the two guards at the door. So the percentage praised us. Every part of a wish gets its demand, and what no file tells is named at the top of the list.

<a id="p8"></a>

### 8. A word inside another word was counted

Where: (`hardones.py`): a stool was a tool, a meat rack a cart track, the flap of a wing the sound of waves, and any house inside was a castle, so a wish seemed met. The other way around the game's candelabra was no candle and its gusts no wind. `named` begins where a word begins; put new words into `test_a_word_counts_only_where_a_word_begins`, and look at what they find among the game's own names.

<a id="p9"></a>

### 9. "No tool may change \\\\.\\nul"

Where: (`paper.py`): on paper nobody could start a program that isn't heard, such as the hidden browser. Windows calls that place `\\.\nul`, and `Path` finds no name in it: look at the end of the whole path.

<a id="p10"></a>

### 10. A kept result is red only when another one came before it

Where: (`paper.py`, `test_sculpting.py`): the function that makes a made-up world had also switched off the pictures, and nobody switched them on again. What shall be otherwise as long as a world is open goes into `World(instead=((module, "name", what), ...))`. The test makes them in the other order than `kept.py check`, so that such a thing shows.

<a id="p11"></a>

### 11. A kept result can't be made, and alone it is green

The branch was changed while the check ran, by a merge or by putting commits together. Wait for the check, or let it run on a copy of the commit as the harness does.

<a id="p12"></a>

### 12. `'Module' object has no attribute`, and not what really went wrong

Where: (`paper.py`): what stands there for the toolset lacked something that is only asked for after a refusal. Give it that, then look at the refusal.

<a id="p13"></a>

### 13. A method is gone, or gone after the first plan

Where: (`jobs.py`): a new one had the name of an old one of its class, `called`, or of a value that is set later, `self.planned`. The check of the files finds both now, and also a test that never runs because a second one is called the same. Look for a name in all files before you take it.

<a id="p14"></a>

### 14. "The kitchen" takes as long as "the last chamber"

Where: (`roomsense.py`): the way through all rooms was worked out, though there is only one kitchen. Ask for what is slow only when the answer depends on it.

<a id="p15"></a>

### 15. A test is red only on GitHub: "stopped after 4 s" instead of 3

Where: (`test_helper.py`, `harness.py`): since all tests run side by side, a computer there is busy with others. What has to happen at once gets 30 s at least, and is compared with something that would take ten minutes. `harness.hasty` names a test that is in more of a hurry.

<a id="p16"></a>

### 16. "TimeoutExpired" for a script that needs a tenth of a second

Where: (`test_linux.py`, `outside.py`): while other programs filled the owner's computer, one of low priority got no turn for half a minute. A wait that ends by itself costs nothing however long it may be: two minutes for a test that starts programs. `harness.hasty` finds short ones after `wait`, `join`, `timeout=` and `until =`, too.

<a id="p17"></a>

### 17. "Timed out after 300 seconds", and the test is sound

Where: (`harness.py`): beside a game the checks get 5 % of the processor, and what takes one minute takes ten. How long something may take depends on how much of the computer it gets: `patience()` asks for that.

<a id="p18"></a>

### 18. All tests are green on Windows, and the job for Linux is red: "[WinError 2] File not found"

Where: (`test_workflow_harness.py`): the test began git, and under Wine there is none. A test that starts a program asks first whether it is there, with `skipUnless(shutil.which("git"), ...)`. `harness.unasked` finds those that don't, before the push.

<a id="p19"></a>

### 19. A test is green alone and red after another one

Where: (`test_*.py`): something that belongs to all, such as `world.names`, was set and never put back. Use `mock.patch.object` or `addCleanup`.

<a id="p20"></a>

### 20. A test is red only while the computer is busy

Where: (`test_window.py`): it gave the preview 0.7 seconds to appear. Wait for the thing itself, with a limit that is far too long, never for a time.

<a id="p21"></a>

### 21. "Its text was changed by hand", though only the reason was mended

Where: (`kept.py`): the line "accepted" also holds a checksum of the result. It looks like the number of a commit and isn't one. Never write into a kept result: `kept.py accept NAME "why"` does it.

<a id="p22"></a>

### 22. A kept result is red for something on this computer

Where: (`paper.py`): its answer named the game that somebody was playing. On paper nothing around it is seen: no program, no date, no path.

<a id="p23"></a>

### 23. It comes out right alone, and wrong after another one

Where: (`kept.py`, `test_smallgame.py`): the one before had left something in the same made-up game. `test_smallgame.world()` is made once for all: never write into its `files`, take `world().with_files({...})`. `test_a_game_like_it_leaves_it_as_it_is`; the kept results are made in both orders.

<a id="p24"></a>

### 24. After a module on paper each library is asked twice

Where: (`paper.py`): hooks that were wrapped inside were wrapped once more outside. Put back exactly what was there.

<a id="p25"></a>

### 25. A picture can't be saved while a module on paper is open

Where: (`paper.py`): nothing outside of it may be written then, not even `subprocess.DEVNULL`. Do it after the `with`.

<a id="p26"></a>

### 26. A test is green, and nobody ever ran it

Where: (`harness.py`): GitHub has no game, so what needs one is skipped there. The harness runs those here, and one that is skipped here, too, is red.

<a id="p27"></a>

### 27. Checks take four times as long

Where: (`turns.py`): one limit for the processor lay inside of another, and both counted.

<a id="p28"></a>

### 28. "Somebody changed them by hand", though nobody did, or what was there before is the same as what is there now

Where: (`plans.py`, `paper.py`, `rehearsal.py`): on paper and in previews `files()` handed out the very dictionary that the next step writes into. It gives a copy, as the toolset does; `test_what_was_there_before_stays_what_it_was`.

<a id="p29"></a>

### 29. A script with a mistake is green on paper

Where: (`paper.py`): nobody compiled there, and the answer said "compiled" all the same. The game's own compiler comes with the runtime and does it now. A made-up game needs an `nwscript.nss` for it, such as that of the small one; `test_scripts_are_compiled_for_real`.

<a id="p30"></a>

### 30. `'Module' object has no attribute 'pitfalls'`

Instead of the tool's own words, only on paper and only at the second refusal in a row (`paper.py`): the help that comes when an agent is stuck asks the driver for its list of faults, and the driver on paper had none. What the server asks of `session` belongs into `paper.Module` as well; `test_nothing_is_made_where_the_words_are_not_clear` refuses four times.

<a id="p31"></a>

### 31. A test of a library on paper fails with "No tool may change .../data", and alone it is green

Where: (`paper.py`): a test with a played toolset before it had given the server another folder for its data, and that of the libraries (`bench.data`) stayed behind. Both go along now. Test: `test_the_folder_of_the_libraries_goes_along`.

<a id="p32"></a>

### 32. A script of ours was changed, and a test of the made-up game is red: "VARIABLE DEFINED WITHOUT TYPE"

Where: (`test_smallgame.py`): the script uses a name of the game for the first time, and the made-up game has only those that our scripts use. Add it with its number to `NUMBERS`, or to `FUNCTIONS`. `test_every_script_of_ours_compiles_with_its_functions` belongs to what you run after a change to a script.

<a id="p33"></a>

### 33. Every test and kept result of a tool is green, and with the preview on it only answers with an error

Where: (`kept.py`): it was never shown first, and that is the usual way. A library that draws a tool itself (`sees`) needs a kept result with `--shown-first`; `kept.lacks` and the check of the library name the tool that has none.

<a id="p34"></a>

### 34. Keeping a new result is stopped after ten minutes, and half a file is left

Where: (`kept.py`): to find out what it shows, all of it was made once more for each part of a library that ran, to its very end. Now the first answer that is another one is enough. A wish with two suits of armor still takes five minutes: keep it to what it has to show. `test_the_first_other_answer_is_enough`.

<a id="p35"></a>

### 35. On paper each file that is opened costs a little, and together they are the most

Where: (`paper.fence`, `kept.parts`): the hook that hears of each file asked Windows again where the folder for temporary files lies, and who hung what up was looked for in the folders of all libraries. Such a look (`allowed.real`, `Path.resolve`) takes 0.2 ms: do it once, before anybody listens (`SHARED`, `library.hung`).

<a id="p36"></a>

### 36. "0 of 0 kept results are as they were", and all is green

Where: (`kept.py`): the one that was named needs no game, and `--with-game` was asked for, so nobody looked at anything. Now that is refused, with the reason. `test_it_begins_when_somebody_wants_it`.

<a id="p37"></a>

### 37. A new kept result is there, and `test_every_kept_wish_is_on_it` is red

Where: (`trips.py`): docs/SPEED.md has a line for each of them. `trips.py write` makes the page anew, which takes a few minutes. `kept.py new` says it now.

<a id="p38"></a>

### 38. On paper it works, and in the toolset the hak is in use

Where: (`test_guests.py`): the toolset has the haks of its module open, and on paper nobody has. A test of blueprints that leave a hak stayed green although they never left it. Whoever tests what is written into the hak of an open module holds it open, as `setUp` does there.

<br>

<div align="center">

⬅️ [Pitfalls: Shown first, then made](Pitfalls-Shown-first-then-made)  ·  🏠 [Home](Home)  ·  [Pitfalls: Models and pictures](Pitfalls-Models-and-pictures) ➡️

</div>
