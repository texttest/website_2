---
layout: reference
title: Understanding TextTest Test Suites
---

# Understanding TextTest Test Suites

A guide to the files and directories that make up test cases in a TextTest suite. If you would like to run a script over all the test cases in a particular suite or set of suites, see [update test suites]({% link _how_to_guides/update_test_suites.md %}). If you want to set up test cases that run the system under test more than once, see [multiple runs]({% link _how_to_guides/multiple_runs.md %}).

## Glossary

To avoid confusion, here is a quick list of definitions:

* **System Under Test (SUT)** – The program that you wish to test. Assumed to be available as an executable file.
* **Test Application (or just Application)** – A set of TextTest files corresponding to testing a particular SUT.
* **Test Case** – defines a particular way to run the SUT, and the textual output to be expected.
* **Test Suite** – a group of Test Cases or (recursively) Test Suites which are in some way related.

## <a id="-d"></a><a id="TEXTTEST_PATH"></a><a id="TEXTTEST_ROOT"></a>The Root Directory {#TEXTTEST_HOME}

This is the first thing determined by TextTest on being called, and is where in your file system it will start to look for tests. All test files are placed in subdirectories of this directory. It is determined as follows:

1. If the command line option "-d" has been set, use the value of that.
2. If not, but the environment variable "TEXTTEST_PATH" is set, use that.
3. If not, but the environment variable "TEXTTEST_HOME" is set, use that.
4. If none of the above, use the current working directory.

For normal usage, you should set TEXTTEST_HOME to an appropriate value. It is always set internally by TextTest, however its value is initially determined, so its value may be used in the configuration files that are described below.

It is possible to have multiple roots, as the name TEXTTEST_PATH suggests. TEXTTEST_PATH and TEXTTEST_HOME are essentially aliases of each other, and both can be set in a similar way to PATH, i.e. on POSIX-based systems a colon-separated list can be provided, or on Windows a semicolon-separated list. This means that tests from disparate locations can be loaded into the same TextTest run.

For this reason TextTest also sets the additional variable TEXTTEST_ROOT which refers to the root of the test tree for the application concerned. This is to avoid referring to TEXTTEST_HOME in configuration files which is problematic both because it might refer to multiple roots, and because of the subdirectory searching described in the next paragraph.

## <a id="-a"></a>Test Applications

To test a system with TextTest, the first thing to do is to choose a unique identifier to be used as an extension for all files relevant to that application. It does not matter what this is. For the next few paragraphs this variable is indicated by `<app>`. On Windows, you will probably want to associate this extension with a text editor like notepad or wordpad. The use of file extensions for this purpose is historical: TextTest grew up on UNIX where file extensions do not have the meaning that they do on Windows.

Basic information about an application and how to run it appears in a file called `config.<app>`, generally referred to as the "config file". TextTest will look for files with names of this format to determine which applications it will run. It will start looking at the root directory and look in that directory and one level down in the directory structure: this is so that tests for related applications can easily be grouped together in subdirectories of the root directory. When TextTest is started, it will by default look for and use all config files it can find. To tell it to look for just one particular application, specify "`-a <app>`" on the command line. You can also specify several applications by using a comma-separated list, i.e. "`-a <app1>,<app2>`"

## Config Files

This file basically consists of key, value pairs, where the keys are "properties" with names predefined by TextTest. The full list of these entries is dependent on your configuration module, and is documented here in the form of tables for the [default](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=configfile_default.html) and [queuesystem](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=configfile_queuesystem.html) configurations, as well as the [personal config file](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=personalpreffile.html). The file itself has a [specific format]({{ site.baseurl }}{% link _reference/file_formats.md %}), which you will need to become familiar with.

One such file must be present at the top level of your test suite, to define the "application under test" as understood by TextTest - see the previous paragraph. However, it is also possible to override some of the settings for individual tests and test suites by creating additional config files in those locations. For those tests, the config settings from the top level will be used unless overwritten by a locally defined file.

Not every setting in the configuration documentation can be overridden here: some are reserved for being changed only at the application level. Unfortunately we don't currently have a full list of which ones these are - the best thing to do is try it out and report errors if you feel something "ought" to work in a test when it doesn't.

It is also possible to have a [personalised config file]({{ site.baseurl }}{% link _how_to_guides/configure_editor.md %}) which accepts all the same settings as the normal config file, and will override anything provided there. This is particularly useful for setting things like [GUI preferences](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=personalising_ui.html).

## <a id="interpreter"></a><a id="interpreters"></a>Defining how to run the System under Test {#executable}

