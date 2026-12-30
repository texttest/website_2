---
layout: how_to_guide
title: Run tests sequentially or in parallel
---

# Run tests sequentially instead of in parallel

By default TextTest runs your tests in parallel. Sometimes that's not what you want. 


## Solution 1: select "run sequentially" in the GUI
In the static GUI there is a checkbox under the "running" tab where you can select "run tests sequentially". This will apply to all test runs triggered while this checkbox is enabled.

## Solution 2: global configuration
If you want it to always run sequentially, add this line to your config file:

	config_module:default

The documentation for this config entry is [here](https://texttest.sourceforge.net/index.php@page=documentation_4_5&n=writing_a_config_module.html#config_module).

## <a id="-l"></a><a id="queue_system_max_capacity"></a>On a single machine - making use of multiple cores

If you run TextTest on a multicore machine, it will run as many tests in parallel as you have cores on the machine. In terms of the configuration this means that the "queuesystem" configuration module is automatically enabled. You can also run tests sequentially, using the "Run tests sequentially" checkbox on the static GUI's running tab, or the "-l" flag on the command line.

To steer how many tests will be run simultaneously, you can set "queue_system_max_capacity" in your config file also. As soon as each test finishes, the test will go green or red, and results will be presented. Unlike when you set config_module:default, the tests will not naturally finish in order.

For more about running tests on several machines, see [the "queuesystem" configuration]({{ site.baseurl }}{% link _reference/grid_engines.md %}).
