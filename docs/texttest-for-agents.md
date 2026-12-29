# Making TextTest easier for agents to use

**AI-generated notes for maintainers. Not published, and not to be copied to the website.** Written on 2026-12-29, after
using TextTest 4.5.0 to check migrated documentation. These are suggestions to discuss with Geoff, not agreed plans.

"Tried" means run with 4.5.0 on a Mac without the GUI installed. "Skill" means it comes from the AI-authored
`texttest-running-tests` skill, which spends much of its length on working around these points.

## Trying things out without touching personal config

This is already possible. No new feature is strictly needed:

    TEXTTEST_PERSONAL_CONFIG=/some/scratch/folder texttest -d <suite> -con < /dev/null

Personal config, sandboxes and internal logs then all go in the scratch folder (tried). What makes it easy to get wrong:

- It has to be set as an environment variable on every command. There is no command line option for it.
- `-vanilla` sounds like the answer, but only stops the config being read. According to the source, sandboxes still go in the
  personal folder.
- It protects the personal folder, not the test suite: approving still changes the approved files.

**Suggestion:** an option such as `-personal <dir>`, or `-isolated`, which uses a temporary personal folder and prints where
it is.

## Suggested features

In order of how much I think they would help.

### 1. A mode that never waits and never opens a window

- Without `-con` or `-b`, TextTest starts the GUI. Where the GUI is installed, an agent's command then doesn't return (skill).
- `-con` asks a question for each failed test, and waits forever if standard input stays open (skill).
- Answering `v` to see a difference also opens the graphical diff tool (tried: it started Meld).
- `-b` never asks, but can send email or write reports, depending on the project's config (skill).

**Suggestion:** a `-noninteractive` option: console output, no questions, no windows, no batch side effects. It could also be
the default when standard input is not a terminal.

### 2. Differences in the output

With `-con`, a failure only says `differences in stdout`. To see the difference, an agent has to answer `v`, or add
`-keeptmp` and find the files in the sandbox. `-o` does print it, but approves it at the same time (tried).

**Suggestion:** an option to print the differences for each failed test, without approving. The code to format them exists.

### 3. Results in a form a program can read

The JUnit files contain what an agent needs, including the differences (tried). But they need batch mode and settings
in the suite's config file.

**Suggestion:** `-json <file>` or `-junit <file>`, working with `-con` and without changing the config. For each test: path,
result, files that differ, the difference, and the location of the sandbox.

### 4. Failing when no tests were selected

If the selection matches nothing, TextTest prints "Rejected Application" on standard error and exits with 0 (tried). It
looks like success, so a typing mistake in `-t` can be reported as "all tests pass".

**Suggestion:** a different exit code, or an option to ask for one.

### 5. Approving in a separate step

An agent should show a person the differences, then approve exactly those results. On the command line, `-o` runs the tests again
and approves whatever comes out, which may not be what the person saw. It also exits with 1 when it has approved everything
(tried). Approving after `-reconnect` is the obvious alternative, but approved files were deleted with
`-con -o -reconnect <dir>` (see the progress log in the migration plan, 2026-12-27).

**Suggestion:** a command that approves named tests from an earlier run, with a dry run that lists the files it would write or
delete. Fixing the `-reconnect` problem comes first.

### 6. Checking a suite without running it

`texttest -s default.CountTest` lists the selected tests (tried), but the name is hard to discover. A misspelt setting only
gives a warning, and the run exits with 0 (tried).

**Suggestion:** `-list` for the selected tests, and `-check` to report unknown settings and missing files, and exit with an
error if there are any.

## Small fixes

- **`--version`:** not recognised (tried). `-v` means something else, and opens the GUI if used alone (skill).
- **`--help`:** doesn't list the ordinary options, only those of derived configurations, and refers to the website (tried).
- **`-t`:** matches part of a name. An exact match needs `-t '^name$'` (skill). An option for exact paths would be safer.
- **Internal logging:** following the documented steps makes 4.5.0 crash with `DuplicateOptionError`, because
  `logging.debug` has two `args` lines in each section (tried). Changing the generated file would fix it.
- **Internal logging, `-x`:** needs `-l` or `-xs` to include anything about running the tests, since they run in separate
  processes by default (tried). `-x` could say so.
- **`-d`:** `TEXTTEST_PATH` takes priority over it. Already reported:
  https://github.com/texttest/texttest/issues/209.

## If only one thing is done

A single option, say `-agent`, that combines 1 to 4 would remove most of the workarounds: no questions, no windows,
differences and results in a readable form, a temporary personal folder, and an error if no tests were selected.
