---
layout: how_to_guide
title: Analysing and updating the test suite directory structure
---

# <a id="-s"></a><a id="default.ReplaceText"></a>Analysing and updating test files within the test suite structure

When a large test suite has been created, you often want to gather information from it, or update its contents in a predictable way. It is very useful to be able to re-use TextTest's ability to parse and understand the structure while writing your own script in Python to analyse or update in terms of the applications, test suites and test cases. For more about how these are organised, see [Understanding TextTest Test Suites]({{ site.baseurl }}{% link _reference/test_suites.md %}).

There is thus a mechanism to plug in arbitrary scripts, which are run with "`-s <module_name>.<class_name>`", where `<module_name>` is some Python module and `<class_name>` is the name of the script. In order to pass arguments to such scripts, a form with `<option>=<value>` is used. For example, to call the default.ReplaceText script with appropriate arguments, you would call:

    texttest -s "default.ReplaceText file=stderr old=bad new=good"

TextTest includes several such scripts which have been found to be generally useful, which are [listed here](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=scripts_default.html). To see how to write your own such scripts, consult the [guide to writing your own configuration](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=writing_a_config_module.html).

The above example (default.ReplaceText) now has a version available from the static GUI (Replace Text in Files) which will probably be a more convenient way to run it than from the command-line as above. It is a particularly useful way to update lots of results in a predictable way. It is basically a search-and-replace mechanism with the advantage that you can [select tests in the normal ways]({{ site.baseurl }}{% link _reference/test_selection.md %}) (in the static GUI or via the command line) and the files relevant to the testsuite will be chosen for you. The above example will naturally replace all instances of "bad" with "good" in all "stderr" result files.

## <a id="default.ExportTests"></a>Transferring tests between different test suites

As another example of the above plugin script mechanism, it is possible to have several different test suites that are based on testing broadly the same application. For example you might have one master test suite with many different possible functionalities, where other projects want to take a part of it to adapt. You can achieve this with the "default.ExportTests" plugin script. This is used as follows:

    texttest <options> -s "default.ExportTests dest=/path/to/destination/suite"

The tests chosen via `<options>` will then be copied to an equivalent position in the destination suite. If they existed there already they will not be updated currently.
