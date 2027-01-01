# Documentation migration history

Finished work from the [migration plan](migration-plan.md): settled questions, notes about finished pages, and older log entries. Like the
plan, it is for agents and maintainers, and is not published.

**There is no need to read all of this.** Search it for a page's name before you change that page or raise a question about it. What is
still to do is in the plan. Rows and entries were moved here unchanged, so "below" and "above" may refer to the plan, and some "next" steps
are done.

## Finished phases

### Phase 0: groundwork

- [x] Fix the 10 broken deep links to the old site (list below)
- [x] Exclude `AGENTS.md` in `_config.yml`, otherwise Jekyll will publish it
- [x] Get the local Jekyll build working. Liquid 4.0.3 crashes on Ruby 3.2 and later, so `Gemfile.lock` now has
      4.0.4. On a new machine, run `bundle install` first
- [x] Delete the stale `_site/` folder and rebuild it. `./deploy.py` uploads whatever is in `_site/`
- [x] Fix the build step in the GitHub workflow. `jekyll/builder:latest` no longer contained the gems in
      `Gemfile.lock`, so it now uses `ruby:3.2` and installs them. Tested in Docker and on GitHub
- [x] Confirm on GitHub that the build and deploy work. Commit `e5ab49d` was deployed on 2026-12-24
- [x] Delete the old `deploy.py` from the web server (Emily, 2026-12-24). Uploads never delete files, so removed or renamed pages also
      have to be deleted there by hand
- [x] Human: write the label for the AI-authored skills. Emily's text is in `_how_to_guides/agentic_skills.md`; other
      pages that link to a skill can link there

Links fixed on 2026-12-24: `_how_to_guides/access_test_data.md`, `batch_mode.md`, `filter_varying_output.md`,
`gather_output_files.md` (2), `run_tests_sequentially.md`, `texttest_cli.md`; `_tutorials/hello_world.md`;
`tutorials/index.md`; `articles/index.md`.

### Phase 1: core concepts

What everyone needs to set up a suite. The pilot, `file_formats`, `about_testsuites`, `install_texttest`,
`texttest_sandbox`, `run_dependent_text`, `extra_files` and `getting_started` are done.

## Finished pages

| Old page | Read | Phase | Destination | Status | Notes |
|---|---|---|---|---|---|
| `file_formats` | full | 1 | Reference: `_reference/file_formats.md` | done | Pilot. Reviewed and edited by Emily |
| `about_testsuites` | full | 1 | Reference: `_reference/test_suites.md`. How-to: `_how_to_guides/multiple_runs.md`, `_how_to_guides/update_test_suites.md` (scripts, and transferring tests) | done | Outdated personal config advice left out, and four other sentences flagged below. Emily has edited the pages, and links between them and to other pages have been added. Glossary kept at the top of the reference page; it could be its own page |
| `texttest_sandbox` | full | 1 | Reference: `_reference/sandbox.md`. How-to: `_how_to_guides/configure_logging.md` (logging example and appendix) | done | `access_test_data.md` kept as the short introduction, and linked both ways. Sentences flagged below |
| `run_dependent_text` | full | 1 | Reference: merged into `_reference/scrubbing.md` | done | Added what ours lacked: pattern rules, PREVLINES, WORD, MATCH, spaces in the sandbox path, unordered text, multiple operating systems and floating point. The introduction, and descriptions that ours already covers, were not copied. `run_dependent_text` changed to `scrubbers` in the added text. Sentences flagged below |
| `extra_files` | full | 1 | Reference: `_reference/extra_files.md` | done | `gather_output_files.md` kept as the short introduction, and linked both ways. `run_dependent_text` changed to `scrubbers`. Emily has edited the page and moved the catalogue section to the top. Flagged sentences below |
| `install_texttest` | full | 1 | Getting started: `install_windows.md`, `install_linux.md` (also source package), `install_macos.md` | done | Edited by Emily. Replaces our older text, except the introduction and EC2 advice on the Mac page. `TEXTTEST_HOME` section left out, since `test_suites.md` covers it. Sentences flagged below |
| `getting_started` | full | 1 | Merge into `_tutorials/configure_new_system_under_test.md`. Corrections only in `hello_world.md` | done | Edited by Emily. See "How `getting_started` was split" below |
| `guide_to_texttest_ui` | full | 2 | Reference: `_reference/interfaces.md` | done | `texttest_cli.md` kept as the short introduction to the console, and linked both ways. The link to the old site for the personalising page needs changing when that is migrated. Sentences below |
| `static_gui` | full | 2 | Reference: `_reference/static_gui.md`, `_reference/test_selection.md` (the "Selection" tab, filters and filter files) | done | Split because the filters also work on the command line and in batch mode. Uses our existing screenshot instead of the old one. `run_dependent_text` changed to `scrubbers`. Sentences below |
| `dynamic_gui` | full | 2 | Reference: `_reference/dynamic_gui.md` | done | Edited by Emily, with four related how-to guides: `failures_in_ci.md`, `make_a_release_version.md`, `platform_differences.md` and `test_subset.md`. The 4.5 and trunk versions differ only in line endings. Uses our existing screenshot instead of the old one. Links to the old site for the personal preferences table and batch mode email need changing when those are migrated. Sentences below |
| `automatic_failure_interpretation` | full | 2 | How-to: `_how_to_guides/known_bugs.md` (the dialog, reruns, finding reported bugs). Reference: `_reference/automatic_failure_interpretation.md` (core files, bug systems, file format, advanced settings) | done | Edited by Emily. The 4.5 and trunk versions are the same. Bugzilla left out, including the general example for `bug_system_location`, which used it. The link about site-specific config files needs changing when `personalising_ui` is migrated. Sentences below |
| `versions_and_version_control` | full | 2 | Reference: `_reference/versions.md`, `_reference/checkouts.md` and `_reference/version_control.md` (the Git and Mercurial integration). How-to: `_how_to_guides/flaky_tests.md` (`-cp`), written by Emily | done | Edited by Emily. Split because versions and checkouts are separate topics. The 4.5 and trunk versions are the same. Bazaar and CVS left out. The link to the old site about batch mode needs changing when `running_texttest_unattended` is migrated. Sentences below |
| `measuring_system_resource_usage` | full | 2 | Reference: `_reference/system_resource_usage.md` | done | Kept as one page, since the steps and settings are interwoven. The 4.5 and trunk versions are the same. `run_dependent_text` changed to `scrubbers`. Uses the screenshot already in `extra_files.md`, which is the same image. Emily wrote the how-to guide `catch_slowdowns.md`. Links to the old site for the config table and batch mode need changing when those are migrated. Sentences below |
| `running_tests_in_parallel` | full | 2 | How-to: first section merged into `_how_to_guides/run_tests_sequentially.md`. Reference: `_reference/grid_engines.md` and `_reference/ec2_cloud.md` | done | The 4.5 and trunk versions are the same. The EC2 sections and the cloud screenshot are on their own page. Edited by Emily. The anchors `-l` and `queue_system_max_capacity` are in the how-to. Nomad is missing: see the gaps. Sentences below |
| `troubleshooting` | full | 2 | How-to: `_how_to_guides/troubleshooting.md` | done | Edited by Emily. The 4.5 and trunk versions are the same. No links on this site went to the old page. The link about home directories needs changing when `personalising_ui` is migrated. Sentences below |
| `running_tests_remotely` | full | 2 | Reference: `_reference/running_tests_remotely.md` | done | Reference instead of a how-to, since it mostly describes settings. The 4.5 and trunk versions are the same. Edited by Emily, with two examples. Linked both ways with `grid_engines.md`. The second example needs testing in the GUI: see below. The link to the old site for the config table needs changing in phase 3. Sentences below |
| `running_texttest_unattended` | full | 2 | Reference: `_reference/batch_mode.md` (introduction, exit codes, which tests to run, console output, example config file), `_reference/html_report.md`, `_reference/ci_integration.md` (external formats, Jenkins, Azure DevOps, GitLab), `_reference/email_report.md`, `_reference/reconnecting.md` and `_reference/killing_tests.md` | done | Edited by Emily, who also wrote the how-to guides `collate_results_from_several_platforms.md` and `collate_results_from_several_runs.md`. The 4.5 and trunk versions are the same. Split by topic, as reference, since it mostly describes settings. The example config file was an image, now text. Uses the old email screenshot from 2005. The links to the old site for site-specific config files (`email_report.md`), the config table (`html_report.md`) and the Java page (`ci_integration.md`) need changing when those are migrated. GitHub Actions is missing: see the gaps. Sentences below |

