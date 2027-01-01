---
layout: reference
title: Killing Tests automatically
---

# <a id="kill_timeout"></a>Killing Tests automatically

It is always hard to tell whether a test is just about to finish or whether there is a neverending loop in the code preventing it from doing so. In order to fix such cases one may specify a "kill_timeout" (in seconds) in the configuration file, in order to kill such test instances after a specified time. Please note that it is wall clock time not CPU usage which is measured here.

One further use case for this option are programs which pop up some "send bug report" window on crashing (this is often the case with executables on Windows) and do not exit until the window has been clicked away. With a "kill_timeout" at least the tests can continue although you still may have to click away the window manually. This option applies to the interactive modes as well but it is most useful in [batch mode]({{ site.baseurl }}{% link _reference/batch_mode.md %}).

## <a id="kill_command"></a>Configuring how TextTest terminates test processes

By default, TextTest will attempt to kill the entire process tree (that is a process and all processes started by it). On POSIX platforms this will find all the processes and ask them to terminate using SIGTERM, waits 5 seconds, and if it's still running after that, kills it with SIGKILL. On Windows it does something similar, asking the processes to terminate first, and after 5 seconds it will call a Windows system tool called "taskkill" which allows to kill a complete tree.

On Windows, an example which makes the tree kill on Windows XP less aggressive, would be to include a configuration setting like this:

    kill_command:taskkill /T /PID

which leaves out the /F meaning "force" from the default call but still has the /T for tree killing.
