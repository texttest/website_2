---
layout: how_to_guide
title: Approving files for a particular platform
---

# Approving files for different platforms

If your system has different behaviour depending on platform, you can use TextTest's [versions system](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=versions_and_version_control.html) to approve different files on each platform. Make sure your `home_operating_system` is set in the config file. When you run the tests it will automatically look for the approved files for the platform you are running on and check against them. If the tests have been approved on the home operating system, for example Windows, and you run them on Linux, and they fail, you can select "[Approve As...]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#approving-versions)" which will bring up a dialog where you can select the platform you want to approve the files for. It uses Python's platform names, so Windows is 'nt' and Linux and macOS are 'posix'. For more about these names and the `home_operating_system` setting, see [multiple-OS testing]({{ site.baseurl }}{% link _reference/scrubbing.md %}#home_operating_system).

There is a slight gotcha though, if you want to approve an update to a test with a change that should apply for all platforms, you have to remember to update all the versions of the approved file.