**How `getting_started` was split.** The 4.5 and trunk versions are the same.

- "Creating an Application" and "What next?" are in `configure_new_system_under_test.md`. Its existing paragraph about
  writing tests is now under the old heading "Creating a Test".
- Left out: sentences about the course material and the hello world program, the description of the empty static GUI, and
  the last sentence, which refers to a table on the old page.
- "Creating a Test" and "Running a Test" were not migrated, since `hello_world.md` covers them.
- `hello_world.md` only got corrections, and is shorter than before.
- Emily added the section "TextTest starter script", and a paragraph about keeping all tests in a central folder.

## Settled gaps

| Gap | Skill to link to meanwhile | Status |
|---|---|---|
| Introduction to using the skills themselves | - | done: `_how_to_guides/agentic_skills.md` |
| Mac installation: `install_macos.md` suggests EC2 if PyGObject fails. Still good advice? | `texttest-install` | done: Emily is keeping it, with Homebrew as the preferred way |
| How-to guide: setting up a small selection of test cases to run while working on a certain feature. It should link to the reference page `_reference/test_selection.md`, and that page should link back | `texttest-running-tests` | done: Emily wrote `_how_to_guides/test_subset.md`. Linked both ways |
| How-to guide: noticing when the system gets slower | `texttest-performance` | done: Emily wrote `_how_to_guides/catch_slowdowns.md`, about CPU time on Unix. Linked both ways. It doesn't cover memory or values extracted from log files |

## Settled sentences

