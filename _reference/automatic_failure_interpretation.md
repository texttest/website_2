---
layout: reference
title: Automatic Failure Interpretation in TextTest
---

# Automatic Failure Interpretation in TextTest

There are situations when it saves a fair bit of time to inform TextTest about what your system is likely to log and what it means. This means that TextTest can find such patterns automatically and instead of just saying "differences in stdout" can provide you a much more succinct description of what went wrong. TextTest can also automatically try to collect information about what happened from the system: for example core files that have been dumped on UNIX. This document aims to give a guide to how TextTest can interpret failures at a higher level than file differences.

For how to tell TextTest about such patterns, see [Known Bugs]({{ site.baseurl }}{% link _how_to_guides/known_bugs.md %}).

## Collecting Core Files (UNIX)

Provided your operating system writes core files to the current working directory, with a name starting 'core', then this will just happen. This is not the default on many Linux systems and macOS, so you may need to configure it. In TextTest, each test is run with a unique temporary directory as the current working directory - known as the [Sandbox]({{ site.baseurl }}{% link _reference/sandbox.md %}). This means that TextTest will pick up any core file written there and try to extract the stack trace from it. If it succeeds, it will report the test as having "CRASHED" and display the stack trace in the "Text Info" window.

TextTest uses an external script "interpretcore" which outputs stack traces given core files. It has been tested on quite a few flavours of UNIX: HPUX-11, powerpc, Sparc Solaris and Linux RHEL3, RHEL4 and seems to be quite portable. This script is plugged in by default via the default value of the ["collate_script"]({{ site.baseurl }}{% link _reference/extra_files.md %}#collate_script) entry on UNIX.

It is provided as standard with TextTest, but can clearly also be used externally to TextTest. It works by using the standard debuggers 'gdb' or 'dbx'. (If neither of these tools is installed then it won't work). If it fails to find the stack trace for any reason the test will still be reported as "CRASHED" but the reason for failure will be given in the "Text Info" window instead.

## <a id="bug_system_location"></a>Extracting information from bug systems (particularly Jira or Trac)

If you have a bug-tracking system with an API of some sort, you can probably get it to talk to TextTest without very much effort. Instead of providing textual descriptions you can then just provide the bug ID from the bug system and TextTest will extract the (current) information for you. It will try to determine whether the bug has been fixed (closed in the bugsystem) and if so it will be reported as "internal error" rather than as "known bug", as it is expected the bug text would not continue to occur if the bug had been closed.

To set this up, you need to give TextTest the URL to your bug system, using the config file entry "bug_system_location". The key should be the name of the bug system, currently one of "trac", "jira", "github" or "azdevops" (azdevops is Azure DevOps).

## <a id="bug_system_username"></a><a id="bug_system_password"></a>Extracting information from Atlassian's Jira

If you use [Jira](https://www.atlassian.com/software/jira) to track your bugs, set the location of your Jira installation as below. Note that it has been found necessary to include the port number (8443 is Jira's default) to make this work in some circumstances. Jira's webservice also requires a login before it will release information, so you need to also provide the settings "bug_system_username" and "bug_system_password" to TextTest in a similar way. A sample config file might therefore look like this:

    [bug_system_location]
    jira:https://jira.example.com:8443

    [bug_system_username]
    jira:texttest

    [bug_system_password]
    jira:the_password
    [end]

These kind of settings are often useful to put in a [site-specific config file](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=personalising_ui.html#-vanilla).

## Extracting information from Trac

If you use [Trac](https://trac.edgewall.org/) to track your bugs, you can do something similar. Simply set the location of your Trac installation as below.

    [bug_system_location]
    trac:http://trac.example.com/demo-0.11

## Extracting information from other bug systems

If you use some other bug tracker with an API, it should be fairly easy to copy the "jira.py" module from the TextTest source (under default/knownbugs) and change it to implement the 'findBugInfo' method as appropriate for your bug system. Put the code in `texttestlib/default/knownbugs` and add a config file entry "bug_system_location" for it.

Provide the name of the module in the bug system field when reporting the bug so it will load this module and extract the relevant information. Naturally it's appreciated if you submit your changes back to the TextTest project on GitHub if you do this.

## Knownbugs file format

The ["Enter Failure Information" dialog]({{ site.baseurl }}{% link _how_to_guides/known_bugs.md %}) will generate a `knownbugs.<app>` file from the information entered into the dialog. When updating tests it can sometimes be useful to just change these files directly rather than using the dialog again. To aid in this, we describe here the knownbugs file format.

The file format is, like the config file, broadly .ini style. Each reported bug gains a section of its own, with an autogenerated title indicating the user that reported the bug and the time it was reported. For example, [the screenshot of the dialog]({{ site.baseurl }}{% link _how_to_guides/known_bugs.md %}) would produce this file:

    [Reported by geoff at 02May14:55:55]
    search_string:after [0-9]* seconds
    search_file:stdout
    full_description:Known problem with delay
    brief_description:Delay bug

Note - use 'output' instead of 'stdout' if you are using the old naming scheme.

The following table details everything that can be done in the "Enter Failure Information" dialog, and the entry in the reported bug section in the knownbugs file that would correspond to it. The order here corresponds to the order of controls in the dialog.

| Failure Information dialog action | Knownbugs file line |
|---|---|
| Enter &lt;text&gt; in "Text or regexp to match" field | `search_string:<text>` |
| Uncheck box "Enable regular expressions" | `use_regexp:0` |
| Check radio button "NOT present" | `trigger_on_absence:1` |
| Check radio button "Exactly as given" | `trigger_on_identical:1` |
| Check radio button "Brief text/details" | `search_file:brief_text` |
| Check radio button "Full difference report" | `search_file:free_text` |
| Select &lt;file_stem&gt; from "File to search in" combo box | `search_file:<file_stem>` |
| Check box "Trigger even if other files differ" | `ignore_other_errors:1` |
| Check box "Trigger even if file to search would otherwise compare as equal" | `trigger_on_success:1` |
| Enter &lt;text&gt; in "Trigger only when run on machines" field | `execution_hosts:<text>` |
| Select &lt;system&gt; from "Extract info from bug_system" combo box | `bug_system:<system>` |
| Enter &lt;id&gt; in "Bug ID" field | `bug_id:<id>` |
| Enter &lt;text&gt; in "Full description" field | `full_description:<text>` |
| Enter &lt;text&gt; in "Few-word summary" field | `brief_description:<text>` |
| Check box "Report as 'internal error' rather than 'known bug'" | `internal_error:1` |
| Choose &lt;number&gt; for "Number of times to try to rerun the test" field | `rerun_count:<number>` |
| Check box "Skip known bug reporting - only use this to trigger reruns" | `rerun_only:1` |
| Check box "If all reruns fail, report as 'known bug' anyway rather than 'internal error'" | `allow_all_reruns_fail:1` |

## Advanced knownbug configuration (requires hand-hacking knownbugs files currently)

There are also a couple of possible entries in knownbugs file sections that don't have an equivalent in the creation dialog yet. If you have several known bugs that might trigger at the same time it can be useful to set priorities between them. The default prioritisation assigns priority 10 to "internal errors", priority 20 to reported bugs in bug systems, and priority 30 to those with only a textual description. (Lower numbers mean higher priority!). To change this, just add e.g. `priority:5` in the relevant section.

You can also write your own trigger in Python to do anything at all. This is often useful for checking exceptional environment conditions that might cause failures, e.g. some server being down. In this case you add `custom_trigger:pythonmodule.pythonFunction` and make sure your "pythonmodule" can be found on PYTHONPATH. The signature of pythonFunction should then be

    def pythonFunction(execHosts, tmpDir):
       ...

where execHosts is a list of all the machines where the test ran (usually one element only) and tmpDir is the location of the TextTest [sandbox]({{ site.baseurl }}{% link _reference/sandbox.md %}), which can be used to check other test files or to write your own temporary files. The bug will be triggered if the function returns True and the other triggers in the bug also apply. The example below shows the 'known bug' entry to use for a function 'server_is_down' in a module 'mymodule' which is available on the PYTHONPATH.

    [Server down]
    search_file:stdout
    custom_trigger:mymodule.server_is_down
    full_description:The server is down
    brief_description:Server down
    ignore_other_errors:1
    search_string:.*
