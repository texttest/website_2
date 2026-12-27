---
layout: how_to_guide
title: Running a subset of tests
---

# Running a subset of tests

If you're actively developing a certain feature it might not be convenient to run the whole test suite. TextTest has good facilities for selecting only the subset of tests you need to exercise the parts you're working on. Then you can run the whole suite only when you're ready, or in a [CI server]({{ site.baseurl }}{% link _how_to_guides/batch_mode.md %}#running-only-some-of-the-tests). This is a common situation with TextTest, since you're usually working with larger scale tests that are generally slower. Unlike with unit tests, you can't afford to wait for all of them all of the time.

For all the ways to select tests, and how to save a selection to use again, see [selecting and filtering tests]({{ site.baseurl }}{% link _reference/test_selection.md %}). 
