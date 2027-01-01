---
layout: how_to_guide
title: Pinning down flaky tests
---

# <a id="-cp"></a>Pinning down flaky tests

In order to try and track down a race condition or other indeterminism that makes your test flaky, it can be useful to run multiple copies of it. In the [static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}#running-tests-from-the-static-gui) select the "Times to run" entry on the Running/Basic tab when you launch the tests. On the command line use the `-cp` option, eg `-cp 10` to run 10 copies of the test.

For rerunning tests automatically when they fail with a known bug, see [re-runs to detect and classify flaky tests]({{ site.baseurl }}{% link _how_to_guides/known_bugs.md %}#re-runs-to-detect-and-classify-flaky-tests).
