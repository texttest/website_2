---
layout: how_to_guide
title: Configuring application logging by using log4x-style configuration files as test data
---

# Configuring application logging by using log4x-style configuration files as test data

Many applications write a log as part of normal operation. TextTest can capture these and use them as part of the test baseline approved files. Usually you will want a special logging configuration that is used only for tests, and this guide explains how to set that up. It is a special case of the [test data mechanism]({{ site.baseurl }}{% link _reference/sandbox.md %}#copy_test_path). If you don't know what a logging framework is, see the appendix below.

We start by deciding on a name for our logging configuration files. For this example we will choose "logging". So we need to tell TextTest to treat these files as readonly test data:

    link_test_path:logging

We should then place a file called "logging" in the root test suite of our application, with only those logs enabled that we want turned on for all tests, which is probably not many of them. We can then create test-specific logging files for particular tests, by selecting that test, right-clicking on "Data Files" in the file view, and selecting "Create/Import" from the popup menu. TextTest will then choose a logging file via its [mechanism for finding and prioritising data files]({{ site.baseurl }}{% link _reference/test_suites.md %}#extra_search_directory).

The system under test can then be configured to read a local file called "logging" from the current working directory for its log configuration. In practice though, this is likely to be inconvenient for uses other than testing, so you'll probably want to use an environment variable or Java property to point it out. This is done as follows:

### Example configuration (environment variable)

Assumes the SUT locates the log configuration file via the environment variable $DIAG_INPUT_FILE.

    [test_data_environment]
    logging:DIAG_INPUT_FILE
    [end]

In a similar way you can make sure your "logging" file writes all the logs to the current working directory, and names them with the appropriate suffix that your config file also has. Then you won't need to do anything further. Sometimes this leads to problems if your application changes directory internally, when it can be a good idea to identify the absolute path. The easiest way to do this is via the environment variable [$TEXTTEST_SANDBOX]({{ site.baseurl }}{% link _reference/sandbox.md %}#TEXTTEST_SANDBOX) (or a proxy variable that is set to be the same as it in the tests)

## Appendix - what is a logging framework and why do I care? {#make_logging_configurable}

It is naturally possible to conduct all your logging for TextTest by writing just to standard output. However, there are drawbacks to doing this.

1. It isn't possible to have some log statements present for some tests and absent for others.
2. Where logs cannot be easily disabled, they can slow down the system in production.
3. You are compelled to log at one level only: it isn't possible to separate high-level domain-relevant logs from lower-level debug logs that will only be understood by the developers.

Logging frameworks exist to solve these problems. TextTest aims to handle their configuration smoothly and seamlessly to make it easy to use them in your program when testing it.

We recommend you look at the log4x family of tools, for example [log4j](https://logging.apache.org/log4j/2.x/) (Java) and [log4cpp](https://log4cpp.sourceforge.net/) (C++). Python has its own builtin "logging" module which works in a similar way. However, it should be possible to plug in a wide variety of logging frameworks, provided they support the features that TextTest assumes, as described above.
