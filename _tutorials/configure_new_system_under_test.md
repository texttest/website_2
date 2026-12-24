---
layout: tutorial
title: Configuring TextTest for a new System Under Test
---

# Configuring TextTest for a new System Under Test

TextTest can be configured to test anything that is an executable program. 

## File layout

Often you want to store the tests in the same repository as the sourcecode, in a separate folder. The layout should look something like this:

<pre>
my_project/
├─ bin/
│  ├─ my_app.exe
├─ src/
│  ├─ my_app.c
├─ test/
│  ├─ config.myapp
│  ├─ start_texttest.bat
│  ├─ start_texttest.sh
│  ├─ testsuite.myapp
├─ README.md
</pre>

There is a [starter project for C](https://github.com/texttest/StarterProject.C) which demonstrates this structure. A similar structure would work for any program where you are testing a binary executable. For more about the files in a test suite, see [Understanding TextTest Test Suites]({{ site.baseurl }}{% link _reference/test_suites.md %}). 

Alternatively, you can keep all your tests under a central folder `$TEXTTEST_HOME`, with subfolders for each tested application. This can be a good choice if you are working on a larger system where the source code is split between several repositories. You might have several executables checked by different test suites and the tests are probably best kept in a separate repository rather than being put together with any particular part of the production code.

## Creating an Application

For each executable program to be tested, a 'TextTest application' needs to be created to tell it what to run. To do this for the first time, just run `texttest` in your project's top folder, providing the `--new` option.

A dialog will then come up where you can tell it about your application. You need to pick a full name for use in reports, and also a short file extension which will be used by TextTest for all files relevant to that application. It can be useful to select a subdirectory (if you write a non-existent name it will be created) to aid with organising tests and separating them from other files. Finally, of course, browse your file system and identify the executable program that will be tested. The dialog should look like this just before you OK it:

![TextTest dialog for creating an application](/assets/images/screenshots/createapp.png#texttest_screenshot)

All information about an application and how to test it will be placed in the 'config file' which TextTest has just created for us behind the scenes. For the most part we will need to do further configuration by editing it in a text editor, which can be done from the "Config" tab on the right hand side. In future, you can pick out this application by running `texttest -a <extension>`, where `<extension>` is the one you choose above ("hello" in my case).

## TextTest starter script

It can be convenient to have a script in your project that will start the TextTest GUI with the correct settings. When you want to run or manage your tests, use this script to start TextTest. At present this is not created by the `--new` option mentioned above. We suggest putting it in the same folder as your config file. On Linux and macOS, create a file called `start_texttest.sh` and make it executable with `chmod +x start_texttest.sh`:

    #!/bin/sh
    
    texttest -d . "$@"

On Windows, create a file called `start_texttest.bat`:

    set TEXTTEST_HOME=%~dp0
    cd %TEXTTEST_HOME%
    
    if %ERRORLEVEL% GEQ 1 (
        pause
    ) else (
        texttestc.exe %*
    )

Both scripts tell TextTest to look for tests in this folder, and pass on any other options you give them. Run `start_texttest.sh` from the folder it is in. Check the scripts in to version control together with your tests, so that everyone collaborating on the project can use them.

## Creating a Test

Once you've got this configured, you will be able to write tests. See [hello world tutorial]({{ site.baseurl }}{% link _tutorials/hello_world.md %}), you will be able to begin at the "Starting the TextTest Static GUI" section.

## What next?

One of the most immediate challenges is often that real programs write output that changes from run to run, such as temporary file names, process IDs, times etc. TextTest allows you to define what such statements look like in your program so that it can filter them out, avoiding false failures when only such information changes. To see how to do this, look at [Scrubbing or Filtering output]({{ site.baseurl }}{% link _reference/scrubbing.md %}).

Another challenge is that you may well need to provide test data to your application, which may also be changed by the tests. TextTest creates a specific temporary directory for each test run, and its model is that all needed data files are provided there and the application is configured so that it only writes files there. This directory is known as the [TextTest sandbox]({{ site.baseurl }}{% link _reference/sandbox.md %}). One very common usage of this mechanism is to configure your application's logging for the tests, by providing log4x-style configuration files as test data: this is documented as [a logging configuration example]({{ site.baseurl }}{% link _how_to_guides/configure_logging.md %}).

It's also the case that real programs often read and write files other than standard error and output. You may also want TextTest to keep track of this, and maybe also to compare them in the same way as you do for standard output and error. See the [reference page on collating files]({{ site.baseurl }}{% link _reference/extra_files.md %}) for details.

At this point you should be able to get going with building a test suite for your application.