| Page | Sentence | Problem | Status |
|---|---|---|---|
| `file_formats`, "Examples" | "The TextTest download includes a test suite for itself." | TextTest 4.5.0 installed with `uv` does not include it. The self-tests are in https://github.com/texttest/selftest. The quick guide (`doc/quick_start.txt`) is included | done: Emily rewrote the section |
| `file_formats`, "Dictionary Entries" | 'For example "run_dependent_text" has this form' | Still works, but `scrubbing.md` uses the newer alias `scrubbers`. Say that they are the same setting, or change the examples? | done: Emily added a note |
| `about_testsuites`, "Config Files" | "On UNIX, provide a file called ".texttest" in your home directory. On Windows, put a file called ".texttest" somewhere..." | Wrong for 4.5.0, which reads `~/.texttest/config` and ignores a file called `.texttest`. **Left out of the new page,** which links to `configure_editor.md` instead. That page doesn't mention `TEXTTEST_PERSONAL_CONFIG`, which is the folder containing the file | done: added a sentence linking to the old site's explanation. Update the link when `personalising_ui` is migrated |
| `about_testsuites`, "The Root Directory" | 'If the command line option "-d" has been set, use the value of that.' | In 4.5.0 `TEXTTEST_PATH` takes priority over `-d`. Geoff says `-d` should win, so the text is right and this is a bug in TextTest (`OptionFinder` in `testmodel.py`) | text stays; reported as https://github.com/texttest/texttest/issues/209 |
| `about_testsuites`, "Test Cases" | "`traffic.<app>` - These are used to capture interaction with third party products" | The list leaves out the newer names `externalmocks`, `pythonmocks` and `httpmocks` | done: Emily added them |
| `about_testsuites`, "Analysing and updating" | "The above example will naturally replace all instances of "bad" with "good"" | On the command line, 4.5.0 shows each change and asks whether to approve it | done: Emily decided it isn't worth mentioning |
| `about_testsuites`, "Config Files" | "Unfortunately we don't currently have a full list of which ones these are" | Is this still true? | done: Emily confirms there is still no list, so the text stays |
| `install_texttest`, "Things you need to set..." | "not much will happen if it isn't set" (TEXTTEST_HOME) | Wrong for 4.5.0, which falls back to the current directory. **Section left out;** the Linux page links to `test_suites.md` | done: Emily agreed to leave it out |
| `install_texttest`, "Linux" | 'which default to "tkdiff" and "emacs" respectively' | 4.5.0 looks for `tkdiff`, `kdiff3` and `meld` in that order, and uses `$EDITOR` before `emacs` | done: Emily decided to remove the defaults from the sentence |
| `install_macos.md` | Link to the PyGObject instructions for macOS | They install `gtk4`, but TextTest 4.5.0 asks for GTK 3 (`controller.py`). Readers probably need `brew install pygobject3 gtk+3`; not tested on a clean Mac | done: Emily added a note with the command |
| `index.md`, "Command-line tools" | "3.6 or higher" | 4.5.0 needs Python 3.9 or higher | done: changed to 3.9 |
| `texttest_sandbox`, "What happens to the sandbox..." | 'checking the "keep temporary write directories" box in the "side effects" tab' | In 4.5.0 the box is "Keep temporary write-directories" and the tab is "Advanced" | done: corrected, agreed by Emily |
| `texttest_sandbox`, "What happens to the sandbox..." | 'Running in batch mode automatically selects "keeptmp" mode' | True, but the next batch run removes the directory kept by the previous one, unless `-keeptmp` is given explicitly. Worth mentioning? | done: Emily added a note |
| `texttest_sandbox`, "Making partial copies" | 'check the "Ignore catalogue when isolating data" box' | The label in 4.5.0 is "Ignore catalogue file when isolating data" | done: corrected, agreed by Emily |
| `texttest_sandbox`, "Making partial copies" | "(UNIX only)" | According to the 4.5.0 source, the setting is accepted on Windows but copies everything. Not run on Windows | done: Emily added a note and removed "(UNIX only)" from the heading |
| `texttest_sandbox`, "Introduction" | "which in turn defaults to the value of $HOME/.texttest/tmp" | In 4.5.0 the default is `$TEXTTEST_PERSONAL_CONFIG/tmp`. That is the same place unless the variable is set | done: original wording restored, with the 4.5.0 path |
| `texttest_sandbox`, "Configuring the copy operation" | "From TextTest 3.25 it is also possible to refer to environment variables" | Old version reference. The feature works in 4.5.0. Drop the version? | done: version dropped, agreed by Emily |
| `texttest_sandbox`, "Ignoring parts of test data" | "If it is version controlled via CVS" | Dated example | done: Emily decided to leave it |
| `texttest_sandbox`, logging example (now `configure_logging.md`) | "Up to TextTest 3.10 there was a separate mechanism...", and "For consistency with TextTest 3.10 we will choose "logging"" | History that new readers don't need, but it is the page's introduction, so it needs a human rewrite | done: Emily rewrote the introduction |
| `texttest_sandbox`, logging example (now `configure_logging.md`) | 'selecting "create file" from the popup menu' | The action in 4.5.0 is called "Create/Import" | done: corrected, agreed by Emily |
| `run_dependent_text`, PREVLINES | "remove <number_of_lines> lines of text before the match. The count does not include the line matched" | In 4.5.0 the matching line is removed as well, which the text doesn't say. The count itself does not include it: `{PREVLINES 1}` removes 2 lines, the match and the one before | done: original text restored, plus "The matched line is also removed." (suggested by an agent, reworded and approved by Emily) |
| `run_dependent_text`, "INTERNAL writedir" | "this is now the default "HOME" location on Windows" | "Documents and Settings" was used up to Windows XP | done: Emily reworded it |
| `run_dependent_text`, floating point | - | The setting `floating_point_split` ("Separator to split at when comparing floating point values") is not documented on the old page | done: added with TextTest's own description, quoted from the source, agreed by Emily |
| `scrubbing.md`, "Remove a particular line" | `stdout:{LINE 0}` to scrub the first line | Lines count from 1. In 4.5.0 `{LINE 0}` does nothing | done: changed to `{LINE 1}` |
| `extra_files`, "The Severity of Differences" | "If the entry is not present, both "stdout" and "stderr" files will be given severity 1, while everything else will have severity 99." | In 4.5.0 `usecase` also has severity 1, and `performance` and `catalogue` have 2. | done: corrected sentence restored (suggested by an agent, approved by Emily) |
| `extra_files`, "Generating a catalogue" | "TextTest will then search the result file indicated by "log_file" for matches with this string, and assume the process ID immediately follows it." | In 4.5.0 the line must start with the string, and the process ID must come last, after " : ". `Process ID : 1234` and `Process ID : name : 1234` work, but `Process ID 1234` is ignored. | done: corrected sentence restored, with an example (suggested by an agent, approved by Emily) |
| `extra_files`, "Binary Files" | "no attempt will be made to filter them" | In 4.5.0 a scrubber for the file is still applied, so a test can pass although the binary files differ. Is the text wrong, or is this a bug in TextTest? | done: "filter them or" removed, agreed by Emily |
| `extra_files`, "Running an arbitrary script" | "you can create a directory "site/libexec" and scripts in there will be found also" | According to the 4.5.0 source, this has to be inside the installed `texttestlib` package. It is not found in the test suite or in `TEXTTEST_HOME`. `texttest_config_modules/libexec` in the test suite does work. | done: changed to `texttest_config_modules/libexec` in the test suite, agreed by Emily |
| `extra_files`, "Collecting multiple related files" | "a quick way to collate all files and preserve their names" | Dots in the names become underscores: `data1.dump` is saved as `data1_dump.<app>`. Files in subdirectories are not collected. | done: note added (suggested by an agent, approved by Emily) |
| `extra_files`, "Discarding files" | "which it probably is if it was created with 3.18 or earlier" | Old version reference. `test_suites.md` says that the classic scheme is still the default. | done: Emily reworded it |
| `extra_files` | "since TextTest 3.28 this will now generate a warning", and "catalogue files are always created from version 3.6 and onwards" | Old version references. Both behaviours are the same in 4.5.0. Drop the versions? | done: Emily removed 3.6, and agreed to drop 3.28 |
| `extra_files`, "New Files and Missing Files" | "Saving such a result" | TextTest 4.5.0 and the rest of the page say "approve" | done: changed to "Approving", agreed by Emily |
| `hello_world.md`, "Starting the TextTest Static GUI" | 'you can see the config file we created earlier, and a "personal config file"' | In 4.5.0 "Personal Files" is only shown if the reader already has a personal config file. New users won't see it | done: mention removed, agreed by Emily |
| `hello_world.md`, "Creating a test case" | 'You can click the "Approve" button or select "Approve" from the right menu.' | Unclear. In 4.5.0 "Approve" is on the toolbar, the "File" menu and the right-click menu. Perhaps "right-click menu" was meant? | done: changed to "right-click menu", agreed by Emily |
| `hello_world.md`, "Creating a test case" | "It should be the same as this hello world example" | The `config.hello` in the example differs: it has no `interpreter`, and adds `config_module:default` to run tests in series. Change the example repository, or the sentence? | done: changed to "similar to", agreed by Emily |
| `hello_world.md`, "Creating a test case" | "Fill in a test name `smoke`" | The screenshots, and "the Smoke test" later in the text, have a capital S. The example repository uses `smoke` | done: text now uses `smoke` throughout. The screenshots are listed below |
| `hello_world.md`, "Creating a Hello World program" | `python hello.py`, and `interpreter:python` | Many Macs and Linux machines only have `python3`, so both would fail there. Is it worth changing? | done: Emily decided to drop the `interpreter` line and its paragraph. 4.5.0 chooses `python` for `.py` files by itself, so readers with only `python3` still have to adapt |
| `hello_world.md`, "Creating a test case" | "or similr" | Typo | done |
| `configure_new_system_under_test.md`, "Creating an Application" | "just run `texttest`" | The paragraph before it, which was already on the page, says to start TextTest with the project's `start_texttest` script. The page also doesn't say how to create the script, and TextTest doesn't create it. | done: Emily added the section "TextTest starter script", based on an agent's draft. Question 9 for Geoff asks whether `--new` could create the scripts |
| `configure_new_system_under_test.md`, "Creating an Application" | "just run `texttest`, providing the `--new` option" | Didn't say where to run it | done: "in your project's top folder" added (suggested by an agent, approved by Emily) |
| `guide_to_texttest_ui`, "Interactive Mode and Batch Mode" | "Interactive mode now consists primarily of the PyGTK GUIs" | 4.5.0 uses PyGObject with GTK 3 | done: "PyGTK" removed, decided by Emily |
| `guide_to_texttest_ui`, "Choosing an interactive mode" | "indeed the very early versions were actually Bourne shell scripts!" | History that new readers may not need | done: Emily decided to keep it |
| `guide_to_texttest_ui`, "Choosing an interactive mode" | "(anyone on Windows will find any other way of operating painful, probably)" | Is this still the advice? | done: Emily decided to keep it |
| `static_gui`, "How to start the Static GUI" | "(by default, emacs on UNIX and notepad on Windows)" | 4.5.0 uses `$EDITOR` before `emacs`, and Notepad++ or WordPad before notepad | done: defaults removed, decided by Emily |
| `static_gui`, "How to start the Static GUI" | 'use "Create File" from the popup menu' | The action in 4.5.0 is called "Create/Import" | done: corrected, agreed by Emily |
| `static_gui`, "How to start the Static GUI" | "create new files of either of the three types" | Doesn't say which three types, and the dialog in 4.5.0 has a different choice: copy a file or directory, create an empty file, or create an empty directory | done: Emily reworded it |
| `static_gui`, "Running Tests from the Static GUI" | 'a tab called "Running" which will have three sub-tabs' | The 4.5.0 source only creates "Basic" and "Advanced" | done: changed to two, agreed by Emily |
| `static_gui`, "Refreshing the test suite from files" | "(which cannot be done from the GUI - yet...)" | 4.5.0 has a "Git Pull" menu item | done: removed, agreed by Emily |
| `static_gui`, "Description of all test selection filters" | 'This can also be done on the command line via "-a"' | `-a` only accepts the exact application extension, not a substring or regular expression | done: note added (suggested by an agent, approved by Emily) |
| `static_gui`, "Reusing such selections" | "-funion,-fintersect and -finverse to create intersections,unions and inverses" | The first two are in the wrong order | done: swapped, agreed by Emily |
| `static_gui`, "Description of all test selection filters" | 'This replaces the previous "Test Suites Containing"' | Old version reference | done: Emily is keeping it, since it explains the name of the flag `-ts` |
| `static_gui`, "Handling Dynamic GUI errors" | "You can now (3.16 onwards) in fact write anything" | Old version reference. Drop the version? | done: Emily removed it |
| `static_gui.md`, "How to start the Static GUI" | "if no test cases can be found in the current directory or one below" (new text) | The dialog depends on finding an application (a `config.<app>` file), not test cases. In 4.5.0 an application without tests is loaded as usual. Change "test cases" to "test applications"? | done: Emily changed it to "config files" |
| `dynamic_gui`, "Viewing Tests" | "These default to "tkdiff", "xterm -e tail -f" and "emacs" respectively on UNIX systems, "tkdiff", "baretail" and "notepad" on Windows." | 4.5.0 also looks for `kdiff3` and `meld`, uses `$EDITOR` before `emacs`, and Notepad++ or WordPad before notepad | done: sentence removed, agreed by Emily |
| `dynamic_gui`, "Viewing Tests" | 'viewed with "xemacs" rather than the default "emacs"' | Same | done: "the default" removed, agreed by Emily |
| `dynamic_gui`, "Viewing Tests" | "If several files differ they will be displayed in alphabetical order." | According to the 4.5.0 source, `stderr` (or `errors`) comes first by default, and changed files come before new and missing ones. The rest are alphabetical | done: Emily changed it to "(after stderr)" |
| `dynamic_gui`, "The Status tab..." | "can be configured using the config file list entries "hide_test_category" and "show_test_category"" | According to the 4.5.0 source, they are only read from the personal config file | done: changed to "personal config file", agreed by Emily. Also changed in "The Test Tree View", which refers to the same settings |
| `dynamic_gui`, "The Status tab..." | "In this example there is only one file anyway." | Refers to the old screenshot, which is not used here | done: left out |
| `dynamic_gui`, "Approving Test Results" | "It was known as "Save" up until TextTest 3.26", and "(this corresponds to the default behaviour with TextTest 3.20 and earlier)" | Old version references | done: removed, agreed by Emily |
| `dynamic_gui`, "Plugging in python developer tools" | "It's no longer necessary to use this to measure coverage..." | History | done: removed, agreed by Emily |
| `dynamic_gui`, "TextTest's icons" | The whole section | About a redesign in 3.27, but `retro_icons` still exists in 4.5.0 | done: kept, agreed by Emily |
| `platform_differences.md` | "When you run the tests it will automatically look for the approved files for the platform you are running on" | Only if `home_operating_system` is set, and only on the other platform. Tried with 4.5.0 on a Mac: `stdout.app.posix` was used with `home_operating_system:nt`, but ignored with `posix` or without the setting. `posix` also covers macOS, so Linux and Mac can't be told apart this way | done: Emily added the setting and macOS |
| `failures_in_ci.md` | "`.texttest/tmp` which is the default place TextTest will look" | It is `~/.texttest/tmp`, in the home directory. According to the 4.5.0 source, the directory field can then be left empty, but if there are several runs in the directory, all of them are opened. A separate, empty folder avoids that | done: Emily corrected the path |
| `make_a_release_version.md`, "Storing a version" | "select all the relevant test cases and then "Approve As..."" | According to the 4.5.0 source, only failed tests can be approved, and by default only the files that differ. If the tests pass at release time there is nothing to store. The dialog can instead back up the old results under a version name when they are replaced later | done: Emily rewrote it to store the old approved files under a version name |
| `make_a_release_version.md`, "Updating all tests..." | "the Approve button should update the files for that version too" | According to the 4.5.0 source, "Approve" overwrites the file that was compared. If the test has no file for that version, this is the shared file. "Approve As..." with the version avoids that | done: Emily added that version files must already exist |
| `make_a_release_version.md` | - | Dots separate versions, so a name like `1.0` means versions `1` and `0`. In a test with 4.5.0, `-v 0.1` used `stdout.app.1.0`. Advise against dots in names? | done: Emily added a warning |
| `troubleshooting`, step 3 | "uncomment both a line like "#level=INFO" and a line like "#args=(...)"" | Doing exactly this makes 4.5.0 crash with `DuplicateOptionError`, because each section already has the line `args=(os.devnull, 'a')`. That line must be removed or commented out as well. Tried on Python 3.14 | done: Emily added removing the line in the section being enabled. Tried with 4.5.0 for "run test", and the log is written |
| `troubleshooting`, step 2 | "from the texttest release directory (under source/log)" | In an installed 4.5.0 the file is in `texttestlib/log`, inside Python's `site-packages` | done: corrected by Emily |
| `troubleshooting`, step 5 | "If you are set up to run tests in parallel via a grid..." | 4.5.0 runs tests in separate processes by default, also without a grid. With only `-x`, the "run test" log was empty. It needed `-l` or `-xs` as well, so this advice applies to everyone | done: Emily reworded it |
| `troubleshooting`, "Advanced logging configuration" | "copy them to your personal configuration directory" | They must go in its `log` subdirectory. A `logging.console` file directly in the personal configuration directory was ignored | done: corrected by Emily |
| `troubleshooting`, "Getting a Python stack out..." | "Unfortunately Python doesn't have a native way to do this" | Python has had `faulthandler` since 3.3. SIGQUIT works as described in 4.5.0 | done: Emily reworded it to "On Windows it's not so easy". `faulthandler` can't be triggered from outside a hanging process on Windows (`register()` is not available there). The suggestion of `faulthandler` was an agent's mistake |
| `troubleshooting`, "If you're still stuck..." | "It's time to mail the TextTest mailing list at sourceforge. We should be able to respond within a day or so." | Is this still the best place, or should it be GitHub issues? | done: Emily is keeping the mailing list |
| `run_tests_sequentially.md`, "Solution 2" | "Why this works is a little obscure to me." | The migrated section now explains it | done: approved by Emily |
| `running_tests_in_parallel`, "On a single machine" | "Unlike the default configuration, the tests will not naturally finish in order." | "The default configuration" means `config_module:default`, which is not what you get by default on a multicore machine | done: Emily reworded it |
| `running_tests_in_parallel`, "Using a Grid Engine" | "Three implementations of this are provided", and 'to "SGE", "LSF", or "condor"' | Nomad makes four, once it is released | done: Emily rewrote it as a list, with Nomad |
| `running_tests_in_parallel`, "Using a Grid Engine" | "Acquiring machines and setting up NFS and the grid engine may be quite a large task though... it's probably a good idea to look into using a cloud instead" | Recommends the cloud, which may not work any more | done: Emily is keeping it, although `ec2_cloud.md` says that the cloud setup is unused and very out of date |
| `running_tests_in_parallel`, "Using a Grid Engine" | Link to SGE | The site is gone. The link now goes to a copy at web.archive.org from 2021. The LSF and HTCondor links go to their current pages. Is there a better page for SGE? | done: Emily removed the link |
| `running_tests_in_parallel`, "Multiple machines" | "There are two basic setups here", "new in TextTest 3.27", and later mentions of the cloud | Presents the cloud as an equal choice | done: Emily reworded it, and says on `ec2_cloud.md` that the cloud setup is out of date |
| `running_tests_in_parallel`, "General usage patterns" | '"-l 2" to "If enough tests"' | On the command line in 4.5.0, `-l 2` submitted a single test although `queue_system_min_test_count` was 3. According to the source, it needs the number of tests, which only the static GUI passes on | done: Emily confirms that this is not a bug in TextTest. The text stays |
| `running_tests_in_parallel`, "Additional configuration for the slave process" | 'which defaults to just running "texttest.py"' | In 4.5.0 the default is the same program as the master was started with | done: corrected by Emily |
| `running_tests_in_parallel`, "Additional configuration for the slave process" | "From TextTest 3.23 enabling self-diagnostics...", "It is no longer automatically inferred", and "since TextTest 3.27 the recommended way" | Old version references | done: Emily removed the versions |
| `running_tests_in_parallel`, "Batch Mode with a grid engine", and "Using a grid engine when..." | "Both grid engines" | Means SGE and LSF, but there are more | done: Emily reworded both |
| `running_tests_in_parallel`, "CPULIMIT, RUNLIMIT..." | "if you aren't going to get tests spuriously failing" | Hard to follow. It ended with a colon and nothing after it, which is now a full stop | done: Emily reworded it |
| `running_tests_in_parallel`, EC2 sections (now `ec2_cloud.md`) | The whole page | TextTest needs `boto`, which can't be imported with Python 3.12 or 3.14. It could with 3.9 and 3.11. Nothing else was tried. Say so, or don't publish the page? | done: Emily wrote an introduction saying that it is unused and out of date |
| `running_tests_in_parallel`, EC2 sections (now `ec2_cloud.md`) | "easy_install boto", and "sudo easy_install texttest" | `easy_install` is obsolete | done: Emily removed it |
| `running_tests_in_parallel`, EC2 sections (now `ec2_cloud.md`) | "EC2 charges every time an instance is stopped and started" | Probably outdated. Not checked | done: Emily reworded it |
| `grid_engines.md`, "Using a Grid Engine" (new text) | "Nomad is only recently added" | The installed 4.5.0 crashes with `ModuleNotFoundError` for `queue_system_module:nomad`. Say that it needs a later release? | done: Emily reworded it, without naming a release. Add that with the Nomad documentation |
| `grid_engines.md`, "Using a Grid Engine" (new text) | "HTCondor is newer" | Condor dates from the 1980s, before SGE. Perhaps the TextTest support is what is newer? | done: Emily removed it |
| `grid_engines.md`, "Batch Mode with a grid engine" (new text) | "All grid engines can be set up to send this signal" | The original only said this about SGE and LSF. Not checked for HTCondor or Nomad | done: Emily changed it to "Many" |
| `measuring_system_resource_usage`, "Extracting other system resource usage..." | "you need to provide the whole string up to the word beforehand, not just a part of it", and "if the second colon were omitted, this would not work" | Wrong for 4.5.0: `Time taken to load` without the colon, and even `Time taken`, both found 40 in the example | done: Emily removed both sentences |
| `measuring_system_resource_usage`, "Statistical reports..." | "There are two plugin scripts for this" | 4.5.0 only has `performance.PerformanceStatistics`. `performance.ShowMemoryUsage` is gone, and the text never describes it | done: Emily reworded it |
| `measuring_system_resource_usage`, "Introduction" | "a small result file... containing a single line", and the example "CPU time   : 30.39 seconds on apple" | In 4.5.0 the `performance` file has a second line, "Real time", and the unit is written "sec.". Files extracted from logs do have a single line | done: Emily reworded it and updated the example |
| `measuring_system_resource_usage`, "Choosing the default performance measure" | "Which measure is displayed in the Text Info panel" | According to the 4.5.0 source, the panel shows the CPU time and all extracted measures, whatever this setting is. Not checked in the GUI | done: Emily removed the item |
| `measuring_system_resource_usage`, "Approving System Resource Usage Files" | "it is possible to approve an average... fire up the "Approve As..." dialog" | In 4.5.0, answering "a" at the console prompt always stores the average (80 and 40 gave 60), while `-o` stores the exact value. According to the source, the GUI stores the exact value by default. Worth mentioning? | done: Emily added a sentence about the console |
| `measuring_system_resource_usage`, "Extracting other system resource usage..." | - | Not documented: if the text is found several times, 4.5.0 adds up times, but takes the maximum for memory. Any id containing "mem" counts as memory for this, for the unit and for the default machines. Worth mentioning? | done: Emily added both |
| `measuring_system_resource_usage`, "Identifying which file to search in" | The example with `cputime:stdout` | This only has an effect if `cputime` is also in `performance_logfile_extractor`, which the earlier example doesn't have. `load_time:stdout` would match it | done: Emily changed it to `load_time:stdout` |
| `measuring_system_resource_usage`, "Extracting..." and "Identifying..." | "since TextTest 3.23" and "Since TextTest 3.22" | Old version references. Both features work in 4.5.0. Drop the versions? | done: Emily removed the versions |
| `measuring_system_resource_usage`, "Comparing System Resource Usage Files" | "at some point this will be applied in the GUI also" | According to the 4.5.0 source it still only affects the HTML report. Drop the promise? | done: Emily is keeping it |
| `automatic_failure_interpretation`, "Known Bugs" | - | Not documented: in 4.5.0 a run where the only failures are known bugs has exit code 0. Internal errors give 1. Worth saying, for CI? | done: Emily added it |
| `automatic_failure_interpretation`, "Known Bugs" | "since TextTest 3.23", and "as versioned files used to up to version 3.10" | Old version references. Drop them? | done: Emily removed the versions |
| `automatic_failure_interpretation`, "Collecting Core Files" | "This will just happen." | Only if the operating system writes core files to the current directory with a name starting with "core" (from the source, and general knowledge about Linux and macOS). Reword? | done: Emily reworded it |
| `automatic_failure_interpretation`, "Collecting Core Files" | "Since version 3.7... "interpretcore.py"" | It is called `interpretcore` in 4.5.0. Drop the version too? | done: Emily corrected both |
| `automatic_failure_interpretation`, "Collecting Core Files" | "It has been tested on quite a few flavours of UNIX..." | Very old systems. Remove? | done: Emily is keeping it, without the reference to version 3.6 |
| `automatic_failure_interpretation`, "Collecting Core Files" | "It works by using the standard debugger 'gdb'" | According to the 4.5.0 source, it also tries `dbx` if `gdb` fails. Worth mentioning? | done: Emily added `dbx` |
| `automatic_failure_interpretation`, "Extracting information from bug systems" | "currently one of..." | 4.5.0 also has `github` and `azdevops`, which were never documented. `github` worked against a fake server. Add them? | done: Emily added both |
| `automatic_failure_interpretation`, "Extracting information from Atlassian's Jira" | The login settings | Worked against a fake server. Jira Cloud probably needs an API token instead of the password. Not checked | done: Emily is keeping the text as it is |
| `automatic_failure_interpretation`, "Extracting information from Trac" | `http://trac.edgewall.org/demo-0.11` | The address no longer exists. Use a made-up one? | done: Emily changed it to a made-up address |
| `automatic_failure_interpretation`, "Extracting information from other bug systems" | "By providing the name of the module..., it will load this module" | Only if the module is in `texttestlib/default/knownbugs` in the TextTest installation. One on PYTHONPATH gave "unknown". According to the source, the dialog only lists systems in `bug_system_location`. Say so? | done: Emily reworded it |
| `automatic_failure_interpretation`, "Knownbugs file format" | The example with `search_file:output` | Classic naming scheme. Applications created with the current GUI use `stdout`, where the example does nothing. Change it? | done: Emily changed it to `stdout`, with a note about the old name |
| `automatic_failure_interpretation`, "Knownbugs file format" | - | Not documented: a single `%` in a value gives a stack trace in 4.5.0 (`InterpolationSyntaxError`), and the test is reported as not compared. `%%` works. Bug in TextTest? | done: not mentioned on the page. Reported as https://github.com/texttest/texttest/issues/212 |
| `automatic_failure_interpretation`, "Knownbugs file format" | `version:<text>` in the table | Wrong for 4.5.0: the line is ignored. According to the source, the dialog puts the version in the file name. Correct it? | done: Emily removed the row |
| `automatic_failure_interpretation`, "Knownbugs file format" | - | Not documented: `internal_error:1` also triggers when other files differ. Worth mentioning? | done: Emily removed the note, so it is not mentioned |
| `automatic_failure_interpretation`, "Advanced knownbug configuration" | `custom_trigger` | 4.5.0 crashes with a stack trace (`IndexError`) if `search_string` is left out. Worth mentioning, or a bug in TextTest? | done: Emily added an example with `search_string` |
| `known_bugs.md`, "Saving you from reading the output" (new text) | "describe such a test failure as an Internal Error" | Entered as an ordinary known bug, this failure no longer fails the build (exit code 0). With "Report as 'internal error' rather than 'known bug'" ticked, it does. Say so? | done: Emily added a sentence |
| `versions_and_version_control`, "Versions of tested applications" | "A version is simply identified by a name." | Dots separate aggregated versions, so names can't contain them. `make_a_release_version.md` warns about it. Say so here too? | done: Emily added a note about dots |
| `versions_and_version_control`, "Versions of tested applications" | "(In TextTest 3.10 and earlier test-specific files were preferred...)" | Old version reference. Drop it? | done: Emily removed it |
| `versions_and_version_control`, "Versions of tested applications" | "there is a similar field in the Recording tab" | According to the 4.5.0 source there is no such tab. The field is "Version to record", in the dialog for "Record Use-Case", which needs `use_case_record_mode` | done: Emily removed it |
| `versions_and_version_control`, "Aggregation of versions" | "all the files for v1 are also read as well as those for v2" | Seems to be the wrong way round. In 4.5.0, running v1 also reads the files for v2, and v1 wins. Running v2 doesn't read those for v1 | done: Emily added which version wins, and is keeping the sentence |
| `versions_and_version_control`, "Running Multiple versions" | "so that -v v1 behaves like -v v1,v2 at all times" | Wrong for 4.5.0: with `extra_version:v2` it behaves like `-v v1,v1.v2`. Without `-v` the text is right | done: Emily rewrote it, and decided not to mention that the extra run is aggregated with the selected version |
| `versions_and_version_control`, "Running Multiple versions" | The paragraph about the static and dynamic GUI | Not tried in the GUI | done: Emily removed the note |
| `versions_and_version_control`, "Running Multiple versions" | "batch_extra_version:v2" | It is keyed on batch session, so an example with a section and `ci:v2` may be clearer. That worked with 4.5.0 | done: Emily wrote a section with an example and a table. The snippet and table were suggested by an agent, and tried with 4.5.0 |
| `versions_and_version_control`, "Managing versioned results" | "comparetest.PrintObsoleteVersions" | Crashes in 4.5.0 with `FileNotFoundError` if any approved file in a test has no scrubber, even without versioned files. `performAllFilterings` in `rundependent.py` doesn't create the filtered file when there are no filters. Works with a scrubber under the "default" key | done: Emily added the workaround, and reported the bug as https://github.com/texttest/texttest/issues/214. Remove the workaround from the page when a release has the fix |
| `versions_and_version_control`, "Managing versioned results" | "Previous to TextTest 3.10 this script was called RemoveObsoleteVersions...", and the sentence after it | Old version reference, and mentions CVS. Remove both? | done: Emily removed both |
| `versions_and_version_control`, "Version-controlling the Test Suite..." (now `checkouts.md`) | "All of the files and directories discussed here" | Doesn't fit at the start of a page | done: Emily rewrote the introduction |
| `versions_and_version_control`, "Version-controlling the Test Suite..." (now `checkouts.md`) | "TEXTTEST_CHECKOUT will be set to the first existing path" | Right for 4.5.0, but there is no example of `checkout_location` and `default_checkout`. Add one? | done: Emily added two examples. The config snippets were suggested by an agent, and tried with 4.5.0 |
| `versions_and_version_control`, "Version-controlling the Test Suite..." (now `checkouts.md`) | "the rule has been to concatenate the "short name" with the path" | In 4.5.0 this applies to paths under the "default" key. A path for a specific short name is used as it is | done: Emily removed it |
| `versions_and_version_control`, "Version-controlling the Test Suite..." (now `checkouts.md`) | "a comma-separated list of checkouts" | In 4.5.0 `TEXTTEST_CHECKOUT_NAME` was the first name in every run, although `TEXTTEST_CHECKOUT` was right. Bug in TextTest? | done: reported as https://github.com/texttest/texttest/issues/213. Not mentioned on the page |
| `versions_and_version_control`, "Version control integration" (now `version_control.md`) | "Hopefully more support for version control systems will follow." | Is this still planned? | done: Emily removed it |
| `versions_and_version_control`, "Version control integration" (now `version_control.md`) | The whole section | Agrees with the 4.5.0 source, but not tried in the GUI | done: Emily removed the note |
| `running_tests_remotely`, the note at the top | "On Windows, this functionality currently assumes you run Cygwin" | Agrees with comments in the 4.5.0 source, but not tried on Windows. Still used? | done: Emily removed the mention of Cygwin |
| `running_tests_remotely`, "Basic set-up" | "Tests will be submitted to the machine via "rsh"" | Wrong for 4.5.0: the default is `ssh` | done: Emily changed it to `ssh` |
| `running_tests_remotely`, "Basic set-up" | "TextTest makes every effort to provide default arguments to these programs" | In 4.5.0 only for `ssh`, `scp` and `rsync`, not `rsh`, `plink` or `pscp` | done: Emily is keeping the sentence, and removed `rsh` |
| `running_tests_remotely`, "Basic set-up" | "automatically translated into a grid engine resource" | A comment in the 4.5.0 source (`masterprocess.py`) says it won't work with LSF. Not tried with a grid engine | done: Emily removed it, and links to the grid engine page instead |
| `running_tests_remotely`, "Running on a different network" | "for example "scp", "rsync" or "pscp"" | `scp` fails with OpenSSH 9.7, because it no longer expands the `${HOME}` in the path that TextTest gives it. `scp -O` and `rsync` work. Bug in TextTest? Not reported yet | done: Emily recommends only `rsync`, and added an example. The config was suggested by an agent, and tried with 4.5.0 (another program name and machine) |
| `running_tests_remotely`, "Running on a different network" | "Default arguments for these programs are also provided" | Not for `pscp` | done: Emily changed it to refer only to `rsync` |
| `running_tests_remotely`, "Viewing files locally and remotely" | "TextTest will always run the "follow_program" ("tail" on UNIX..." | The default on UNIX is `tail` inside an `xterm`. With `default_machine` and the default local queues, 4.5.0 reports the local machine as the one the test ran on, so following probably happens locally. Seen in the console and the source, not tried in the GUI. Bug in TextTest? | done: Emily added that the remote machine needs xterm and X forwarding. The possible bug with `default_machine` is not mentioned on the page |
| `batch_mode.md`, "The console output..." | "...will produce green and red console output when appropriate" | In batch mode, passing tests are only green with `-l 1` | done: Emily is keeping the sentence |
| `html_report.md`, first section | "For a real such page in active use, check out the nightly runs..." | Last updated in March 2015 | done: Emily now calls it an archive. Question 18 for Geoff asks if the results have moved |
| `html_report.md`, first section | "Results are then stored per test and run and are never overwritten" | True, but a run with a name already used is refused | done: Emily is keeping the sentence, without mentioning the refusal |
| `html_report.md`, first section | "...`summary_template.html` which will be copied to your repository" | It is copied to `historical_report_location` | done: Emily changed it to "historical_report_location" |
| `html_report.md`, first section | "In order to generate webpages from archived data..." | Only failed tests come back from the archive | done: Emily is keeping the sentence. Possible bug, in "Follow-ups" in the plan |
| `html_report.md`, "Configuring which subpages..." | "...will contain only "Last Six Runs"" (three places) | The name is "Last six runs" | done: changed to "Last six runs" |
| `html_report.md`, "Data mining..." | "Now all data files are automatically deleted by default" | Only the runs that are not on a page being regenerated | done: Emily reworded it, with the latest month and other subpages |
| `html_report.md`, "Data mining..." | "it defaults to all known sessions if none is provided" | It uses `default`, so the examples need `-b` | done: Emily removed it, and added `-b` to the examples |
| `ci_integration.md`, first section | "...will be used if "batch_external_format" is set to anything else" | Unknown formats give a stack trace | done: Emily now lists the formats that work |
| `ci_integration.md`, first section | "...a folder named like "junitformat", "trxformat" etc" | `junitreport` etc, under `TEXTTEST_TMP` | done: Emily reworded it |
| `ci_integration.md`, first section | "...these will be collected into a single file" | Not for junit, and only with `batch_external_folder` | done: Emily reworded it, with an example for jetbrains and one for junit |
| `email_report.md`, first section | "If you already have the HTML report enabled though, the email will just contain a summary" | Only when collected with `-coll` | done: Emily reworded it. Links to `collate_results_from_several_runs.md` for an example |
| `email_report.md`, first section | "All of these will need to be configured on Windows as no defaults are provided" | The defaults in the source are the same everywhere. Not tried on Windows | done: Emily removed it, and gives the defaults for all platforms |
| `reconnecting.md` | "which defaults to ~/.texttest" | `~/.texttest/tmp` | done: changed to `~/.texttest/tmp` |
| `reconnecting.md` | "something like "hello.version.13Aug171624.9856"" | Batch runs start with the session name | done: Emily changed it to start with "nightjob" |
| `killing_tests.md`, "Configuring how..." | "On POSIX platforms this will send signals directly..." and the next two sentences | Killing works differently now | done: Emily rewrote it |
| `killing_tests.md`, "Configuring how..." | The description of `kill_command` | No effect on a Mac. The source only uses it on Windows | done: Emily removed the POSIX example and kept the one for Windows. Possible bug, in "Follow-ups" in the plan |

