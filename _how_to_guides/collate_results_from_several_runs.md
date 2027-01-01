---
layout: how_to_guide
title: Generate a test result report for runs on different days
---

# Generate a test result report for runs on different days

The example below is a configuration that is able to collect the results from all the batch runs called "nightjob" and collate them into one report.

    [batch_result_repository]
    nightjob:${TEXTTEST_HOME}/ci_results
    [end]
    
    [historical_report_location]
    nightjob:${TEXTTEST_HOME}/ci_reports
    [end]
    
    [batch_recipients]
    nightjob:anna@example.com,ben@example.com
    [end]
    
    [batch_use_collection]
    nightjob:true
    [end]
    
    [batch_collect_max_age_days]
    nightjob:1
    [end]

Each night you run the tests:

    texttest -b nightjob

To collect all the results together with runs from previous days, make a HTML report and send the summary email:

    texttest -b nightjob -coll

For more about these settings, see [generating HTML reports]({{ site.baseurl }}{% link _reference/html_report.md %}) and [collecting multiple emails into a single one]({{ site.baseurl }}{% link _reference/email_report.md %}#-coll). For how long old results are kept, and how to archive them, see [archiving test results]({{ site.baseurl }}{% link _reference/html_report.md %}#-manualarchive).
