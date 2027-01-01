---
layout: reference
title: Keeping tests in sync with the system they test using Checkouts
---

# <a id="TEXTTEST_CHECKOUT"></a>Keeping tests in sync with the system they test using Checkouts

Your suite of TextTest test cases can amount to a substantial structure which must be kept in sync with the system they are testing. Naturally you will use a [version control system like Git]({{ site.baseurl }}{% link _reference/version_control.md %}) to track the history of the test files and directories. For systems where the production code is kept in more than one repository, the test suite is usually kept in its own repository separately from it. This can make it more challenging to keep the tests in sync with the code they are testing. The rest of this section explains the "Checkout" mechanism which helps with this. If you are keeping your tests in the same repository as the code they test, then you will not need this.

In TextTest, you can specify the path to the system under test (SUT) as a relative path. You can then have more than one version of it installed locally, and select which one to run tests against using the 'Checkout' setting. When you run tests, TextTest will export the environment variable `TEXTTEST_CHECKOUT`. Any setting in the [config]({{ site.baseurl }}{% link _reference/file_formats.md %}) or [environment]({{ site.baseurl }}{% link _reference/file_formats.md %}#environment) files can be made to depend on this variable: you can insert it as you would with other environment variables.

A very common usage is to specify the compulsory [`executable`]({{ site.baseurl }}{% link _reference/test_suites.md %}#executable) setting in the config file relative to `TEXTTEST_CHECKOUT`. It can also help if you have different developers who all want to test against a centrally installed SUT.

Note: a _checkout_ is different from a [version]({{ site.baseurl }}{% link _reference/versions.md %}) in that all checkouts are expected to produce the same results.

## <a id="checkout_location"></a><a id="default_checkout"></a><a id="TEXTTEST_CHECKOUT_NAME"></a>Configuring the TEXTTEST_CHECKOUT to use

A default value for `TEXTTEST_CHECKOUT` is provided via the config file, but it can also be configured per run (see next section). Checkouts are identified by short checkout names, and/or by the full path which they correspond to.

There are two entries in the config file, `checkout_location` and `default_checkout`. `default_checkout` identifies what the short name of the checkout is by default. `checkout_location` is a [dictionary entry]({{ site.baseurl }}{% link _reference/file_formats.md %}#dictionary-entries-in-config-files) mapping these short names to one or more full paths. For example:

    executable:${TEXTTEST_CHECKOUT}/my_app.py
    default_checkout:my_app
    
    [checkout_location]
    my_app:${HOME}/workspace/my_app
    nightly:${HOME}/builds/nightly/my_app
    [end]

If you want to easily switch between several different variants depending on how different users have named the directories in their space, in the example below one developer keeps their code in `${HOME}/workspace` and another in `${HOME}/code`. The short name 'my_app' isn't explicitly listed under `checkout_location`, so it looks for entries named 'default'. This means `TEXTTEST_CHECKOUT` will be set to the first existing path found for 'default', and would work for both developers. The short name 'my_app' will be used as `$TEXTTEST_CHECKOUT_NAME`.

    executable:${TEXTTEST_CHECKOUT}/my_app.py
    default_checkout:my_app
    
    [checkout_location]
    default:${HOME}/workspace/${TEXTTEST_CHECKOUT_NAME}
    default:${HOME}/code/${TEXTTEST_CHECKOUT_NAME}
    nightly:${HOME}/builds/nightly/my_app
    [end]

## <a id="-c"></a>Explicitly choosing a checkout to use for a given run

To change the checkout on the command line, use the `-c` option, or from the [static GUI]({{ site.baseurl }}{% link _reference/static_gui.md %}#running-tests-from-the-static-gui), fill in the "Use checkout" text box under the "Running/Basic" tabs. If the value provided is a relative path, it will be used as the "short name" and combined with the corresponding value of `checkout_location` as described above. If it is an absolute path, it will be used as is and the config file settings ignored.

You can also provide a comma-separated list of checkouts (eg `-c main,feat`), which will run several system instances against the same tests, much as if they were separate versions. If no other settings for the checkout are found, TextTest will use the current working directory, as it does with [`TEXTTEST_HOME`]({{ site.baseurl }}{% link _reference/test_suites.md %}#TEXTTEST_HOME).

For more about version-controlling your tests, see [version control integration]({{ site.baseurl }}{% link _reference/version_control.md %}).