## Older log entries

Newest first.

- **2027-01-01:** Emily edited `running_tests_remotely.md`, added two examples and settled all the check notes. Fixed typos, moved the old
  anchor `-m` to the paragraph about it, and added links to and from the static GUI, dynamic GUI and EC2 pages. Added a list of what to try
  on a machine with the GUI. Emily approved and committed the page (`14ad995`), so `running_tests_remotely` is done. Next:
  `running_texttest_unattended`.
- **2027-01-01:** Migrated `running_tests_remotely` as a reference page, and linked it both ways with `grid_engines.md`. Tried `-m`,
  `default_machine`, `rsync`, `scp` and an unreachable machine with 4.5.0 on a Mac, running tests over SSH in a Linux container, with and
  without a shared file system. The GUI and grid engine parts were only checked in the source, and nothing was tried on Windows. Added
  `[CHECK: ...]` notes to the page. The local clone of the old site in `texttest_dev/texttest_website` is from 2020 and lacks the 4.5
  pages, so use a fresh clone. Not committed yet. Next: Emily's review, then `running_texttest_unattended`.
- **2027-01-01:** Emily edited `checkouts.md`, with a new title, introduction and examples, and reported the `TEXTTEST_CHECKOUT_NAME` bug
  (issue 213). Fixed typos, filled in two links, and moved the old anchors to the sections they are about. No check notes are left on that
  page. At Emily's request, moved the Git and Mercurial section to its own page, `version_control.md`, with linking sentences.
  Emily then edited `versions.md` and wrote `flaky_tests.md`, which now has the old anchor `-cp`. Fixed the table and typos. Emily
  settled the last check note. Added links between these pages and the related ones, including the static GUI, CI failures and TextTest
  development pages. Emily committed the pages (`d2386ed`) and reported the `PrintObsoleteVersions` bug (issue 214), so
  `versions_and_version_control` is done. She then closed the last two sentences from `versions.md`. Next: `running_tests_remotely` or
  `running_texttest_unattended`.
