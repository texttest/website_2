---
layout: how_to_guide
title: Prevent your system under test from getting slower
---

# Prevent your system under test from getting slower

TextTest has quite a sophisticated setup for measuring many kinds of performance of the system under test. There is full documentation in the reference [System Resource Usage]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}). This guide is for a simple setup to measure CPU time on Unix.

In your config file add these lines, and TextTest will measure CPU time for tests run on any machine:

    [performance_test_machine]
    cputime:any

If the CPU time should only be measured on certain machines, replace 'any' with the name of the performance test machine. You can include several names like this:

    [performance_test_machine]
    cputime:machine_name_here  
    cputime:another_machine_name_here

Running the test on any machine outside the list will still work, but no performance-related information will be generated or compared.

When you run tests on a performance test machine, TextTest will generate a new file in each test case called `performance.<app>` containing the CPU time as measured by the Unix utility `time`. These will form part of the approved baseline. By default, only the user time is collected. You can include the system time also by setting the config file entry "cputime_include_system_time".

    cputime_include_system_time:1

If the CPU time varies by more than 10% from the one in the baseline file, it fails the test with a 'ran faster' or 'ran slower' note. You can change how sensitive it is to changes, for example you can set a tolerance like this in the config file to allow values within 15%:

    performance_variation_%:15

By default, the tests will show "failure" both on performance improvements and degradations. If you prefer only to fail if the performance gets worse, set this:

    performance_ignore_improvements:true

Then you can manually edit the approved CPU time to be the worst time that you would accept and anything faster than that will pass.
