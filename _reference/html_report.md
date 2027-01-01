---
layout: reference
title: Generating HTML reports
---

# <a id="-name"></a><a id="batch_result_repository"></a><a id="historical_report_location"></a><a id="historical_report_page_name"></a><a id="historical_report_colours"></a><a id="historical_report_piechart_summary"></a><a id="batch.GenerateSummaryPage"></a><a id="batch.GenerateGraphs"></a><a id="-collarchive"></a>Generating HTML reports

The HTML report is now the most widely used and feature-rich of TextTest's batch reports. To get an idea what this looks like, look at this [small example](https://texttest.sourceforge.net/include/documentation/documentation_4_5/htmlreport_example/index.html). Each day's results correspond to a column, while each test has a row. The results can be explored by clicking around. Note the toolbar at the top, which allows you to hide or show tests. The text box allows you to show only tests containing a certain string or regular expression. The coloured toggle buttons allow you to hide tests in a particular category: this uses the most recent result for each test. You can also hold down control and click them to show only that category.

For a real such page, you can view the [archive of nightly runs of TextTest's self tests](https://texttest.sourceforge.net/index.php@page=nightjob.html) page.

In order to store the information from the batch runs, the config file entry "batch_result_repository" should be set to a directory under which batch results can be stored. Results are then stored per test and run and are never overwritten: to recreate results for a particular run identifier it is necessary to explicitly remove the previous ones, either manually or via the archiving script described below.

For the location of the actual reports, set the config file entry "historical_report_location" to another directory. It is useful if this location can be accessed via http, as more features will then be enabled when the page is viewed.

So in summary, you need to add two configuration options, that look like this:

    [batch_result_repository]
    <batch_session>:/path/to/repository
    
    [historical_report_location]
    <batch_session>:/path/to/html/location

Test runs are identified by providing the "-name" option on the command line when running. If this is not provided, today's date will be used as an identifier, which will limit you to one run per day.

In order to actually generate the report, you will need an additional TextTest run with the -coll flag (see [HTML report integration with Jenkins]({{ site.baseurl }}{% link _reference/ci_integration.md %}#batch_jenkins_marked_artefacts) for an example) which will not run any tests but will instead rebuild all the reports from scratch based on what is in the repository and even in archived files (see below).

By default, each application will be shown on a separate page named after that application. An index page ("dashboard") will be created at the top level which will link to all the application pages and briefly indicate how many tests are succeeding and how many are failing. This index page is automatically generated when running with the "-coll" flag, but can also be regenerated alone : using -s batch.GenerateSummaryPage -b `<batch_session>`. The form of the page is determined by the file "summary_template.html" which will be copied to your "historical_report_location" the first time you build the pages. This can then be edited to e.g. add other relevant information and links to your dashboard page.

If you install "Matplotlib" (version 0.98 or later), a clickable graph that shows a summary of the test behaviour over time will be added at the top of the page. These graphs can also be generated alone by using -s batch.GenerateGraphs -b `<batch_session>`. Graphs generated in this way will currently include all runs which exist in the HTML pages. You can also then set "historical_report_piechart_summary" to "true" which will cause the little result summary tables to be replaced by Matplotlib pie charts if you think that looks nicer.

In order to generate webpages from archived data back to a given date, you can use "-collarchive date". It should always be used together with the "-coll web" option. I.e. texttest -a myapp -b myjob -coll web -collarchive 22Jan2012

## Configuring the details of the html page

Sometimes though it can be useful to have several applications directly on the same page, especially if they don't have so many tests each. In this case you can set the config file entry "historical_report_page_name": the name given will be used as the title of the HTML report and all applications with the same value will appear on the same page. In this case no index/dashboard page will be generated.

The colours in the site are also configurable: use the config file dictionary setting "historical_report_colours". To see how to set this, look at the [config file table](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=configfile_default.html) and pattern match on the default value. Note that you can now configure the run header colours per day of the week if you wish to highlight runs made, for example, at the weekend when more tests may be run.

## <a id="historical_report_resources"></a>Showing detailed performance/memory information in the HTML report

If you're making use of [TextTest's performance and memory testing features]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}) it can be useful to have this information displayed directly in the table also. To do this you can set the config setting "historical_report_resources". For example:

    [historical_report_resources]
    nightjob:performance
    nightjob:memory

