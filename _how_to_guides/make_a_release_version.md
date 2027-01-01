---
layout: how_to_guide
title: Make a release version
---

# Make a release version

When you make a release of your product, the usual practice is to tag all the related files in [version control]({{ site.baseurl }}{% link _reference/version_control.md %}), including the test cases. Sometimes you'd prefer to have the tests for the released version available at the same time as the most recent version. It can help you answer questions like "how is the current behaviour compared with the version we released to xxx customer". You can see differences and manage approved files relating to features only available in one of the versions. It's also useful if you are storing the tests in a different repository from the production code.

## Storing a version

When you are testing against a new version and you don't want to lose the approved results that refer to the previous approved version, in the [dynamic GUI]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}) you can select all the relevant test cases and then "[Approve As...]({{ site.baseurl }}{% link _reference/dynamic_gui.md %}#approving-versions)". This dialog gives you the option to name a version for the old approved files, and store that. It will create new files named `<stem>.<app>.<version>` which will be stored in the test hierarchy alongside the current files. Avoid version names with dots in, they will be misinterpreted.

## Running tests with a specific version

Once you have created a version, you can run your tests against those approved files by selecting it in the "[Running]({{ site.baseurl }}{% link _reference/static_gui.md %}#running-tests-from-the-static-gui)" tab. For more about versions, see [using TextTest versions]({{ site.baseurl }}{% link _reference/versions.md %}).

## Updating all tests related to a version

If you have backported a feature from the current to a previous version and for some reason need to update the files for a particular version, run the tests for that version, then the Approve button should update the files for that version too. (Provided there already existed version files to update - it won't create new ones).
