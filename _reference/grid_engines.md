---
layout: reference
title: "Running tests in parallel on a grid: the \"queuesystem\" configuration"
---

# Running tests in parallel on a grid: the "queuesystem" configuration

When you have more than one machine at your disposal for testing purposes, it is very beneficial to be able to utilise all of them from the same test run. This greatly speeds up testing, naturally, and means far more tests (or longer tests) can be run even with somebody waiting on the results. For running tests in parallel on a single machine, see [run tests sequentially or in parallel]({{ site.baseurl }}{% link _how_to_guides/run_tests_sequentially.md %}). For running tests on another machine without a grid engine, see [running tests on a remote machine]({{ site.baseurl }}{% link _reference/running_tests_remotely.md %}).

## Multiple machines - Grid Engines and Virtual Private Clouds

There are two basic setups here. The "Grid Engine" setup presumes access to testing resources within your network, a shared file system on that network using something like NFS, and "Grid Engine" software installed and configured on it. The "cloud" setup presumes an account with a cloud provider (eg AWS), and also a Virtual Private Cloud setup, so that the instances in the cloud can see your network also and can hence push results there when needed.

For more about the cloud setup, see [Using a (Virtual Private) Cloud]({{ site.baseurl }}{% link _reference/ec2_cloud.md %}).

## <a id="queue_system_module"></a>Using a Grid Engine

Several implementations of this are provided, though some are a little old and we are not sure which ones still work. It is fairly straightforward to implement new ones if needed.

You choose a grid engine by setting the config file entry "queue_system_module" to "SGE", "LSF", "condor" or "nomad".