- **2027-01-01:** Migrated `versions_and_version_control` as two reference pages, `versions.md` and `checkouts.md`, and changed the six
  links to the old page. Compared the built pages with the original word by word: the differences are Bazaar and CVS left out, the old
  page's title and subtitle dropped, two linking sentences, the wrong label "plugin script" on the batch mode link replaced, two GUI
  labels given the capitals used in 4.5.0, and three typo fixes. The site builds, and the internal links and old anchors work. Tried
  aggregation, priorities, inheritance, extra versions, `-cp`, the search order, checkouts and the script with 4.5.0 on a Mac, using the
  console interface. The GUI and the version control menus were only checked in the source. Added `[CHECK: ...]` notes to both pages.
  Not committed yet. Next: Emily's review.
- **2027-01-01:** Emily edited `known_bugs.md` and `automatic_failure_interpretation.md`, and settled most of the flagged sentences. Fixed
  typos, added the link to the sandbox page, and changed `search_string:*` to `.*` in her example, since `*` didn't trigger with 4.5.0. No
  check notes are left. The site builds, and the links and anchors work. Emily then settled the last two
  sentences, and the paragraph about finding "knownbugs" files was moved above the section about reading the output.
  Emily approved both pages, so `automatic_failure_interpretation` is done. Committed as `5f41817`. Next: `versions_and_version_control`.
