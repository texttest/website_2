---
layout: how_to_guide
title: Manage failures in CI
---

# Manage failures in CI

When the tests fail in a remote CI run, you will want to inspect the results and work out what to do. You should have [CI set up]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}) so you can see when any tests have failed, and download a package of all the result files - the [sandbox folder]({{ site.baseurl }}{% link _reference/sandbox.md %}) for the run.

Locally, unpack the result files, for example in `~/.texttest/tmp` which is the default place TextTest will look. Start the [static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}) on your local clone of the tests corresponding to the ones that failed in CI. Select all the tests, and on the "Actions" menu choose "[Reconnect...](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=running_texttest_unattended.html#-reconnect)" and browse to the location where you unpacked the results files (in this example, `~/.texttest/tmp`). It should open a [dynamic GUI]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}) with the results exactly as if you had run them locally. You will be able to view test status, [approve results]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#unsaveable_version), mark [known bugs]({{ site.baseurl }}{% link _how_to_guides/known_bugs.md %}) or adjust [scrubbers]({{ site.baseurl }}{% link _reference/scrubbing.md %}) so that everything is green. Hopefully when you push these updates, the next run in CI will be green too.

## Flaky tests

If the next run in CI is not green, then you may have flaky tests. The lazy way to fix that is to run it again until it passes. This is often not a long term good strategy. In many cases it's the system under test that is non-deterministic and you need to improve the code to remove race conditions and suchlike. You may not have isolated your system from other things running on the same machine. Check there is not a conflict over file system or other resources. It could be another system your code connects to that's non-deterministic that you need to replace with a mock or a fake. For how to run a test many times, see [pinning down flaky tests]({{ site.baseurl }}{% link _how_to_guides/flaky_tests.md %}).

For GUI tests, flakiness can be caused by not waiting long enough for things to appear on the screen. It's much better to wait for something concrete than putting in 'sleep' statements that 'usually' work but not always.
