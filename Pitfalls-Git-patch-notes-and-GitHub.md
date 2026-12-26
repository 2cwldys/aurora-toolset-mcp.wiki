<img src="images/header-Pitfalls-Git-patch-notes-and-GitHub.svg" alt="Pitfalls: Git, patch notes and GitHub: 22 things that went wrong once, and what keeps them away" width="100%">

22 things that went wrong once, and what keeps them from coming back. Each names the files where it was, and the test that watches over it.

## What do you see?

1. [Seven gigabytes in the next commit](#p1)
2. [A page for the wiki that lies in a library's own folder makes the tests of the code run](#p2)
3. [The first library with a page of its own in the wiki was red on GitHub](#p3)
4. [It is called online, and nobody can see it](#p4)
5. [What somebody wrote on the wiki is gone after the next update](#p5)
6. [A file is nobody's, although a job looks at it](#p6)
7. [A check of a copy looks at the pages of the original](#p7)
8. [The preview of a page from GitHub's interface shows a picture without its version for phones](#p8)
9. [Several pictures side by side in the wiki have gaps, or steps of one point between them](#p9)
10. [A sign on the front page of the wiki has no picture on a phone](#p10)
11. [A test is red only on Linux: "File not found"](#p11)
12. [The wiki is two hundred and sixty updates behind](#p12)
13. [One red check costs the time of all of them once more](#p13)
14. [No module named 'harness', and the file lies right beside it](#p14)
15. [Two branches are green, and what they make together is red](#p15)
16. [The tests grow into the time limit of their job](#p16)
17. [A job is cut off after 15 minutes, and no test waits for anything](#p17)
18. [A job waits for ever for somebody else's server](#p18)
19. [A tool began to read a page of docs, and no job knew](#p19)
20. [Two branches make the same number of a patch note](#p20)
21. [A new folder is looked at by no check](#p21)
22. [What was skipped counts as green](#p22)

<a id="p1"></a>

### 1. Seven gigabytes in the next commit

Where: (`.gitignore`): whatever a script of ours downloads into the project's folder stands in `.gitignore` before the script is there, and `git check-ignore` says whether it does.

<a id="p2"></a>

### 2. A page for the wiki that lies in a library's own folder makes the tests of the code run

Where: (`shelving.py`): the rule for libraries read every file of the folder, also `study/people.md`, while the line `# covers:` of its job leaves study pages out. A page that alone was changed would then have been skipped by a job that looks at it. The rule leaves them to `test_docs.py` and to the search for secrets.

<a id="p3"></a>

### 3. The first library with a page of its own in the wiki was red on GitHub

Where: (`shelving.py`): the check of a library read all of its files, also `study/NAME.md`, and a job that runs these tests doesn't start when only such a page has changed. The page is looked at by `unexplained` now, which the tests of the docs and `shelf.py check` ask. Test: test_a_new_one_has_the_draft_of_its_page_in_the_wiki

<a id="p4"></a>

### 4. It is called online, and nobody can see it

Where: (`wiki.py`): a push had gone through, or only a picture of the page was there. The owner looked, and the page was as before. Online is what the front page shows to somebody without a key: the harness opens it after publishing, and says when the update isn't there. Test: `test_only_what_the_front_page_shows_is_called_online`.

<a id="p5"></a>

### 5. What somebody wrote on the wiki is gone after the next update

Where: (`wiki.py`): the pages were made anew from the docs, and nobody was told that one had been changed by hand. Now what was changed since the last publication is merged into the new pages, and named until it stands in the docs; where both changed the same line, the docs count, and the history keeps the other. Test: `test_what_somebody_writes_by_hand_is_kept`.

<a id="p6"></a>

### 6. A file is nobody's, although a job looks at it

Where: (`test_what_changed.py`): the lines `covers` of all jobs were thrown together before the question, so what one job leaves out with a `!` was left out for all. Each line counts by itself. And a test of the code makes up its own page instead of reading a real one, or its job has to run whenever that page changes. Test: `test_each_file_of_the_project_is_somebody_s`.

<a id="p7"></a>

### 7. A check of a copy looks at the pages of the original

Where: (`make_wiki.py`): the bundled Python has the folder `aurora_mcp` of its own project on its path. In the copy that the harness makes, `import study` took the module of the original, and with it that one's pages. A program puts its own folder before all others: `sys.path.insert(0, ...)`, never `append`. Test: `test_the_wiki_is_made_from_its_own_copy`.

<a id="p8"></a>

### 8. The preview of a page from GitHub's interface shows a picture without its version for phones

Where: (`make_wiki.py`): that interface takes `<picture>` inside of a link apart, the website keeps it whole. Before you mend something that is right, look at a page that is online. There is no test for it: only the live page shows it.

<a id="p9"></a>

### 9. Several pictures side by side in the wiki have gaps, or steps of one point between them

Where: (`wiki_tavern.py`, `room`): a space or a new line between two links is a gap, and widths in rounded percent make each picture a little higher or lower than the next. Put them side by side without anything between them, with a width that is their exact share of the points, and give all of them the same height. Test: `test_the_inn_has_a_door_behind_every_sign`.

<a id="p10"></a>

### 10. A sign on the front page of the wiki has no picture on a phone

Where: (`wiki_tavern.py`, `signs`): GitHub shows Home under another address than all other pages. It mends the address of a link and of a picture there, but not `srcset`, which holds the version for phones. That one needs the whole address of the repository. Test: `test_the_inn_has_a_door_behind_every_sign`.

<a id="p11"></a>

### 11. A test is red only on Linux: "File not found"

Where: (`harness.py`, `unasked`): under Wine there is no git. The check that asks for `skipUnless(shutil.which("git"))` saw `subprocess.run(["git", ..])`, but not a call through `harness.git`. It sees both now. Test: `test_a_test_asks_whether_git_is_there`.

<a id="p12"></a>

### 12. The wiki is two hundred and sixty updates behind

Where: (`workflow_harness/wiki.py`): publishing it was four steps by hand, left for the end. `harness.py ship` does it now once `main` is green. A fresh clone of the wiki also takes the name and address of the computer and not those of the project: they are set before the commit, and an address that isn't the noreply one of GitHub publishes nothing. Test: `test_the_pages_of_the_wiki_are_made_anew`.

<a id="p13"></a>

### 13. One red check costs the time of all of them once more

Where: (`workflow_harness/harness.py`): 1 of 161 checks was red, and after the mend all ran again, for 35 minutes. Each check now has a note of its own at which commits it was green, so only what was red and what the mend touches runs again. Two minutes.

<a id="p14"></a>

### 14. `No module named 'harness'`, and the file lies right beside it

Where: (`all_tests.py`): the bundled Python looks into `aurora_mcp` by itself, but not into the folder of the program that it runs. The tests had only imported that program, which works, and `test.cmd` stopped at once. A program says its own folder to `sys.path` before it imports a neighbor; the workflow harness names each that doesn't.

<a id="p15"></a>

### 15. Two branches are green, and what they make together is red

Where: (`studio.py`, `test_rehearsal.py`): one brought the rule that whoever makes something asks for free names with `hakbox.all_names`, the other a new maker that still asked the disk. No conflict told of it. After a merge the tests of BOTH sides run on what came out, above all those that look at every file.

<a id="p16"></a>

### 16. The tests grow into the time limit of their job

Where: (`all_tests.py`): one file after the other took 13 of 15 minutes. They run side by side now, as many as the computer has room for. A test may therefore lean on nothing that another file does at the same time: no fixed port, no file in this folder, no fixed wait.

<a id="p17"></a>

### 17. A job is cut off after 15 minutes, and no test waits for anything

Where: (`checks.yml`): it had needed 14 the day before, and GitHub's computers are now and then a fifth slower. `harness.py look` says that a job took longer than it may, which sounds like a test that hangs: compare with how long it took before. Two computers share the tests now, `all_tests.py --part 1/2`. Whoever adds a third adds it in the workflow, too: `test_the_computers_that_share_the_tests_do_all_of_them`.

<a id="p18"></a>

### 18. A job waits for ever for somebody else's server

Where: (`checks.yml`): the packages of Wine never came, and the whole job stood still for its 25 minutes. A step that loads something has a limit of its own and a second and third try, and `harness.py look` names the step at which a job was stopped.

<a id="p19"></a>

### 19. A tool began to read a page of docs, and no job knew

Where: (`checks.yml`): `look_up` opens docs/PITFALLS.md, but the jobs that test it named only docs/ENGINE.md. GitHub would have skipped them when that page alone changes. What a tool opens belongs into the line `# covers:` of each job that runs its tests. The workflow harness compares that line with the files the tests really opened.

<a id="p20"></a>

### 20. Two branches make the same number of a patch note

Where: (`notes.py`): whoever is merged later takes the next free one.

<a id="p21"></a>

### 21. A new folder is looked at by no check

Where: (`test_what_changed.py`): each has a list of its own of what is code. A test asks all of them.

<a id="p22"></a>

### 22. What was skipped counts as green

Where: (`what_changed.py`): only a commit whose runs have all ended, with no red job, is one to compare with.

<br>

<div align="center">

⬅️ [Pitfalls: The toolset's windows](Pitfalls-The-toolset-s-windows)  ·  🏠 [Home](Home)

</div>
