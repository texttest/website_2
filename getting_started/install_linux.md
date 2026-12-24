---
layout: reference
title: Install on Linux
---

# Install TextTest Development Tools on Linux

Most Linux distributions come with Python pre-installed. Since TextTest 4.0 a recent version of Python 3 is needed (currently >=3.9). TextTest can be installed by fetching it using the included pip installer, via `pip install texttest`, either into the default Python or into a "virtualenv" if you'd prefer to keep it isolated.

As well as the "texttest" script that pip installs, TextTest can be started with `python -m texttestlib`. This is mostly useful on Windows if you install with pip rather than with the [Windows installer]({{ site.baseurl }}{% link getting_started/install_windows.md %}).

In order to use the TextTest GUI it is also necessary to install PyGI/PyGObject, the successor to PyGTK which TextTest 4.0 now uses. There are some guides [here](https://pygobject.gnome.org/getting_started.html#ubuntu-getting-started) for how to do that on various forms of Linux.

You will need a graphical difference tool and a text editor. Either install these tools or create a [personal config file]({{ site.baseurl }}{% link _how_to_guides/configure_editor.md %}), and set "diff_program" or "view_program" respectively.

For how to tell TextTest where your tests are, see [The Root Directory]({{ site.baseurl }}{% link _reference/test_suites.md %}#TEXTTEST_HOME).

## Source package

The [Sourceforge project page](https://sourceforge.net/projects/texttest/) has a default download for non-Windows platforms that is pretty much a source package. While it's possible to run TextTest from there we believe it will nearly always be more convenient to follow the instructions above instead.

## Things you might want to install...

For viewing test files while they are running, there is a menu option to display a window with live updates of the file. On UNIX this defaults to using `xterm -e tail -f`.
