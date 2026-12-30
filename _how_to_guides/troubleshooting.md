---
layout: how_to_guide
title: "Troubleshooting: using TextTest's internal logging"
---

# <a id="-x"></a>Troubleshooting: using TextTest's internal logging

When TextTest doesn't do what you expect it to, the best way to find out why is usually to enable its own internal logging mechanism for the relevant aspect of the functionality. You need to do the following:

1. Create a directory `~/.texttest/log` (see [here](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=personalising_ui.html#TEXTTEST_PERSONAL_CONFIG) for how TextTest understands "~/.texttest" on Windows).
2. Copy `logging.debug` from the texttest release directory. The file is in `texttestlib/log`, inside Python's `site-packages`.
3. Edit `logging.debug` for the section you are interested in. In that section, uncomment both a line like `#level=INFO` and a line like `#args=('%(TEXTTEST_PERSONAL_LOG)s/actionrunner.diag', 'a')`. Remove the line `args=(os.devnull, 'a')`. The first tells texttest what level of logging to do. The second tells texttest what file to write the log to. (The file will be in `~/.texttest/log` and the file will end with the `.diag` suffix.) Each section is for a different category of logging, that is, what function of texttest to enable logging for.
4. Pass the `-x` argument when invoking texttest, to enable internal logging (diagnostics). Or check the "Enable self-diagnostics" box from the Running/Advanced tab in the [static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}).
5. If you are set up to run tests in parallel or via a grid, (note this is the default if your machine has more than one core), it will be simpler and easier to [run the test sequentially and locally]({{ site.baseurl }}{% link _how_to_guides/run_tests_sequentially.md %}) (use the `-l` flag). If the problem only arises when running via the grid, be aware that the `-x` flag only enables logging from the master TextTest process. To enable it in the slaves, the TextTest process run on the test execution machine, you also need the `-xs` flag (there is a corresponding check-box in the Running/Advanced tab also). These diagnostics will then be written to subdirectories of the `log` directory, named after the processes in question.
6. Execute texttest and read the log file. Note: The existence of `~/.texttest/log/logging.debug` (the configuration file for internal logging) alone does not enable logging, you must pass the `-x` argument to texttest also.

Then the hard part is figuring out what to enable. Some hints / examples:

- "*My environment files don't do what I want!*" : enable "read environment"
- "*My test data isn't found!*" : enable "prepare writedir"
- "*My [run-dependent text]({{ site.baseurl }}{% link _reference/scrubbing.md %}) isn't being scrubbed as I want!*" : enable "run dependent text"
- "*I want to see the generated command line*" : enable "run test"

## <a id="-xr"></a><a id="-xw"></a><a id="TEXTTEST_PERSONAL_LOG"></a>Advanced logging configuration

The location of the logging configuration file to use is set by the field "Configure self-diagnostics from", in the Running/Advanced tab in the static GUI, or via `-xr` on the command line.

By default, the loggers are set up to write a file alongside the `logging.debug` file in the location above, but of course you can configure it to write anywhere you like, either by changing the referenced locations in `logging.debug` or by changing the location in "Write self-diagnostics to" on the Running/Advanced tab. (`-xw` on the command line).

There also exist default files for batch mode, the console interface and the GUI in the source directory alongside `logging.debug`. If you wish to enable different logging for any of these modes "permanently", you can just do the same thing, i.e. copy them to your personal configuration directory in the log subfolder - normally `~/.texttest/log`.

(If the above options are not set, TextTest will find the personal logging directory from the environment variable `TEXTTEST_PERSONAL_LOG`, but you probably won't need to set this variable, it's mainly for the self-tests)

## Getting a Python stack out if TextTest is hanging

On Unix, sending TextTest SIGQUIT will cause it to write out the current stack. On Windows it's not so easy.

## If you're still stuck...

It's time to mail the [TextTest mailing list at sourceforge](https://sourceforge.net/projects/texttest/lists/texttest-users). We should be able to respond within a day or two.
