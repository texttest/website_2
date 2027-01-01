---
layout: reference
title: Running tests on a remote machine
---

# Running tests on a remote machine

Note - rather more advanced, and parallel, usage can be made of remote machines if you have access to a grid engine. See [the document on running tests in parallel]({{ site.baseurl }}{% link _reference/grid_engines.md %}). This documentation is for the simpler case when you have only one remote machine you want to run tests on.

<a id="-m"></a>On the Running/Basic tab in the [static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}#running-tests-from-the-static-gui), there is an entry "Run on machine". This can be used to divert tests to run on other machines on the network than the local one. This can also be done from the command line via the "-m" option. By default this assumes that the remote machine and the local machine are on a shared file system of some sort.

**Note**: On Windows, this functionality does not currently work "natively": although much of the discussion below applies in theory, the remotely generated script assumes Bourne-shell like syntax.

## <a id="default_machine"></a><a id="remote_shell_program"></a><a id="remote_program_options"></a>Basic set-up

Sometimes your tests may only work correctly on particular machines, and in this case it's useful to set the default machine to one of these so that you don't have to remember to enter it each time. For this there is a config file setting "default_machine".

Tests will be submitted to the machine via "ssh", unless you override the config file setting "remote_shell_program", for example to "plink". TextTest makes every effort to provide default arguments to these programs that are sensible for batch testing: i.e. will fail rather than ask for passwords etc. To this end there is a dictionary config file setting "remote_program_options", which sets such values for typical remote shell programs. You shouldn't need to change this under normal circumstances unless you use a remote shell program we haven't used. Look at [the table of config file values](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=configfile_default.html) to see which arguments will be provided by default.

Note that the [TextTest temporary directory]({{ site.baseurl }}{% link _reference/sandbox.md %}#TEXTTEST_TMP) (default `~/.texttest/tmp`) must be in the same location on both machines if the file system is otherwise shared.

## <a id="remote_copy_program"></a>Running on a different network

There is also support for running tests on systems even where the file system is not shared. This will of course be slower as the system under test and test data will need to be copied to the remote file system at the start, and the test result will need to be copied back again after the test. To enable it, set the config file entry "remote_copy_program" to some program that can copy files to remote systems, for example "rsync". Default arguments for it are also provided via the "remote_program_options" config file entry.

Below is an example showing suitable options in a config file for remote execution on a machine that doesn't share a file system with localhost. It uses ssh to connect, and rsync to share files.

    executable:${TEXTTEST_ROOT}/myapp.py
    interpreter:python3
    filename_convention_scheme:standard
    copy_test_path:data.txt
    
    default_machine:tester@example.com
    remote_shell_program:ssh
    remote_copy_program:rsync
    
    [remote_program_options]
    ssh:-q -o StrictHostKeyChecking=no -o BatchMode=yes -o ConnectTimeout=30 -p 22622
    rsync:-e 'ssh -x -o StrictHostKeyChecking=no -o BatchMode=yes -o ConnectTimeout=30 -p 22622' -av --copy-unsafe-links --delete --exclude=.git/
    [end]

## <a id="view_file_on_remote_machine"></a>Viewing files locally and remotely

The dynamic GUI has a [number of ways]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#view_program) to view the files produced by the tests. With the tests being run remotely on potentially a different file system, it can become an interesting question whether the viewing programs should be started on the remote machine or the local machine. On the one hand the files may not be reachable from the local machine, but on the other hand viewing programs may not be installed on the remote machine.

When [following files]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#follow_program) produced by remotely run tests, TextTest will always run the "follow_program" ("tail" on UNIX or "baretail" on Windows) by default on the remote machine, as this is supposed to respond quickly to changes and it is therefore better if it doesn't have to wait for the file server before responding. Note that it uses 'tail' inside an 'xterm' so the remote machine needs xterm and X forwarding.

When viewing files normally, it will by default run the viewer on the local machine. This can however be configured, for example for files which can only be viewed remotely, using the config file setting "view_file_on_remote_machine", which can be [keyed on file types]({{ site.baseurl }}{% link _reference/file_formats.md %}#composite-dictionary-entries-in-config-files) in a similar way to "view_program" which it configures.

The example below views 'trace' files on the remote machine and everything else locally. The remote machine will need xterm, less, xauth and X11 forwarding allowed in its SSH server.

    executable:${TEXTTEST_ROOT}/prog.py
    interpreter:python3
    filename_convention_scheme:standard
    copy_test_path:data.txt
    
    [view_program]
    default:emacs
    trace:xterm -e less
    [end]
    
    [view_file_on_remote_machine]
    default:0
    trace:1
    [end]
