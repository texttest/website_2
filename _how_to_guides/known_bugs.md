---
layout: how_to_guide
title: "Known Bugs: don't fail tests when the error is expected"
---

# Known Bugs: don't fail tests when the error is expected

Use this mechanism to classify a test failure as 'known bug', for example when:

* You know about a bug but haven't got around to fixing it yet
* A feature is new and not yet working properly
* You have a bug that appears only intermittently

Telling TextTest about these kinds of known issues can prevent lots of people examining lots of failed tests in order to discover the same issue again. Also, "Known bugs" no longer count as failures and don't fail the build - TextTest still exits with code 0.

The easiest way to create a 'known bug' is by using the dialog in the GUI. Right-click the test(s) or testsuite where the bug should apply and select "Enter Failure Information". This can be done in either the dynamic or static GUI: the dynamic GUI can also provide immediate feedback if the selected test matches the information given.

We can then fill in the dialog as shown:

![The dialog for entering failure information](/assets/images/screenshots/texttest_report_bug.png#texttest_screenshot)

Here we imagine that when our application logs "after &lt;n&gt; seconds" this implies it has gone into a delay that isn't appropriate. So we fill in what text it should look for, which file it should look in, and then in the bottom section provide some description information, a full text to give and a short description. This creates a special file `knownbugs.<app>` in the test or suite's directory, which has a [format]({{ site.baseurl }}{% link _reference/automatic_failure_interpretation.md %}#knownbugs-file-format) that is easy to edit in a normal editor.

If we then run the test and it produces the indicated text, we then get a nice summary as well as the usual complete file differences. Note it has used our "brief description" given above in the Details column of the test tree view, while the full description appears in the Text Info window at the bottom right. (Here I've run two copies of the test to show what tests failing with knownbugs look like in the test tree when not selected)

![The dynamic GUI with two tests that failed with a known bug](/assets/images/screenshots/texttest_known_bug.png#texttest_screenshot)

Ordinarily, you will search for some text that will be produced in a certain file, as given by the "file to search in" entry. This will search the unfiltered version of the file (not the diff produced in the Text Info window). This can be inverted via the radio buttons in the top section, so that the bug is triggered when the text is not present. It can also be converted to a check for an exact match, which is mostly useful for small diffs in the "full difference report" (see below) where things have been removed and you don't want to trigger the bug if there are other differences, like the test not having even got to that point.

In addition to searching in specific files, you can also select "brief text/details" or "full difference report" for the matching. This will look in (respectively) the text that appears in the Details column or the text in the bottom right window, i.e. the actual difference report. Note however that it isn't generally possible to match on the first line of this text, which is an additional explanatory line added by the GUI and not part of the state of the test. This line will be different in the case of [running in batch mode]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}), which is why it isn't a good idea for TextTest to use it for matching.

When the tests are run, TextTest will then find all such "knownbugs" files, using its [mechanism for finding and prioritising files in the hierarchy]({{ site.baseurl }}{% link _reference/test_suites.md %}#extra_search_directory). All information from all such files will be used, the files do not overwrite each other.

## Saving you from reading the output

You can also use the 'known bugs' mechanism as a shortcut for classifying common failures. For example, if your application reports "Internal Error!!!" when something bad happens, you might not want to hunt through the log file to find that. In this case, use the 'known bugs' mechanism to tell TextTest about this so it can describe such a test failure as an Internal Error and save you the trouble of reading the log file.

If you still want such failures to also fail the build, tick the box "Report as 'internal error'" in the known bugs dialog.

## Re-runs to detect and classify flaky tests

There is a control to trigger reruns when known bugs are found, which is useful for intermittent problems (flaky tests). In that case the test will simply be restarted, up to a maximum of the number of times you give. When [running with a grid engine]({{ site.baseurl }}{% link _reference/grid_engines.md %}#queue_system_max_reruns), the tests will not necessarily be rerun on the same machine so it is also a way to circumvent temporary hardware issues in that case. The check box beneath it "Skip known bug reporting" allows for this mechanism to be used only to trigger reruns: in this case the test will not be reported any differently if the reruns continue to produce the same result.

<a id="allow_all_reruns_fail"></a>Normally, if a rerun count is given and every rerun still triggers the known bug, the test is reported as an "internal error" rather than a "known bug", on the grounds that a problem you expected to be intermittent turned out not to be. If the problem is something you accept may happen on every attempt, check the box "If all reruns fail, report as 'known bug' anyway rather than 'internal error'". The test will then be reported as a known bug in the usual way once the reruns are used up.

## Searching for previously reported bugs

Sometimes you end up in a situation where a test fails with a previously identified bug that has been reported on some other test. TextTest can help you find such bugs, via the dynamic GUI's "Find Failure Information" option. This will give you a list of all reported bugs in the test suite which match the selected test(s) and you can choose which one you want to apply, if any.

For the file format, and for how to connect TextTest to a bug-tracking system, see [Automatic Failure Interpretation]({{ site.baseurl }}{% link _reference/automatic_failure_interpretation.md %}).