* **Nomad** was recently added and has no TextTest documentation beyond the source code.
* **"SGE"** is for the original free open source grid engine "Sun Grid Engine", but it is probably obsolete at this point. It could be used as inspiration for integrating one of its descendants.
* **[LSF](https://www.ibm.com/products/spectrum-lsf)** from IBM is a commercial grid engine.
* **[HTCondor](https://htcondor.org/)** note the TextTest support is experimental.

Acquiring machines and setting up NFS and the grid engine may be quite a large task though, and unless they already exist in your network it's probably a good idea to look into using a cloud instead. This will spread the cost out more, and also make it easier to adjust usage up and down over time.

## <a id="queue_system_min_test_count"></a>General usage patterns

If you are using any of the `queue_system_module` configurations, it will by default submit all tests to the grid engine/cloud. This can be overridden by using the "Use Grid" (or "Use Cloud") radio buttons on the static GUI's running tab.

By default there are just two options, "Always" and "Never". As there is usually a small time penalty for using the grid or the cloud, it can however be useful to configure it to only submit when more than a handful of tests are requested. To do this, you can e.g. set

```
queue_system_min_test_count:3
```

In this case there would be a third radio button option, "If enough tests", which is selected by default. The behaviour is then to run locally if only one or two tests are requested, and from the `queue_system_min_test_count` test onwards, to send them to the grid. The "-l" option on the command line also works here, and can also take a numerical argument, where "-l 0" corresponds to "Always", "-l 1" to "Never" and "-l 2" to "If enough tests".

Internally, TextTest submits *itself* to the grid engine and runs a slave process remotely, which runs the test in question and communicates the result back to the master process via a socket. The master process will also poll the grid engine periodically (every 15 seconds) to find out what is happening to its tests, to be able to e.g. pick up internal grid engine states like suspension and also to be able to report if a job dies without reporting in (for example because of hardware problems or because Python cannot be found remotely, or because you forgot to install TextTest on your cloud instance!)

## Tables for the queuesystem module

As this functionality works with a different configuration module, additional config file entries, running options and support scripts are available, over and above those provided by default:

- [Full list of options when submitting test runs](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=options_queuesystem.html)
- [Full list of possible entries for config files](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=configfile_queuesystem.html)
- [Full list of plugin scripts (for use with -s option)](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=scripts_queuesystem.html)

## <a id="-R"></a><a id="queue_system_resource"></a>Resources

*Resources* are used to specify properties of machines where you wish your job to run. For example, you might want to request a machine running a particular flavour of Linux, or you might want a machine with at least 2GB of memory. Such requests are implemented by resources in the grid engines (see their documentation for how the various grid engines understand resources), and by tags in the cloud. TextTest refers to them internally as resources.

TextTest must choose which resources to request on the command line. The procedure here is to request **all** of the resources as specified below:

1. The value of the option "Request grid resource" on the Running/Advanced tab, if it has been filled in (-R on the command line)
2. The value of the config file setting "queue_system_resource", if it has been set.
3. All resources as generated by the performance_test_resource functionality, if enabled (see below).

The format in all cases is e.g. "os=RHEL6", the resource name followed by "=" followed by the value. Wildcard expansion (modelled on UNIX pathname expansion) is also supported in each case.

## Throughput and capacity

When tests complete, TextTest will keep the remote test process alive and try to reuse it for a test with compatible resource requirements. This bypasses the time needed to submit tests to the queue system and wait for them to be scheduled, and reduces network traffic. This can improve throughput considerably, particularly where a large number of short tests need to be run.

By default, until all tests have been dispatched, TextTest will reuse remote jobs in this way, but will also continually submit new jobs at the same time, until it reaches what it regards as the capacity, given by the config file entry `queue_system_max_capacity`. In a grid engine it's advisable to set this slightly higher than the maximum number of parallel processes you can reasonably expect from your grid. With a cloud it is a way of regulating cost, so that you don't use more instances than you are prepared to pay for. (Often you get diminishing returns from adding more and more instances to your parallel testing).

## <a id="default_queue"></a><a id="-q"></a>Grid Engine Queues

A grid engine will be configured to have a number of *queues*, which will hold jobs (tests in our case) until a CPU becomes available somewhere, and then dispatch them to that machine. These queues also handle job priorities, it is generally possible to set up several queues so that jobs from one will cause jobs from the other to be suspended. In the case of testing, it is often useful to prioritise jobs by how long they are expected to take, so that a one-hour test can be suspended to allow a five-second test to run. To find out more, read the documentation of the grid engine of your choice.

As far as TextTest is concerned, it must decide which queue to submit each test to. The procedure is as follows:

1. If the option "Request grid queue" has been filled in (-q on the command line), that queue will be used.
2. If the config file setting "default_queue" has been set to something other than its default value ("texttest_default"), that queue will be used.
3. If neither, the default queue of the queue system will be used, supposing it has one.

It is often useful to [write a derived configuration](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=writing_a_config_module.html) to modify this logic, for example to introduce some mechanism to select queues based on expected time taken.

## <a id="-keepslave"></a>Cleaning of temporary files

As the queuesystem configuration is often used for very large test suites, it will start to try and clean up temporary files before the GUI is closed. Otherwise closing the GUI can appear to take a very long time.

The default behaviour with a grid engine is to remove all test data and files belonging to successful tests remotely, i.e. as soon as they complete. This can be overridden by providing the "-keepslave" option on the command line, or the equivalent switch from the Running/Advanced tab in the static GUI, in case you want to examine the filtering of a successful test for example.

## <a id="queue_system_max_reruns"></a>Known Bug reruns when running in parallel

The [automatic failure interpretation]({{ site.baseurl }}{% link _reference/automatic_failure_interpretation.md %}) (or "known bugs") feature allows you to trigger reruns of tests when known issues occur. When running with the cloud or the grid, this means that the rerun may be triggered on a different instance somewhere else (which might be useful if the problem was with the instance for example).

There is a parameter to limit this, "queue_system_max_reruns". This prevents excessive amounts of rerunning that might result if this feature was used too much. By default only 100 reruns per test suite will be allowed, irrespective of how many tests are originally run.

## <a id="performance_test_resource"></a><a id="min_time_for_performance_force"></a><a id="-perf"></a>Collecting system resource usage when running in parallel

The queuesystem configuration also provides some improvements in [default configuration's functionality for comparing system resource usage]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}) in tests. This is essentially in the area of the concept of a [performance test machine]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}#performance_test_machine). In the default configuration, tests are run locally, so all we can do is see if our current machine is enabled for performance testing. With a grid engine or a cloud at our disposal, we can actually request a performance machine for particular tests.

The simplest way to do this is to check the "run on performance machines only" box from the static GUI ("-perf" on the command line). That will make sure the grid engine requests that the test only run on such machines.

It is also possible to say that once tests take a certain amount of time they should always be run on performance machines only (it is assumed that the performance of the longest tests is generally the most interesting.) This can be done via the setting "min_time_for_performance_force". The time measures used are those indicated by the setting "default_performance_stem", which if not set defaults to the total CPU time used).

There is also an additional mechanism for specifying the performance machines, which with SGE or the cloud has to be used instead. The config file setting 'performance_test_resource' allows you to identify your performance machines via a *resource* (see above), for example to say "test performance on all c3.2xlarge instances" in the cloud. This is generally easier than writing out a long list of machines.

## <a id="queue_system_environment"></a>Forwarding external environment variables to the slave process

TextTest will make sure the program runs with the environment variables specified in your "environment files", but it does not forward environment variables set externally by default. Sometimes it's useful to be able to set something externally and have TextTest forward it to your grid engine of choice. In that case you can list such variables in "queue_system_environment", and TextTest will transfer whatever value they have in the master process's environment. i.e.

```
queue_system_environment:ENVVAR1
queue_system_environment:ENVVAR2
...
```

etc. This format is independent of which grid engine you are using, and is preferred to using queue_system_submit_args (see below).

## <a id="-xs"></a><a id="queue_system_submit_args"></a><a id="TEXTTEST_SLAVE_CMD"></a><a id="TEXTTEST_QS_POLL_WAIT"></a><a id="TEXTTEST_QS_POLL_SUBSEQUENT_WAIT"></a><a id="TEXTTEST_QS_POLL_INTERVAL"></a>Additional configuration for the slave process

Enabling self-diagnostics also in the slave process requires using a separate flag "-xs" (alternatively a separate checkbox in the UI). It is no longer automatically inferred when self-diagnostics are requested with "-x". These diagnostics will then be written to subdirectories of the location where the master writes its logs, named after the slave job names.

You can provide additional arguments on the command line to the grid engine submission program by specifying the variable "queue_system_submit_args" in your config file(s). For example:

```
queue_system_submit_args:--flag VALUE
```

You can configure the TextTest program that is run by the slave process via the environment variable "TEXTTEST_SLAVE_CMD", which defaults to the same program as the master TextTest process was started with. This is usually `texttest`. The main use of this is if you need a startup script to find a particular version of Python on the remote machine, for example, or if you want to plug in developer tools like profilers and coverage analysers. It is also used internally in the TextTest HTML reports to provide a correct command-line suggestion for starting TextTest.

You can also configure the amount of time to wait before the polling of the grid engine (described above) starts, via the variable TEXTTEST_QS_POLL_WAIT. By default it waits 5 seconds before starting. The interval between polls is controlled by the variable TEXTTEST_QS_POLL_SUBSEQUENT_WAIT, which defaults to 15 seconds currently. The granularity (how frequently to check for completion and/or exiting while waiting) can be configured by TEXTTEST_QS_POLL_INTERVAL, which defaults to 0.5 seconds. These options are mostly useful when testing and debugging.

## Batch Mode with a grid engine

The queuesystem configuration also provides an improvement to the [batch mode]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}) functionality for unattended runs. This basically involves adding a horizon when all remaining tests are killed off and reported as unfinished. This will be done if it receives the signal SIGUSR2 on UNIX.

