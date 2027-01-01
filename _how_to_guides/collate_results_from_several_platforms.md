---
layout: how_to_guide
title: Generate a test result report for runs on different platforms
---

# Generate a test result report for runs on different platforms

The example below is a configuration that collects the results from two batch jobs, for linux and windows, into one report.

    [batch_result_repository]
    nightjob:/path/to/shared/folder/ci_results
    [end]
    
    [historical_report_location]
    nightjob:/path/to/shared/folder/ci_reports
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
    
    [batch_collect_compulsory_version]
    nightjob:linux
    nightjob:windows
    [end]

To use it, first run the tests for each version on the respective machines:

    texttest -b nightjob -v linux
    texttest -b nightjob -v windows

Note - all the machines that run tests you want to collate into the same report need to be able to access the same TEXTTEST_TMP folder (by default ~/.texttest/tmp) and the same "batch_result_repository". 

To collect all the results together, make a HTML report and send the summary email:

    texttest -b nightjob -coll

If you only want to send the email without also making a HTML report:

    texttest -b nightjob -coll mail

For more about these settings, see [generating HTML reports]({{ site.baseurl }}{% link _reference/html_report.md %}) and [collecting multiple emails into a single one]({{ site.baseurl }}{% link _reference/email_report.md %}#-coll).