- **2027-01-01:** Emily approved `system_resource_usage.md` and `catch_slowdowns.md` (`b0a5758`), so `measuring_system_resource_usage` is
  done. Migrated `automatic_failure_interpretation` as a how-to guide and a reference page, and changed the four links to the old page.
  Compared the built pages with the original word by word: the differences are Bugzilla left out, the heading "Introduction" dropped, two
  linking sentences, "above" replaced by links where the page was split, and small typo and punctuation fixes. The site builds, and the
  internal links and old anchors work. Tried the triggers, reruns, priorities, custom triggers and files in parent suites with 4.5.0 on a
  Mac, using the console interface. Trac, Jira and GitHub were only tried against a fake server, and core files only with invalid
  ones. Not tried: the GUI, which was only checked in the source, Azure DevOps and a real stack trace. Not committed yet. Next: Emily's review.
- **2027-01-01:** Emily edited `system_resource_usage.md`, settled all its flagged sentences, and wrote the how-to guide `catch_slowdowns.md`.
  Tried the guide's settings with 4.5.0 on a Mac, including `cputime_include_system_time:1`, and they work. No check notes are left. The
  site builds. Not committed yet. Next: Emily's final approval, then `automatic_failure_interpretation`.
- **2026-12-30:** Migrated `measuring_system_resource_usage` as one reference page, and changed the three links to the old page. Compared
  the built page with the original word by word: the differences are two linking sentences, `run_dependent_text` changed to `scrubbers`,
  and three typo fixes. The site builds, and the internal links and old anchors work. Tried extraction, tolerances, minimum, percentages,
  descriptors, units, approving and both scripts with 4.5.0 on a Mac, using the console interface. Not tried: the GUI, the batch reports,
  the grid and the effect of `cputime_include_system_time`. Added `[CHECK: ...]` notes to the page at Emily's request. She removes
  them as she reviews, and none may be left when the page is published. Next: Emily's review.