Many grid engines can be set up to send this signal at a particular time themselves, which involves submitting the TextTest batch run itself to the grid engine. In LSF, use "bsub -t 8:00" to send SIGUSR2 to the job at 8am the next morning. In SGE, use "qsub -notify", and then call "qdel" for the job at the allotted time: this will also cause the signal to be sent.

## <a id="queue_system_core_file_location"></a>Avoiding race conditions with grid engines on shared file systems

Jobs in queue systems need to have some location as their current working directory, which is also where core files are written if the job receives one of the signals above. To avoid race conditions TextTest will by default use the location "$TEXTTEST_TMP/grid_core_files" for this purpose, which after the first run will always exist.

If you generate TEXTTEST_TMP automatically, e.g. under a Maven target directory, you may find this won't work. In that case this can be set to some other global location, using the config setting "queue_system_core_file_location". It is also probably a good idea then to periodically clean this location.

## CPULIMIT, RUNLIMIT, kill notification and configuring SGE

Grid engines usually have mechanisms to send signals to jobs when they exceed a certain time limit. It is possible to configure the queues such that they send SIGXCPU if more than a certain amount of CPU time has been consumed, or SIGUSR1/SIGUSR2 if too much wallclock time is consumed.

TextTest will assume this meaning for these signals and report accordingly. SIGXCPU is always assumed to mean a CPU limit has been reached. SIGUSR2 is interpreted to mean a kill notification in SGE and a maximum wallclock time in LSF, while SIGUSR1 is used the other way round in the two grid engines. You will have to check the source code to find out what happens for the other grid engines.