would cause an additional row for performance and an additional row for memory to be generated for every test that had such information (with "-b nightjob" in this case, of course).

Such rows can be noticed as the data in the cells is right-justified rather than left-justified, and there is no "row header" cell. The text will show the difference in that measurement, even if it was not sufficient to fail the test. This replaces the earlier separate reports for this which existed in TextTest 3.26 etc.

## <a id="historical_report_subpages"></a><a id="historical_report_subpage_cutoff"></a><a id="historical_report_subpage_weekdays"></a>Configuring which subpages are produced in the HTML report

Up to TextTest 3.12 there were two "subpages" produced as part of the HTML report: one showing the last six runs and one showing all of the runs. This is now completely configurable. The names of the subpages produced are controlled by the config file setting "historical_report_subpages", which by default will contain only "Last six runs" which works as before. It is however easy to remove this page via the {CLEAR LIST} mechanism.

Such a subpage will contain a subselection of the runs present in the repository. If no subselections are specified, all the runs will be included. So restoring 3.12's "All" page is just a matter of adding:

    historical_report_subpages:All

There are two ways of subselecting the tests. You can specify a cutoff point, similar to "Last six runs", by specifying the dictionary entry "historical_report_subpage_cutoff". This should be keyed on the name of the subpage specified as above, and the value is the number of runs to include. You can also filter on days of the week, by providing a list of weekdays to include in the entry "historical_report_subpage_weekdays", which is also keyed on the name of the subpage. So for example, if we wanted to include a page with the last fortnight's results and a page only showing runs done at the weekends, we could do:

    historical_report_subpages:Last Fortnight
    historical_report_subpages:Weekend
    
    [historical_report_subpage_cutoff]
    Last Fortnight:14
    
    [historical_report_subpage_weekdays]
    Weekend:saturday
    Weekend:sunday

## <a id="-manualarchive"></a><a id="batch.ArchiveRepository"></a><a id="batch.ArchiveHTML"></a>Data mining old test results, and archiving them by hand

All data files are automatically deleted by default except for the last six runs, the latest month, and any other subpage you have configured. To keep older results and take over the job of archiving them (otherwise website generation will eventually become extremely slow, as the repository will grow without limit), you now need to supply the flag "-manualarchive" alongside "-coll".

Then you will need to run the script "batch.ArchiveRepository" from time to time, to achieve this. It has arguments 'after' and 'before' for the time period to archive (The batch session to do it on is provided in the normal way via -b on the command line). The dates should be in the same format as the dates on the pages, e.g. 21Jan2025. The generation only uses files from the last month by default, but even so just searching for the files can take a while if there are a lot of them.

It doesn't actually delete things but creates a tarball in the location specified by "batch_result_repository", named by the date provided. By generating using the "-collarchive" flag (see above) you can include this data when generating the pages afresh.

You can also specify individual named runs to remove, for example if you made a mistake when kicking off a run which has written to the repository. This is done via e.g. -s "batch.ArchiveRepository name=MyRun"

If you have specified a weekday-specific page using "historical_report_subpage_weekdays" (see above) it can be useful to keep a longer time period for those weekdays, so that this page is not unduly truncated. This can be done with the parameter "weekday_pages_before", with the same format as above. So for example if on March 1st you decide to keep all data for February but only the weekday pages for January, you would specify

    texttest -b <batch_session> -s "batch.ArchiveRepository before=01Feb2013 weekday_pages_before=01Jan2013"

It is also possible to archive the actual HTML pages, as well as the stored test results. It takes a lot longer for there to be so many of these that it's a problem (a year or even two of data is no problem), but even so it has been known to be useful to archive them after 10 years or so...

This is done at the granularity of 1 month, using the script batch.ArchiveHTML, for example:

    texttest -b <batch_session> -s "batch.ArchiveHTML before=Jan2012"
