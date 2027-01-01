---
layout: reference
title: Versions of tested applications
---

# <a id="-v"></a>Versions of tested applications

As part of keeping your tests in sync with the system under test (SUT), you may run into difficulties if the same test suite is expected to be able to test different versions of the SUT. The simplest way is to make [tags or branches of the tests]({{ site.baseurl }}{% link _reference/version_control.md %}) that match the releases. Sometimes it's easier to compare different releases if all the versions of the tests are available at the same time. This is what the 'versions' mechanism is for in TextTest. For how to do this, see [make a release version]({{ site.baseurl }}{% link _how_to_guides/make_a_release_version.md %}) and [approving files for different platforms]({{ site.baseurl }}{% link _how_to_guides/platform_differences.md %}).

A version is simply identified by a name (note - the name may not contain dots, so use 'version_2_4_1' instead of 'version_2.4.1'). For each TextTest file type (see the [guide to TextTest test suites]({{ site.baseurl }}{% link _reference/test_suites.md %})), the framework will then look also for files called `<root>.<app>.<version>` where `<root>` is "environment", "config", "testsuite" etc. in each case. If such a file does not exist, `<root>.<app>` is then always used. If the file does exist, it is used instead of `<root>.<app>` in the case of files in test cases (which are interpreted by the SUT) and Standard List Format files (i.e. the `testsuite.<app>` files). In the case of Standard Dictionary Format (i.e. the config and environment files), however, they are interpreted as overriding particular entries in the dictionary, so that entries not present in `<root>.<app>.<version>` are read from `<root>.<app>`. For more about these formats, see [file formats]({{ site.baseurl }}{% link _reference/file_formats.md %}).

The presence of versioned files also affects the [mechanism for finding and prioritising files in the hierarchy]({{ site.baseurl }}{% link _reference/test_suites.md %}#extra_search_directory). In this case the search path is essentially processed in order once per version present. This means that a data file or environment file in a test suite which has a relevant version suffix will be preferred to a file that has no such suffix but is found in the test case.

It is possible to [approve test results with a version identifier]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#approving-versions), so that they will be used for comparison next time that version is run. So particular tests can have version-specific results while others are shared between all versions.

To specify a version to run, fill in the "Run this version" field under the Running/Basic tabs on the [static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}#running-tests-from-the-static-gui), or use `-v <version>` on the command line.

For running the same tests against different copies of the system, see [using checkouts]({{ site.baseurl }}{% link _reference/checkouts.md %}).

## <a id="base_version"></a><a id="version_priority"></a>Aggregation of versions

Several versions can be "aggregated" and used at the same time. This is done by specifying `-v <version1>.<version2>` on the command line, and can be applied to any number of versions.

Note that such aggregation is not order-specific. Running with `-v a.b` will be exactly equivalent to running `-v b.a`: no preference is indicated by the ordering. This can be a problem when there are settings for version a and version b which are in conflict - it is essentially not defined which will be preferred to which.

To clearly define which versions should be preferred to which other versions, use the `version_priority` config file setting. This takes the form of a [dictionary]({{ site.baseurl }}{% link _reference/file_formats.md %}#dictionary-entries-in-config-files), where the keys are version names and the values are numbers, where a low number implies that the settings for that version should be used in preference to another version. The default priority is 99 for all files.

You can also say that a version "inherits" settings from another by adding the `base_version` entry to the config file. Thus if `config.<app>.v1` contains the line `base_version:v2` then all the files for v1 are also read as well as those for v2. Note that v1 will win if they conflict. Running v2 won't read the files for v1.

## <a id="extra_version"></a>Running Multiple versions

Note that the syntax `-v <version1>,<version2>` is similar to `-a <app1>,<app2>`: i.e. it will first run everything with version1 and then run everything with version2.

It can be useful to always start an additional version when running tests. Adding the line `extra_version:v2` will mean that you always run v2 in addition to whichever versions you have selected explicitly.

When multiple versions are given to the static GUI in this way, only one line will appear in the test tree view for each test, irrespective of how many versions it is present for. A separate count is then kept of the number of tests and the number of distinct tests: the latter is a count of how many rows are being shown. Actions such as copying and pasting will apply to all versions of the test. In the [dynamic GUI]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}) however a separate tree will be produced for each version so that the results can be viewed separately.

For running several _copies_ of the same test, see [pinning down flaky tests]({{ site.baseurl }}{% link _how_to_guides/flaky_tests.md %}). (The `-cp` command line flag is essentially just syntactic sugar for running multiple versions whose names are generated on the fly: i.e. `-cp 3` is the same thing as `-v ,copy_1,copy_2`).

## <a id="batch_extra_version"></a>Versions in batch sessions

You might have a named [batch session]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}) 'nightly' that you use on the command line like `texttest -b nightly`. You might want to specify which version a given batch session should use. This entry in your config file would mean that the 'nightly' batch job by default would run against both the normal tests and additionally the version named 'v2':

    [batch_extra_version]
    nightly:v2
    [end]

You can override and add to this setting on the command line. For example, if they are likely to consume a lot of resources and you want more control. The following examples show what combinations of these flags will result in.

| Command | What runs |
|---|---|
| `texttest -b ci` | the normal tests only (ci is not mentioned under `batch_extra_version`) |
| `texttest -b nightly` | the normal tests, then again as version v2 (because nightly is mentioned in `batch_extra_version`) |
| `texttest -b nightly -v v2` | v2 only, since it's already the extra version |
| `texttest` without `-b` | the normal tests only |

For more details on batch mode see [running TextTest unattended](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=running_texttest_unattended.html).

## <a id="comparetest.PrintObsoleteVersions"></a>Managing versioned results

Such versioned results are easy to create but tend to be hard to remove, you can end up with a lot of identical files with different version IDs. To help solve this, the [plugin script]({{ site.baseurl }}{% link _how_to_guides/update_test_suites.md %}#-s) `comparetest.PrintObsoleteVersions` will identify such redundancy for you so that you can remove the files. Note you will need to work around a bug by specifying a [scrubber]({{ site.baseurl }}{% link _reference/scrubbing.md %}) in your config file like this:

    [scrubbers]
    default:no such text
    [end]

The `comparetest.PrintObsoleteVersions` plugin script will also warn where versions are equivalent but not redundant. For example, if the files `stdout.myapp` and `stdout.myapp.2` are identical, then `stdout.myapp.2` will be suggested for removal. If `stdout.myapp.2` and `stdout.myapp.3` are the same, then only a warning is printed.
