---
layout: reference
title: Reconnecting the User Interfaces to batch results
---

# <a id="-reconnect"></a><a id="-reconnfull"></a>Reconnecting the User Interfaces to batch results

[Batch mode]({{ site.baseurl }}{% link _reference/batch_mode.md %})'s [email report]({{ site.baseurl }}{% link _reference/email_report.md %}) is all very well, but alone it doesn't give you the power of the GUI to view results in detail or to approve them if that would be appropriate. It can be very useful to "reconnect" the GUI as if a batch run had been run using it. For a simple example, see [manage failures in CI]({{ site.baseurl }}{% link _how_to_guides/failures_in_ci.md %}).

To reconnect to a previous test run, select "Reconnect" from the Actions menu in the Static GUI, which will bring up a dialog where you can browse your file system to find the files for that run. These files are the "sandbox" directories and will be located under the location specified by the [TEXTTEST_TMP]({{ site.baseurl }}{% link _reference/sandbox.md %}#TEXTTEST_TMP) environment variable for the batch run itself, which defaults to ~/.texttest/tmp if you don't set it. They should not be confused with the "[batch_result_repository]({{ site.baseurl }}{% link _reference/html_report.md %}#batch_result_repository)" location, used only for the HTML report. (You can also provide the "-reconnect `<directory>`" option on the command line to the dynamic GUI ("-g") or console interface ("-con")).

There are essentially two ways to select previous runs. Either you explicitly select the run directory (it will be called something like "nightjob.version.13Aug171624.9856"), or you leave the parent directory selected and provide a version filter in the "Version to Reconnect to" field. This last possibility will then load in all runs that were run with that version identifier, or some more specific version identifier: i.e. if you provide "foo" it will load runs for "foo.bar" and "foo.blah" also if they exist. Not selecting either will load in every previous run that has left files in the relevant temporary space.

There is a switch at the bottom which allows you to choose between a quick re-display of what was displayed in the original batch email report, and an option to recalculate the results from the raw files. If for any reason the quick re-display isn't possible, it may trigger a recomputation anyway.

The recomputation, whether explicitly requested (-reconnfull on the command line has the same effect) or auto-triggered, will take the raw output of the run reconnected to and reapply the text filtering mechanisms to it, and also re-evaluate any [automatic failure interpretation]({{ site.baseurl }}{% link _reference/automatic_failure_interpretation.md %}) that could be triggered. This is useful if you have updated your config file filters in the meantime and want to see if they are applied correctly. It is, of course, a good deal slower than simply re-reporting what was present before, as occurs by default.
