---
layout: reference
title: Integration with continuous integration servers
---

# <a id="batch_external_format"></a><a id="batch_external_folder"></a>Integration with continuous integration servers

Many teams use a CI server and keep up-to-date information about test status available to all developers at all times. First, you need to set up [batch mode]({{ site.baseurl }}{% link _reference/batch_mode.md %}) so your tests can run unattended. Then you need to configure it to produce results that your CI server can interpret.

The option "batch_external_format" allows you to generate texttest results in various formats. Set it to one of:

* "trx" for Visual Studio's trx format, 
* "jetbrains" to generate the XML that is understood by JetBrains IDEs. 
* "junit" to match the format used by the popular unit testing tool [JUnit](https://junit.org/).

Most CI servers will understand at least one of these formats, and this makes it easy to plug TextTest into existing build systems. Note that some information is lost compared with TextTest's own reporting, and it is advisable to additionally generate the [HTML pages]({{ site.baseurl }}{% link _reference/html_report.md %}). The CI server will give a basic indication that something is wrong, which you can then investigate by [reconnecting]({{ site.baseurl }}{% link _reference/reconnecting.md %}#-reconnect) to the failed tests.

If you set "batch_external_format" in your config file, then texttest will produce results for the specified format in the run directory (under TEXTTEST_TMP). It will also collate all the test results if you additionally specify a 'batch_external_folder'. The behaviour is the same for trx and jetbrains - it makes a single file there with all results. 

The example below shows how to configure jetbrains format. TRX is very similar.

    [batch_external_format]
    ci:jetbrains
    [end]
    
    [batch_external_folder]
    ci:${TEXTTEST_HOME}/../jetbrains_results
    [end]

Run the tests:

    texttest -b ci

Collate all the results into the batch_external_folder:

    texttest -b ci -coll

## JUnit format example

For the JUnit format it always creates one xml file per test. For example:

    [batch_external_format]
    ci:junit
    [end]
    
    [batch_external_folder]
    ci:${TEXTTEST_HOME}/../junit_results
    [end]

As before, you run the command `texttest -b ci` to activate this batch mode configuration. The CI server should be configured to collect results from `junit_results/**/*.xml`.

In the Junit XML files there is a space for the time taken by the test. By default, this will be filled with the contents of the "performance" file, if this is collected (see [here]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}) for details of how this works). Sometimes, however, you might want some other time value extracted from a log file placed in this field, in which case you should set the "default_performance_stem" field accordingly. So if you collect the resource "my_cpu_usage", you ensure this ends up in the Junit XML file by doing

    default_performance_stem:my_cpu_usage

Note: if you are using TextTest with Java, you may want to look at [this page](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=testing_java_with_texttest.html) for more tips.

## <a id="batch_jenkins_marked_artefacts"></a><a id="batch_jenkins_archive_file_pattern"></a>HTML report integration with Jenkins

If you start your tests from the continuous integration software [Jenkins](https://www.jenkins.io/), TextTest will notice this and will try to establish what has changed in Jenkins since the last build. The resulting HTML report will then have an additional row marked "Changes", which will create links with the names of people who have committed changes, linking directly to the Jenkins pages with the changes. If you are also using [Jira](https://www.atlassian.com/software/jira) for bug tracking it will also identify bug IDs in the commit messages and link those directly also.

This functionality relies on [Jenkins fingerprinting](https://www.jenkins.io/doc/book/using/fingerprints/), which you need to enable. Another complication is that the fingerprints for a job are written only after it and all its post-steps have exited, so to generate the report with correct changes information from the same job requires starting TextTest in the background and decoupling it from Jenkins. You do this as follows, from within the Jenkins job:

    export BUILD_ID=none # Stops Jenkins from killing this process when the job exits
    texttest -coll web -b <batch_session> &

You can also tell it to highlight changes in particular artefacts produced as part of the Jenkins build, in case these are imported from outside the Jenkins build periodically and so changes in them aren't picked up via normal means. You then set, for example

    [batch_jenkins_marked_artefacts]
    nightjob:mypackage.mycomponent

This will cause the plugin to check if the artefact mypackage.mycomponent has been changed, and if it has, add a message "mypackage.mycomponent was updated" to the Changes row. Like all other batch settings this can be configured based on the batch session ID.

A new and rather experimental feature is to double-check Jenkins' fingerprint data. When simultaneous builds are enabled the fingerprints are sometimes wrong, as they are only based on the latest file for a particular component when the build is made. You can achieve this by setting "batch_jenkins_archive_file_pattern" to a path: this will then look in the workspace for the artefacts matching the archived version of a particular build and try to highlight when these differ from what Jenkins thinks they are.

## Other continuous integration systems: Azure DevOps and GitLab CI

TextTest also recognises when it is run from [Azure DevOps Pipelines](https://azure.microsoft.com/products/devops/pipelines) (the environment variable SYSTEM_TEAMFOUNDATIONSERVERURI is set) or from [GitLab CI](https://docs.gitlab.com/ci/) (GITLAB_CI is set). The support here is more limited than for Jenkins: there is no "Changes" row. In all three cases, though:

- If no run name is given with -name, the build number from the CI system (BUILD_NUMBER, BUILD_BUILDNUMBER or CI_JOB_ID respectively) is appended to the date to form the run name, rather than using the date alone.
- The column headers in the HTML report get an extra link to the CI job that produced each run (for example "Gitlab Pipeline #1234").
- The summary page notes which pipeline or job produced it, with a link to it.

No configuration is needed for this, as everything is read from the environment variables the CI system sets.
