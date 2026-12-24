---
layout: how_to_guide
title: Setting up multiple runs of the System Under Test in a single test case
---

# Setting up multiple runs of the System Under Test in a single test case {#extra_test_process_postfix}

Ordinarily, a test case will run your "system under test" program (defined by the "[executable]({{ site.baseurl }}{% link _reference/test_suites.md %}#executable)" setting in the config file) once. Sometimes it is useful to run it twice. If it writes to a database, for example, you might want to start it a second time to verify using the system that the database write has worked correctly. (As an alternative to creating a textual dump of the database).

This can be done using the config setting "extra_test_process_postfix". This setting is a list of postfixes which should be interpreted as instructions to run the system additional times, if files with them exist. For example, I could write

    extra_test_process_postfix:_db_check

in my config file, and then in any tests I wished, I could create a file named "`options_db_check.<app>`", which would instruct TextTest to run it once using the options in the file named "`options.<app>`" and once using these options and also the ones in `options_db_check.<app>`. If they should be run the same way, the new file may of course be empty. For more about options files, see [using options files]({{ site.baseurl }}{% link _reference/test_suites.md %}#using-options-files-to-set-command-line-options).

For GUI testing, a similar thing can be done with the "usecase" files, except that in this case, an additional switch will also appear in the "Record" dialog, allowing you to request multiple runs of the system when recording.