TextTest will also install signal handlers for these three signals (SIGXCPU, SIGUSR1, SIGUSR2) to the SUT process, such that they will be ignored unless the SUT decides otherwise. This is mostly to prevent unnecessary core files from SIGXCPU and to allow TextTest to receive the signals itself and terminate the SUT when it's ready to.

### SGE specific workaround
To configure SGE to work well with this signal handling, it's useful to set a notify period of about 60 seconds when jobs are killed (TextTest submits all jobs with the -notify flag). By default, SIGUSR1 is also used to be a suspension notification in SGE, which TextTest does not expect or handle. It's therefore important to disable the NOTIFY_SUSP parameter in SGE. Otherwise you are going to get tests spuriously failing with RUNLIMIT whenever they would be suspended.

## <a id="parallel_environment_name"></a><a id="queue_system_processes"></a>Using a grid engine when the system under test needs more than one CPU

Most grid engines have functionality for testing systems which are themselves parallel, setting aside several CPUs for the same test. TextTest integrates with this functionality also. Use the config file setting "queue_system_processes", which says how many CPUs will be needed for each test under that point in the test suite.

The performance machine functionality described above still works here. In this case TextTest will ask the queue system for all machines that have been used, and only if they are all performance machines will performance be compared.

### Specific advice for LSF and SGE
In LSF this basically translates "queue_system_processes" to the "-n" option to "bsub". In SGE, you need to use an SGE parallel environment (read the SGE docs!), this is specified via the config file entry "parallel_environment_name".

## <a id="queue_system_proxy_executable"></a><a id="queue_system_proxy_resource"></a>Configuring a proxy process to run on a different grid engine (e.g. to set up a database)

Sometimes certain hosts are reserved as database hosts, while many more may be used to run tests. In this case it is useful to set up a "proxy" which can perform the database setup and then start the real test process also via the grid. This is done by setting the "queue_system_proxy_executable" setting to point out the script which can perform this setup. The machines where it may run can be identified via resources, using "queue_system_proxy_resource", which works in the same way as "queue_system_resource".

This proxy program will be given the command to use to run the real test via the environment variable "TEXTTEST_SUBMIT_COMMAND_ARGS", which will be in Python list format. It is therefore obviously easiest to write your proxy in Python. The basic plan is to do whatever needs doing, set up the database and then start the test as instructed by TextTest. For example:

```
#!/usr/bin/env python

import os, subprocess

# Do whatever we need to do, setup database etc.
...

commandArgs = eval(os.getenv("TEXTTEST_SUBMIT_COMMAND_ARGS"))
subprocess.call(commandArgs)
```
