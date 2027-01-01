---
layout: reference
title: Version control integration
---

# Version control integration

If you use Git or Mercurial to version-control your tests, you can view log, diff, status and annotation information directly from the TextTest [GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}). An appropriate menu and drop-down menus will just appear, you don't need to do anything to enable it.

Additionally, normal bookkeeping of tests is sensitive to the version control system. So renaming, moving and removing of tests that are in Git or Mercurial will also do so in the appropriate version control system. It is also possible to add tests or individual files to version control from the appropriate menu: this is a separate action to actually adding the test. All new or copied tests will not be added to version control automatically.

For running tests against different copies of the system under test, see [using checkouts]({{ site.baseurl }}{% link _reference/checkouts.md %}). For storing different results for different releases or variants of it, see [versions of tested applications]({{ site.baseurl }}{% link _reference/versions.md %}).
