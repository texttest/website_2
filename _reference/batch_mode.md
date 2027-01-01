---
layout: reference
title: Batch Mode
---

# <a id="-b"></a>Batch Mode

It can be very useful to have TextTest run unattended and regularly and provide the results in an email, an HTML report or on your continuous integration server instead of one of the [interactive user interfaces]({{ site.baseurl }}{% link _reference/interfaces.md %}). That is the purpose of "batch mode". To select batch mode, provide the command line option "-b `<batch_session>`" or fill in the "Run Batch Mode Session" tab under "How to Run" in the static GUI. In general, you will probably want to start such batch runs via a script, for example using crontab on UNIX, or from a continuous integration server. TextTest integrates directly with [Jenkins]({{ site.baseurl }}{% link _reference/ci_integration.md %}#batch_jenkins_marked_artefacts), Azure DevOps Pipelines and GitLab CI. Any other CI server, including GitHub Actions, will generally still work but not quite as smoothly.

For a short introduction to batch mode, see [running tests unattended]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}). For more about the reports, see [generating HTML reports]({{ site.baseurl }}{% link _reference/html_report.md %}), [the email report]({{ site.baseurl }}{% link _reference/email_report.md %}) and [continuous integration servers]({{ site.baseurl }}{% link _reference/ci_integration.md %}). To look at the results in the GUI afterwards, see [reconnecting to batch results]({{ site.baseurl }}{% link _reference/reconnecting.md %}).

## Configuring Batch mode

The batch mode "session" is simply an identifier that defines a particular sort of batch run. Most of the batch mode configuration can be defined per session. Any identifier at all can be provided, and if no configuration is recognised for that session name default settings will be used. All of the batch mode config file settings that start with "batch_" (described below) are "composite dictionary entries" with the batch session names as keys, it is recommended to read the [file format documentation]({{ site.baseurl }}{% link _reference/file_formats.md %}) for what this means.

For a straightforward example of a batch mode configuration, see the guide to [running tests unattended]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}).

## Exit Codes

TextTest will return an exit code of 0 if all tests succeed or have [known bugs]({{ site.baseurl }}{% link _reference/automatic_failure_interpretation.md %}). If any tests fail (have differences) it will return an exit code of 1. If any tests have [performance or memory differences]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}), but none have "failed properly", then it will return an exit code of 2.

These codes will be interpreted directly by CI servers, and you can also easily write a wrapper script to take appropriate actions.

## <a id="batch_timelimit"></a><a id="batch_filter_file"></a><a id="batch_use_version_filtering"></a><a id="batch_version"></a><a id="batch_extra_version"></a><a id="-bx"></a>Configuring what tests are run by batch mode sessions

The config file entry "batch_timelimit", if present, will run only tests which are expected to take up to that amount of time (in minutes). This is of course only useful if [performance testing is enabled for CPU time]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}).

More generically, you can use the "batch_filter_file" entry to identify [filter files]({{ site.baseurl }}{% link _reference/test_selection.md %}#-f) to be associated with a particular batch run. These can either contain a list of tests or search criteria to apply and can be edited using the static GUI. In this context it can be useful to note that such filter files can contain application and version-specific suffices in case similar criteria imply different tests for different applications: this allows the same entry for batch_filter_file to indicate different tests for different applications and versions.

If certain versions should be run automatically as part of a batch mode run without needing to explicitly specify them on the command line, the entry "batch_extra_version" can be used for this purpose. This is a more specialised version of [the "extra_version" setting]({{ site.baseurl }}{% link _reference/versions.md %}#extra_version).

If you wish to select the tests that will be run by a batch run without actually running it, e.g. to load them into the GUI or to run them not in batch mode, you can use the command line option "-bx `<batch session name>`" to achieve this. This has the effect of looking up and applying the settings configured for "batch_timelimit", "batch_extra_version" and "batch_filter_file".

If the entry "batch_use_version_filtering" is set to "true", all versions are assumed to be disabled unless explicitly enabled by being included in the "batch_version" list setting. The point of this is in the presence of multiple test applications and multiple releases of the system: a single run of TextTest can be started with a particular version identifier and each application can decide in its config file if it wants to run tests for that version of the system. This is generally easier than trying to set up separate nightjob runs for each application.

Both of these things act in concert with any [test selection filters]({{ site.baseurl }}{% link _reference/test_selection.md %}#-t) selected on the command line or from the static GUI. As described there, only tests which satisfy **all** filters present will be selected.

## <a id="-zen"></a>The console output and how to make it colourful

None of the reports described are enabled by default, so it's possible to just use batch mode runs and monitor their console output. This is particularly useful in continuous testing environments such as [ZenTest](https://zenspider.com/projects/zentest.html). However, with everything being black and white it can be hard to notice when tests succeed and fail. You can therefore provide the "-zen" option on the command line which will produce green and red console output when appropriate. This works on both POSIX and Windows, albeit in totally different ways internally.

## Example config file

    [batch_recipients]
    default:carmen.test_newsgroup
    local:$USER
    
    [batch_version]
    default:12
    default:11
    default:linux
    wkendjob:sparc
    wkendjob:powerpc
    
    [batch_use_collection]
    default:true
    local:false
    
    [batch_timelimit]
    nightjob:180
    
    [batch_result_repository]
    default:/some/central/directory
    
    [historical_report_location]
    default:/our/documents/html/testreports

This config file configures TextTest so that:

- "-b local" will send email to the sender directly
- "-b nightjob" will run all tests that take up to 180 minutes (3 hours). It will only accept the version identifiers "11", "12" and "linux" (if we also set "batch_use_version_filtering" to true, which we didn't here...) It will write its results to an intermediate collection file, where they can be collected later.
- "-b wkendjob" will run all the tests that there are. It will also accept the version identifiers "sparc" and "powerpc" (evidently we want to test on more flavours of UNIX at the weekends!). It will use collection in a similar way to the "nightjob" session.
- All of these will write their results under the location /some/central/directory, provided no previous results have been calculated that day. When the collection is run, the files from the 'nightjob' or 'wkendjob' sessions will be amalgamated and mailed to the carmen.test_newsgroup mail address. The website at /our/documents/html/testreports will also be regenerated from scratch from the repository described above.
