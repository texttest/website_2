---
layout: reference
title: Guide to the TextTest Static GUI
---

# Guide to the TextTest Static GUI for managing test cases
The static GUI is used to examine and manage the contents of test cases. It can also launch test runs that will open the dynamic GUI. For the other ways to use TextTest, see the [guide to TextTest's interfaces]({{ site.baseurl }}{% link _reference/interfaces.md %}).

## <a id="-gx"></a><a id="-new"></a>How to start the Static GUI

The static GUI is started by default unless you specified otherwise in your config file. If you did, it can be started via the command line option `-gx`.

![The static GUI with a test selected](/assets/images/screenshots/texttest_complete_smoke_test.png#texttest_screenshot)

The initial left window is a tree view of all the tests in the test suite. This view can be manipulated either with the mouse or via the Selection tab on the right: many actions apply to the currently selected tests.

If you select a test, the right window shows the files for that test and the textual description. The files can be double-clicked to view them in a viewer, which is controlled by the `view_program` entry in the config file. Note this setting can be configured per file "type" as described [here]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#view_program). In addition, you can use this view to create new files. Use "Create/Import" from the popup menu and select the type of file you wish to create.

If the static GUI is started with the `-new` flag, or if no config files can be found in the current directory or one below, you will be given a dialog to define a new application for TextTest to test (see [configuring TextTest for a new system under test]({{ site.baseurl }}{% link _tutorials/configure_new_system_under_test.md %}#creating-an-application)). You can also do this later on by selecting "Add Application" from the Edit menu.

The static GUI can also be used to create new tests or test suites. By right-clicking a test suite, and selecting "Add Test" or "Add Suite" from the popup menu, you get a dialog that can be filled in and will result in a new test or suite under the chosen suite.

## Running Tests from the Static GUI

In order to run tests, you first need to select some tests to run. You can do this by single-clicking tests in the test window on the left. Use ctrl + left click to build up a multiple selection one test at a time, shift + left click to select everything between what is currently selected and the line clicked, ctrl + A to select everything. Alternatively, you can select tests according to search criteria using the "Select" button and "Selection" tab on the right (see [selecting and filtering tests]({{ site.baseurl }}{% link _reference/test_selection.md %}) for details of what can be done).

At the top right is a tab called "Running" which will have two sub-tabs. The tabs "Basic" and "Advanced" can be used to configure a multitude of things about how the tests will be run. At the start the default options should be sufficient. (Note that the tabs are essentially a graphical representation of all command line options that can be given to the dynamic GUI. See the [table](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=options_default.html) which lists them all and describes what they do) For the "Run on machine" entry, see [running tests on a remote machine]({{ site.baseurl }}{% link _reference/running_tests_remotely.md %}).

Once you are happy with these, press "Run" (on the toolbar or in one of the above tabs). This will start the dynamic GUI on the selected tests.

## Refreshing the test suite from files

It's fairly common that the files in a test suite get changed outside of the static GUI, for example if they are [version-controlled]({{ site.baseurl }}{% link _reference/version_control.md %}) and you update them. As they are all plain text it is also easy to edit them in a text editor independently of the GUI. There is therefore a "refresh" action in the Actions menu, which will re-read the whole test suite, including the config file settings, from the files. It doesn't take account of which tests are selected so it isn't possible to refresh just individual tests.

## <a id="sort_test_suites_recursively"></a>Sorting the test suites

The order of the test suites is primarily defined by the order they are written in `testsuite.<app>` files, unless automatic sorting is enabled (see the [guide to files and directories]({{ site.baseurl }}{% link _reference/test_suites.md %}#auto_sort_test_suites)). However, there are some quick ways to sort the tests after the fact. By simply clicking on the column header they can be sorted "transiently" (i.e. nothing is saved in any files and the sort is gone if you restart). You can also sort more permanently by selecting the various options from the Edit menu, which also contains various options for manual sorting by moving the selected tests up and down. These options are also available via the "Re-order" submenu in the popup menu for the test window.

Note that by default, sorting a test suite does so recursively (i.e. all contained test suites will also be sorted). To disable this behaviour, set the config file entry `sort_test_suites_recursively` to 0.

Note that you can also simply edit the testsuite file via the file view, and re-ordering of the tests performed this way will show up in the GUI without needing to restart it.

## <a id="suppress_stderr_text"></a>Handling Dynamic GUI errors

Anything that is written on standard error by a dynamic GUI run will be placed in a popup dialog in the static GUI when the dynamic GUI is closed down. These usually indicate a bug in TextTest, but they can also indicate environmental problems in your setup. For example GTK issues or shell startup problems. Hopefully you can stop them appearing by fixing the underlying issue, but occasionally you end up with persistent issues that cannot easily be fixed.

These popups can therefore be suppressed if desired. Simply add a config file entry `suppress_stderr_text` followed by a substring or regular expression that matches the line that is being repeatedly printed. You can write anything that you can use for [scrubbing]({{ site.baseurl }}{% link _reference/scrubbing.md %}) in this entry, which for example makes it easier to filter several lines at once. All lines that match these entries will be filtered out before displaying a dialog, and of course if no lines are left no dialog will be displayed.