The first entry that must be defined is "executable", which defines the path to the SUT and without which nothing much will happen. This should be an absolute path, although environment variables may be included. If you create your application via the initial creation dialog, you locate this file via the GUI and the setting is created for you.

There are a couple of circumstances under which relative paths will be accepted. One is if the same name is also included as a data file using one of the "`*_test_path`" settings: this allows you to vary the executable used. It can also be the name of a Java class that will be found on the Java class path, provided you set "interpreter" to "java" (below).

The entry "interpreter" allows you to specify a program to use as interpreter for the SUT, in the case that it is a script rather than a binary. To some extent TextTest will try to infer this from the file extension (e.g. set it to "python" if the file ends in ".py", "java" if it ends in ".jar"), but it is sometimes necessary to specify it explicitly.

Arguments can be provided to the interpreter program via the "interpreter_options" files, see [below](#using-options-files-to-set-command-line-options).

It is now also possible to chain several interpreter programs together. This can be done using the "interpreters" section in the config file. For example, suppose we want a command line of the form:

    python -u /path/to/coverage -x /path/to/storytext -i tkinter /path/to/executable -a -b -c

We can configure this in the config file like this

    executable:/path/to/executable

    [interpreters]
    python:python
    coverage:/path/to/coverage
    storytext:/path/to/storytext
    [end]

and each of these programs can have its options configured separately using the keys from the config file. I.e. I can create a file "`python_options.<app>`" containing "-u", a file "`coverage_options.<app>`" containing "-x" and so on. It's then easy to use the test suite structure to vary these option lists independently of each other.

## Sharing config file settings between applications {#import_config_file}

Sometimes it can be very useful to share configuration settings between several related applications. In that case you can use the "import_config_file" entry to identify files of the same format whose settings should be included. The file should be found under TEXTTEST_HOME, in the same way as described in the above paragraph for the config files themselves. Such a file doesn't need to have a particular name. It can also be stored in an arbitrary location, see [below](#extra_search_directory) for a description of how TextTest searches for files.

## Test Suites {#auto_sort_test_suites}

A Test Suite is a recursive collection of test cases arranged in a particular order. It is defined for a Test Application by a directory in the file system containing a local file called `testsuite.<app>`. This file is automatically generated by the TextTest GUI so you shouldn't need to edit it directly.

It lists subdirectories in the order in which they should be considered. These subdirectories may correspond to test cases or may themselves be test suites. Its format is briefly documented [here]({{ site.baseurl }}{% link _reference/file_formats.md %}#testsuite). Having found a test application by finding `config.<app>`, TextTest will then look at `testsuite.<app>` in the same directory to determine what the full test suite consists of. It will then look, in the order given, at all the subdirectories specified, and where they are themselves test suites, will repeat this process recursively until all specified test cases have been found. Each test suite directory, apart from the top level one, will have the same name as the test suite itself.

Note that `testsuite.<app>` files are generated and edited automatically when using the [static GUI](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=static_gui.html) to create test cases or test suites. However, it is also useful to view and edit them by hand: the static GUI will automatically refresh if the elements in the test suite file are re-ordered, and the contents of the Description fields are added as comments to this file.

If you find that managing an explicit order of tests is too much effort, you can set the "auto_sort_test_suites" config file setting to "1". The order in the testsuite files will then be ignored and all test suites and test cases presented in alphabetical order.

## <a id="filename_convention_scheme"></a>Test Cases {#log_file}

A test case is represented in TextTest by a particular directory in the file system, and the name of the test case is always the same as the name of the directory. Many test applications may share the same test case if desired. Any directory referred to by a "testsuite" file as described above which does not itself contain a testsuite file will be considered to be a test case. "Definition files" may also be placed in the test case directory and tell TextTest how to run the SUT for this test case.

For new test suites, you will want to use a config value "filename_convention_scheme", which should be set to "standard". Due to backwards-compatibility the `classic` names are still the default, which is a little confusing. The following files will be taken as test definition files:

* `environment.<app>` - This will be interpreted as environment variables to be set for the system under test.
* `options.<app>` - This will be interpreted as command line options to be given to the system under test. They may now also be used in test suites, see [section below](#using-options-files-to-set-command-line-options).
* `interpreter_options.<app>` - This will be interpreted as command line options to be given to the interpreter program.
* `knownbugs.<app>` - This will be interpreted as [automatic failure interpretation](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=automatic_failure_interpretation.html) information.
* `stdin.<app>` - This will be redirected to the system under test as standard input. In the "classic" naming scheme it should be called `input.<app>`
* `traffic.<app>` - These are used to capture interaction with third party products in TextTest's [mock functionality](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=faking_it_with_texttest.html).
* `usecase.<app>` - e.g. [StoryText](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=gui_tests.html) will be configured to replay the system under test from this file.
* `externalmocks`, `pythonmocks` and `httpmocks` - used by CaptureMock.

Naturally you should avoid using these reserved names for any other purpose, such as test data files. TextTest will try to warn you if you do.

The expected output files from the SUT are also stored in this directory: these will be compared with the actual result for each test run. By default, the standard output of the system under test is redirected to `stdout.<app>` (`output.<app>` in the classic naming scheme), while its standard error is redirected to `stderr.<app>` (or `errors.<app>` in the classic scheme).

Other textual output files can also be collected, and the collection of these can be disabled: look [here](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=extra_files.html) for details of how. For an example, see [use additional files as part of approved baseline]({{ site.baseurl }}{% link _how_to_guides/gather_output_files.md %}).

TextTest assumes that high-level information of interest to it will be logged to one particular result file. This file is indicated by the "log_file" config file entry and defaults to "stdout" or "output" depending on naming scheme (i.e. the standard output of the SUT). Many different features of TextTest will look here for information to extract of one sort or another.

## Finding and prioritising files in a test suite {#extra_search_directory}

By now the idea should be emerging that TextTest follows the principle of "Convention over Configuration", and uses particular names to indicate files for particular purposes. A TextTest test suite therefore consists of such a [hierarchical directory structure]({{ site.baseurl }}{% link _tutorials/configure_new_system_under_test.md %}), where many such files may be found.

There arise many situations where TextTest has to find a particular file in this structure. Files containing environment variable settings (described [below](#using-environment-files-to-set-environment-variables)), files containing [test data](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=texttest_sandbox.html), and files containing [failure interpretation information](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=automatic_failure_interpretation.html) all need to be organised in some hierarchical way. The basic idea is that the position a file is stored indicates which tests it should apply to, so that a file in a test suite applies to all tests contained in that test suite.

So if TextTest needs to find a particular file, it will first look in the test, then in the parent test suite, and recursively repeat up to the root test suite. The config file entry "extra_search_directory" can then be used to extend this search path further to look for additional files outside the test structure. As this is a dictionary it can be keyed on the type of file searched for, so that different search paths can be provided for different file types. The "default" key can be specified to make the same search path apply to all files. This setting can also apply to the "imported config files" described above, so that they can also be stored outside the given test suite structure.

## Using Options Files to set Command-line Options

Any test suite or test case can tell TextTest to pass command-line options to the SUT by providing an options file. This is a file called `options.<app>`. The contents should just be the options as the SUT understands them on a single line. These options files are found and prioritised via the mechanism described above, and may also contain references to environment variables. All such files are considered and all options found will be set. This means that such files do not override each other: the options provided will be the union of everything found along the way. It is however possible to clear options set higher up: this is done via the syntax {CLEAR ...} as in the config file. For example, if a test suite contains "options.app" with the contents "-foo 1" and a test in it has "options.app" containing "-bar 2", then the application will be run with "-foo 1 -bar 2". It is however possible to override this : the test options file can instead contain

    {CLEAR -foo 1} -bar 2

which will instead cause it to be run with options "-bar 2". It is also possible to simply write "{CLEAR}", in which case all more general options files will be ignored.

For the most part options files will be combined in order, so care is needed in case the SUT is sensitive to the order of the arguments. TextTest will however attempt to insert optional arguments (beginning with "-") before positional arguments as best it can, but it isn't always possible to tell which is which as TextTest has no understanding of what arguments the SUT actually accepts. In the case of "-foo 1", the "1" could be an argument to the "-foo" option or it could be a separate positional argument. TextTest will assume the former in this case.

In a similar way command-line options can be provided to the interpreter program using files named "interpreter_options". For example these might be JVM options to a Java program.

## Using Environment Files to set Environment Variables

Any test suite or test case can tell TextTest to set environment variables by providing an environment file. This is a file called `environment.<app>` or just `environment` (it has been found that applications often need to share environment variables). This file is a simple dictionary-style format with the environment variable names as keys and their values as entries: the format is documented briefly [here]({{ site.baseurl }}{% link _reference/file_formats.md %}#environment). These environment files are found and prioritised via the mechanism described above: all such files are considered and all variables will be set, although if the same variable is set by several files the most specific one in the hierarchy will of course be chosen.

The values of the variables may themselves contain environment variables: if so, this should be done UNIX-style using `$<var_name>`.

In a similar way to above, the value may also be unset using the following syntax:

    MY_ENV_VAR:{CLEAR}

which will remove any setting of MY_ENV_VAR set by suites higher up the hierarchy, or from the shell from which TextTest was started.
