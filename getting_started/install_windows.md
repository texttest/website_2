---
layout: reference
title: Install TextTest on Windows
---

# Install TextTest on Windows

Download and run the Windows installer from the [Sourceforge project page](https://sourceforge.net/projects/texttest/).

Since TextTest 4.0 this is an MSI package which installs everything under "Program Files" and does not affect existing Python installations, etc. It adds that directory to your PATH, so "texttest" (the GUI) and "texttestc" (the console version, for batch mode and scripts) can be run from a command prompt, and it adds Start menu shortcuts for TextTest and Meld.

It is packaged with [Meld](https://meldmerge.org/) as the graphical difference tool. However, for backwards compatibility TextTest will use [tkdiff](https://sourceforge.net/projects/tkdiff/), TortoiseMerge (from TortoiseSVN) or TortoiseGitMerge (from TortoiseGit) instead, in that order, if it finds one of them installed under "Program Files".

For editing files it will use "Notepad++" or "WordPad", in that order, if it finds them installed, and otherwise "Notepad". (WordPad is no longer included in recent versions of Windows 11, so in practice this is usually Notepad++ if you have it, and Notepad if not.)

Both of these tools can be configured via the [personal config file]({{ site.baseurl }}{% link _how_to_guides/configure_editor.md %}), by setting "diff_program" or "view_program" respectively.

The installer does not set the environment variable [TEXTTEST_HOME]({{ site.baseurl }}{% link _reference/test_suites.md %}#TEXTTEST_HOME). If you keep all your tests centrally in one location for all projects, you should set it to that directory, for example `C:\tests`. You can do this via "Edit environment variables for your account" in the Windows settings, or from a command prompt with `setx TEXTTEST_HOME C:\tests`. Either way, it only takes effect in programs started after you set it. 

If you keep your tests in separate projects in different locations, you can leave TEXTTEST_HOME unset and either start TextTest from the folder where the tests are kept, or use the `-d` command-line setting.

## Things you might want to install...

For viewing test files while they are running, there is a menu option to display a window with live updates of the file. On UNIX this defaults to using `xterm -e tail -f`. On Windows there is a nice equivalent called baretail which is TextTest's default. You can download it from [Bare Metal Software's site](http://www.baremetalsoft.com/baretail/index.php). Like everything else you should add it to your PATH. Naturally, there is no compulsion to use this functionality so this download is optional. Selecting it on Windows will just produce an error dialog if "baretail" can't be found.
