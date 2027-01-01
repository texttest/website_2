---
layout: reference
title: Using a (Virtual Private) Cloud
---

# Using a (Virtual Private) Cloud

For an overview, and the settings shared with grid engines, see [the "queuesystem" configuration]({{ site.baseurl }}{% link _reference/grid_engines.md %}). If you don't have a grid engine on your local network, you might like to run tests in parallel in the cloud instead. We did some work on this in around 2012-2015 and had a setup working with [Amazon's EC2 cloud](https://aws.amazon.com/ec2/). Since then nobody has used it and the documentation below is very out of date. We include it as inspiration in case anyone wants to resurrect this feature.

Enable the legacy support for [Amazon's EC2 cloud](https://aws.amazon.com/ec2/) by setting "queue_system_module" to "ec2cloud". It relies on the Python library [boto](http://boto.cloudhackers.com/en/latest/), which is now obsolete.

The "ec2cloud" configuration expects you to have set up the instances you wish to use outside of TextTest. These instances should have TextTest installed on them, and obviously any packages that your system under test will require. Also, TextTest does not maintain any mapping of paths between your system and the EC2 instances, it assumes they will always be the same. Therefore you'll need to make sure that everywhere you use on your system, equivalent locations are writeable by the "ec2-user" user on your instances. It's probably best to have some kind of "instance launching" script that can ensure this.

TextTest will start any instances that are stopped, if necessary, but it will not stop them again when it is finished. The original reason was that EC2 charges every time an instance is stopped and started, and test usage often entails running tests several times in a row. The charging model may well be different today. It's therefore fairly essential to configure up cost monitoring and alarms for each of your instances, and stop them when needed.

TextTest currently assumes all your EC2 instances are in the default region, and that your AWS credentials are available. These can be configured via boto's configuration files. With the 'boto' library that meant either in ~/.boto or in /etc/boto.cfg. For example:

```
[Credentials]
aws_access_key_id = ABCSDSBFDFDBFDFBF
aws_secret_access_key = sdgsdDda87/sdgsd76r7sdgdJSAH/SGSDjds7

[Boto]
ec2_region_name = eu-west-1
cloudwatch_region_endpoint = monitoring.eu-west-1.amazonaws.com
ec2_region_endpoint = ec2.eu-west-1.amazonaws.com
cloudwatch_region_name = eu-west-1
```

TextTest will make use of the ["remote_shell_program"]({{ site.baseurl }}{% link _reference/running_tests_remotely.md %}#remote_shell_program) setting (default "ssh") to log in to the EC2 instances. This obviously needs to be possible without typing in a password every time: it is suggested that you make use of an ssh-agent. To test if TextTest will be able to work correctly, set up your ssh-agent and then log in with

```
my_machine$ ssh -A ec2-user@<ip>
ec2-user@<ip>$ ssh my_machine
```

i.e. it must be possible to log in and to then log in in reverse, each time without a password of course.

It will also make use of the ["remote_copy_program"]({{ site.baseurl }}{% link _reference/running_tests_remotely.md %}#remote_copy_program) setting (default "rsync") in order to synchronise files back and forth between the master machine and the EC2 instance. Where possible, test runs will push their own results back to the master rather than waiting for the master to pull them.

By default, TextTest will make use of any instances it can find in the default region. You will usually need to restrict this somehow. This is done by adding appropriate EC2 tags to the instances, which are then requested via "[queue_system_resource]({{ site.baseurl }}{% link _reference/grid_engines.md %}#queue_system_resource)".

Here is a sample screenshot (taken with an older version of TextTest), running TextTest's 1600 acceptance tests in the cloud, which normally takes about 90 seconds using 48 CPUs:

![TextTest dynamic GUI](/assets/images/screenshots/texttest_running_in_cloud.png#texttest_screenshot)

Some tests have finished and gone green, but others are still running and hence yellow. TextTest reports their state in the cloud ("RUN") followed by the cloud instance each is running on in brackets.

## Cleaning of temporary files

When using the cloud, test results will be pushed to the master process as soon as they are available, and will then be deleted on the EC2 instance. Succeeded tests will by default not be transferred at all. The only way to override this is to use the -keeptmp flag.
