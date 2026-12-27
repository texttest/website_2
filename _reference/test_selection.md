---
layout: reference
title: Selecting and filtering tests
---

# Selecting and filtering tests
In the static GUI that you use for managing test cases, you may want to make a selection of several tests to maintain or run together. This reference guide will help you to select tests using various criteria. For more about the static GUI, see the [guide to the TextTest static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}).

## <a id="default.CountTest"></a>Selecting and filtering tests via search criteria

On the right there is a "Selection" tab (it should be visible when you start TextTest). This provides a simple search mechanism for finding tests, useful when the test suite grows too large to always select comfortably which tests you want to run via the test tree view alone. When the "Select" button is pressed, all tests will be selected which fulfil **all** of the criteria specified by the text boxes in the "Selection" tab. It follows that if no filters are provided and "Select" pressed, all tests will be selected.

Using the same criteria on the same tab, it is also possible to filter the tests, so that instead of selecting tests that match the criteria, TextTest will hide those that do not match the criteria. This is often useful when you want to work with [a subset of the test suite]({{ site.baseurl }}{% link _how_to_guides/test_subset.md %}) for some time. In addition, the View menu contains actions to turn a selection into a filtering by hiding all tests that aren't currently selected.

The respective frames for selection and filtering contain various "modes" represented by radio buttons. These operate independently of each other. "Discard", the default, will ignore the current selection or filtering. "Extend" will keep the current selection or filtering and add to it. "Refine" will match only tests that were already selected or shown and match the search criteria, while "Exclude" will match only tests that were not already selected (and isn't currently implemented for filtering).

Note that the number of selected tests (and the total number of tests, and the number of hidden tests) is displayed in the column header of the test view at all times. The various selection criteria can also be tried out from the command line, using the [plugin script]({{ site.baseurl }}{% link _how_to_guides/update_test_suites.md %}#-s) `default.CountTest`.

## <a id="-t"></a><a id="-ts"></a><a id="-vs"></a><a id="-grep"></a><a id="-desc"></a><a id="-grepfile"></a><a id="-r"></a>Description of all test selection filters

The simplest filters focus on matching the names of tests and the test suites they are in. The "Test Names Containing" field (`-t` on the command line) will select all test cases which have the indicated text as a substring of their names. If instead a standard regular expression is used, all tests whose name matches that expression will be selected.

In a similar way, the "Test Paths Containing" field (`-ts` on the command line) provides a way to select tests based on their full path relative to the root, i.e. including all parent suite names. The components may be separated either with "/" or " ". As above, substrings and regular expression matching may also be used. This replaces the previous "Test Suites Containing" (hence the flag name `-ts`) and can of course be used for that purpose also as the test suite full path is a substring of the test's full path.

Likewise it is possible to match on the name of the application, which can be useful if several different ones are loaded into the GUI at the same time, or also on the description of the test, using a similar substring/regular expression matching to that described above. This can also be done on the command line via `-a` and `-desc` respectively. Note that `-a` needs the exact application extension.

Sometimes test suites contain different tests depending on the [version identifier](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=versions_and_version_control.html). In this case, fill in the "Tests for Version" filter to select the tests applicable to a particular version. This is filled automatically if the static GUI is itself started with a version identifier. It is not generally useful to do this on the command line - simply running with a version will have the same effect.

You can also search for certain logged text in the result files. This is done via the "Test-files containing" filter (`-grep` on the command line). By default, this will search in the file identified by the `log_file` config file entry. If the "Test-file to search" filter is also provided (`-grepfile` on the command line), that file will be searched instead. This allows selecting all tests that exercise a certain part of the system's functionality, for example. Regular expressions may be used in the text string to search for, while UNIX-style file expansions may be used for the file name (note, these are different syntaxes!)

If [system resource usage testing is enabled](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=measuring_system_resource_usage.html), you can select tests based on how much time they are expected to consume. By default this will use the total CPU time ("performance" files) but this can be configured via the `default_performance_stem` setting.

Selecting based on time is done via the "Execution Time" filter (`-r` on the command line). A single number will be interpreted as a maximum time to select. Two comma-separated numbers will be interpreted as a minimum and a maximum. All times are in minutes. In addition, you can use the format mm:ss, rather than needing to convert times into a fraction of a minute, and can also use the operators `<`, `>`, `<=` and `>=` to specify ranges of times to include.

## <a id="-f"></a><a id="-fintersect"></a><a id="-funion"></a><a id="-finverse"></a><a id="default_filter_file"></a><a id="filter_file_directory"></a>Reusing such selections: "filter files"

Sometimes it may be useful to define such a subselection of the tests that you may wish to reuse. To do this, select "Save Selection" from the "File" menu, which brings up a file chooser dialog so you can choose a file to save in. Note it has two different options, allowing you to specify that either the exact tests currently selected are to be saved, or the criteria which were used to select them. Whichever, a new "filter file" is created, which can be selected again via "Load Selection" in the same menu, and also via the "Tests listed in file" tab under "Selection".

The differences between the two variants become apparent when somebody tries to load this file. Loading an explicit list of tests will probably be faster than re-selecting them according to some criteria, but if new tests are added since the selection was saved, it will naturally not pick up these tests.

By default, the static GUI files will be saved in a directory called `filter_files` under the directory where your config file is. The dynamic GUI will save them in a temporary location which is removed when the static GUI is closed. These locations are used to generate the shortcut list for locations to search when doing "Load Selection" or "Save Selection" in the GUI, or filling in the "Tests listed in file" option, and are also those searched if `-f` is provided on the command line. These locations can be extended or replaced by defining the config file entry `filter_file_directory`.

These files may refer to each other, though you will need to create them by hand for this to happen. This can be used to combine stored selections into other selections, using the command-line options `-funion`, `-fintersect` and `-finverse` to create unions, intersections and inverses of selections specified in pre-existing filter files. In most cases these options will be most useful in other filter files, for example TextTest's self-tests contain a filter file called "gui" which contains the string `--funion static_gui,dynamic_gui`.

It is also possible to define which tests to run by default based on such filter files. The config file setting `default_filter_file` will make sure that only the tests that match the criteria in the given file (found via the path mechanism described above) are included in the run. This is primarily useful for defining a [version](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=versions_and_version_control.html) of the test suite. A closely related concept is also available in [batch mode](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=running_texttest_unattended.html#batch_filter_file) via the setting `batch_filter_file`.