- **2026-12-30:** Emily made her final edits and approved the three pages, so `running_tests_in_parallel` is done. Committed as `931274d`.
  Next: `measuring_system_resource_usage`.
- **2026-12-30:** Emily edited the three pages from `running_tests_in_parallel` and settled most of the flagged sentences. Fixed typos,
  removed the last `[CHECK: ...]` note and made the page title match the heading. The site builds, and all links and anchors on the three
  pages work. Next: five sentences still open, then `measuring_system_resource_usage`.
- **2026-12-30:** Emily asked for the EC2 sections on their own page, `_reference/ec2_cloud.md`, and for the paragraph recommending the cloud
  to be put back in `grid_engines.md`. Added `[CHECK: ...]` notes to the three pages from `running_tests_in_parallel` for her review.
  Next: Emily's review.
- **2026-12-30:** `troubleshooting` is done: Emily settled its last sentences, and the corrected step 3 works with 4.5.0. Migrated the
  single-machine section of `running_tests_in_parallel` into `run_tests_sequentially.md`. The sentence about `config_module:default` was not
  copied, since "Solution 2" covers it, and one linking sentence was added. Tried the default, `-l`, `config_module:default` and
  `queue_system_max_capacity` with 4.5.0 on a Mac with 10 cores, using the console interface, and all behaved as described. The
  checkbox was only checked in the source. The site builds. Next: Emily's review.
- **2026-12-30:** Questions 5, 6 and 7 for Geoff are answered: see "Decisions". Migrated the rest of `running_tests_in_parallel` as
  `_reference/grid_engines.md`, without the EC2 sections. Compared the built page with the original word by word: the differences are the
  parts left out, two linking sentences, and small typo and punctuation fixes. The batch mode link went to the wrong page, and now goes to
  `batch_mode.md`. There was no grid to test with. Instead, a fake `qsub` that ran the jobs locally was used with 4.5.0 to try resources,
  queues, submit arguments, environment variables, processes, `-perf`, `-l 1` and the proxy, and they behaved as described. LSF, HTCondor,
  signals and the GUI were not tried. Added Nomad as a gap for a human author. Next: Emily's review.
- **2026-12-29:** Emily postponed `personalising_ui` until it can be done on a machine with the GUI. Its notes are under "Page
  status". Migrated `troubleshooting` as a how-to guide instead. Compared the built page
  with the original word by word: the only differences are typo and punctuation fixes. The site builds, and the links and old
  anchors work. Tried `-x`, `-xr`, `-xw`, `-xs`, `-l`, the four suggested log
  categories, `logging.console` and SIGQUIT with 4.5.0 on a Mac, using the console interface. The grid was not tried, and the GUI
  labels were only checked in the source. Next: Emily's review.
- **2026-12-29:** Wrote `docs/texttest-for-agents.md`, with suggestions for making TextTest easier for agents to use, and added them as
  questions 10 to 17 for Geoff. Next: Emily sends the questions to Geoff.
- **2026-12-27:** Emily edited `dynamic_gui.md` and wrote four how-to guides: `failures_in_ci.md`, `make_a_release_version.md`,
  `platform_differences.md` and `test_subset.md`. Added links between them and the related pages, and fixed typos, a heading
  level and a file name pattern that was invisible on the built page. Checked the guides against 4.5.0, using the console
  interface and the source but not the GUI, and flagged the sentences above. Reconnecting to a batch run worked after moving
  both the results and the test suite. Emily then settled
  most of the flagged sentences. She confirms that approving after "Reconnect..." in the GUI works as the guide describes. An
  agent saw approved files deleted with `texttest -con -o -reconnect <dir>`, which is a different route that the guide doesn't
  use. Answering "a" at the console prompt after reconnecting worked. Emily then settled the
  last two sentences, so `dynamic_gui` is done. Not committed yet. Next: `personalising_ui`.
- **2026-12-26:** Migrated `dynamic_gui` as one reference page, and changed the two links to the old page. Compared the built page
  with the original word by word: the differences are the corrections Emily agreed, one sentence about the old screenshot left
  out, and small typo and punctuation fixes. The site builds, and the internal links and old anchors work. Tried `-stop`,
  `--ignorefilters`, `save_filtered_file_stems` and `max_file_size` with 4.5.0 on a Mac, using the console interface, and they
  behaved as described. The GUI was only checked in the source. Next: Emily's review, then `personalising_ui`.
- **2026-12-26:** Emily edited `static_gui.md` and `test_selection.md` again, which settles all the sentences flagged from
  `static_gui`. She asked for a how-to guide about selecting a few tests for a feature: added as a gap for a human author.
  Added links to the two new pages from `extra_files.md`, `file_formats.md`, `sandbox.md`, `update_test_suites.md`,
  `texttest_cli.md` and `hello_world.md`. Emily approved both pages, so
  `static_gui` is done. Next: `dynamic_gui`.
- **2026-12-24:** Emily edited `static_gui.md` and settled two of the flagged sentences. Added the link to the tutorial that she
  asked for. Next: the two sentences still open from `static_gui`, then `dynamic_gui`.
- **2026-12-24:** Migrated `static_gui` as two reference pages, `static_gui.md` and `test_selection.md`, as Emily decided.
  Changed the three links to the old page, and added one from `batch_mode.md`. Compared the built pages with the original
  word by word: the differences are the corrections Emily chose, three linking phrases or sentences, `run_dependent_text`
  changed to `scrubbers`, and small typo and punctuation fixes. The site builds, and the internal links and old anchors
  work. Tried the selection filters (except `-vs`), filter files, `default_filter_file` and `default.CountTest` with
  4.5.0 on a Mac, and they behaved as described, except `-a`. The GUI was only checked in the source. Next: Emily's review, then `dynamic_gui`.
- **2026-12-24:** Emily approved and pushed `interfaces.md`, so `guide_to_texttest_ui` is done.
- **2026-12-24:** Emily found the console section in `interfaces.md` hard to understand, and will rewrite it later as part of
  `texttest_cli.md`. Added it as a gap, with background for her to use. `interfaces.md` is unchanged for now. Next: Emily's
  approval of `interfaces.md`, then `static_gui`.
- **2026-12-24:** Migrated `guide_to_texttest_ui` as `_reference/interfaces.md`, after Emily settled its three flagged
  sentences. Compared the built page with the original word by word: the differences are "PyGTK" removed, a linking
  sentence, and some quotation marks replaced by code formatting. The site builds and the internal links on both changed
  pages work. Tried `-con`, `-o`, `-n`, both together, and `default_interface:console` with 4.5.0 on a Mac, and all behaved
  as described. The GUIs were not started. Next: Emily's review, then `static_gui`.
- **2026-12-24:** Emily made her final edits and committed the pages (`256f65c`, not pushed yet), so `getting_started` and
  phase 1 are done. The site builds and the internal links on both pages work. Next: phase 2.
- **2026-12-24:** Emily reviewed and edited both pages. The site builds and their internal links work.
  Added question 9 for Geoff, about `--new` creating the `start_texttest` scripts.
  Emily added the section about the scripts. Next: Emily's final approval.
- **2026-12-24:** Migrated `getting_started` into `configure_new_system_under_test.md`, and corrected `hello_world.md` as Emily
  decided. The site builds and the internal links on both pages work. The tutorial's new config file was tried with 4.5.0 on
  the command line. The dialog was only checked in the source. Next: Emily's review, then phase 2.
- **2026-12-24:** Planned `getting_started`: it goes into `configure_new_system_under_test.md`, and `hello_world.md` only gets
  corrections. Checked `hello_world.md` against the 4.5.0 source, and ran its example on the command line, but not in the GUI.
  Added "Screenshots to update".
- **2026-12-24:** Emily approved and committed `extra_files.md`, which is now done. Not pushed yet. Next: `getting_started`.
- **2026-12-24:** Emily edited `extra_files.md` and settled all its flagged sentences except the old screenshot, which stays for now.
  Next: Emily's final approval, then `getting_started`.
- **2026-12-24:** Migrated `extra_files` as a reference page, and changed the four links to the old page. Compared the built page
  with the original word by word: the differences are a linking sentence, `run_dependent_text` changed to `scrubbers`, a stray
  space, some quotation marks replaced by code formatting, and two wrong sentences left out. The site builds and all its
  internal links and anchors work. Tried collating, discarding, scripts, catalogues, and binary and missing files with
  4.5.0 on a Mac. The severities were read from the source, and nothing was checked in the GUI or on Windows.
  Next: Emily's review, then `getting_started`.
- **2026-12-24:** Emily reviewed and pushed `scrubbing.md` and the `sandbox.md` correction, so `run_dependent_text` is done.
  Tested PREVLINES with 4.5.0: corrected the sentence about the count, approved by Emily. Next: `extra_files`.
- **2026-12-24:** Emily settled the flagged sentences in `scrubbing.md`. Added `floating_point_split`, and question 8 for Geoff
  about `fpdiff.py`. Next: Emily's PREVLINES note and review, then `extra_files`.
- **2026-12-24:** Merged `run_dependent_text` into `scrubbing.md`, keeping the existing text there. Tried the filters with
  4.5.0. Fixed the `{LINE 0}` example, and two placeholders that were invisible on the built page. Also corrected the default
  location in `sandbox.md`, so `texttest_sandbox` is done. Next: Emily's review, then `extra_files`.
- **2026-12-24:** Emily edited `sandbox.md` and `configure_logging.md` and settled all but one of the flagged sentences. The site
  builds and all its internal links and anchors work. Next: the default location in `sandbox.md`, then `run_dependent_text`.
- **2026-12-24:** Migrated `texttest_sandbox` as a reference page and a how-to guide about logging. Compared the built
  pages with the original word by word: the differences are four typo fixes, two linking sentences, "Example:" dropped
  from a title, and "described above" replaced by a link where the page was split. The dead log4j link now goes to the current manual. Tried the
  test data settings, `-ignorecat`, `-keeptmp` and the local sandbox with 4.5.0 on a Mac, and all behaved as described.
  Next: Emily's review, then `run_dependent_text`.
- **2026-12-24:** Emily edited and pushed the installation pages, so `install_texttest` is done. All the sentences flagged
  from it are settled. Next: `texttest_sandbox`.
- **2026-12-24:** Migrated `install_texttest` into the three installation pages. Emily decided to keep the EC2 advice for
  Macs, with Homebrew as the preferred way. The dead OSDN link for tkdiff now goes to SourceForge, and PyGObject links go
  to its new address. Next: Emily's review, then `texttest_sandbox`.
- **2026-12-24:** Emily approved and pushed the three pages from `about_testsuites`, which is now done. She also
  reported the `-d` bug: https://github.com/texttest/texttest/issues/209. Next: `install_texttest`.
- **2026-12-24:** Emily edited the pages from `about_testsuites` and agreed that agents may add short linking sentences.
  Added links, including from `hello_world.md`, `configure_new_system_under_test.md`, `access_test_data.md` and
  `texttest_cli.md`. Next: final approval, then `install_texttest`.
- **2026-12-24:** Migrated `about_testsuites` as one reference page and two how-to guides. Compared the built pages with
  the original word by word: the differences are two typo fixes, `texttest.py` changed to `texttest` in two commands, and
  the outdated personal config sentences left out. Tried the main features with 4.5.0. `file_formats` now links to the new
  page. Next: Emily's review, then `install_texttest`.
- **2026-12-24:** Emily committed the pilot page, `file_formats`, which is now done. It has been pushed.
  Next: `about_testsuites`.
- **2026-12-24:** Emily edited `file_formats` and settled both flagged sentences. Added links from it to our own pages
  (scrubbing, test data, editor, skills) and to the old site (versions, window sizes, `--new`), and a link to it from
  `hello_world.md`. Next: final approval, then `about_testsuites`.
- **2026-12-24:** Migrated the pilot page, `file_formats`. Compared the built page with the original word by word: the
  only differences are two typo fixes. Its links go to the old site until those pages are migrated. Next: Emily's review.
- **2026-12-24:** Emily wrote the agentic skills page and linked it from the home page. Fixed the build
  step in the GitHub workflow. The site now deploys again. Next: pilot `file_formats`.
- **2026-12-24:** Fixed the 10 broken links, now pointing to the 4.5 pages. Checked each page heading and anchor
  on the old site. Updated Liquid to fix the local build, and replaced `_site/`. Next: confirm the GitHub workflow.
- **2026-12-24:** Examined both sites and the skills. Wrote this plan and extended `AGENTS.md`. Next: phase 0.
