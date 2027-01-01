---
layout: reference
title: Files written by the System Under Test
---

# Files written by the System Under Test
Monitoring files that are created, edited and deleted by the system under test. For a short introduction, see [use additional files as part of approved baseline]({{ site.baseurl }}{% link _how_to_guides/gather_output_files.md %}).

## Introduction

By default, the standard output of the system under test will be collected to a file called `stdout.<app>` and the standard error will be collected to a file called `stderr.<app>` (or `output.<app>` and `errors.<app>` with the classic naming scheme: see the [guide to files and directories]({{ site.baseurl }}{% link _reference/test_suites.md %}#log_file)). Any other files that might be written by the system under test will be ignored. However, it is possible to tell TextTest to "collate" other files and compare them in a similar way to how it compares standard output and standard error, or simply note which files are created or modified.

## <a id="catalogue_process_string"></a>Generating a catalogue of file/process changes {#create_catalogues}

If a system under test creates and removes a great many files in a directory structure (TextTest itself is one example!), collecting and comparing every single file might be overkill. Instead, you have the possibility to create a catalogue file, which will essentially compare which files (under the test's [temporary sandbox directory]({{ site.baseurl }}{% link _reference/sandbox.md %})) are present before and after the test has run, and which files and directories that were present before have been edited during the test run. Edits are detected by modification time unless "[detect_file_changes_by_checksum](#detect_file_changes_by_checksum)" is set.

It will then report what has been created, what has been removed and what has been edited. This is done by setting the config file entry "create_catalogues" to true. It will generate result files called **`catalogue.<app>`**. If no differences are found, this is noted briefly at the top of the file.

Note that this feature can be used to aid [test data isolation]({{ site.baseurl }}{% link _reference/sandbox.md %}#partial_copy_test_path) also.

In addition, you can request that the catalogue functionality checks for processes that were created (leaked!) by the test. If such processes are found to exist, they will be reported to the catalogue file and automatically terminated by TextTest. This is done by getting the SUT to log when it creates a process in a predictable way. The text identifying the process created should be provided in the "catalogue_process_string" config file entry. TextTest will then search the result file indicated by "log_file" for lines starting with this string, and assume the process ID is at the end of the line, after " : ". For example "Process ID : 1234". If the process is found to be running, it will be reported to the catalogue file and terminated.

## Telling TextTest to collect additional files {#collate_file}

This can be done by specifying the config file entry "collate_file". This entry is a dictionary of lists: on the left hand side you make up a name which TextTest will use to identify the file, and on the right-hand side you tell it how to find the file. For example

    [collate_file]
    edited_file:file.txt
    file_from_subdir:subdir/*.dump

This will cause TextTest to look for "file.txt" in your [sandbox directory]({{ site.baseurl }}{% link _reference/sandbox.md %}) and if it is found and has been edited by the test, copy it to `edited_file.<app>` and use it as part of the test baseline in future. It will also look for any file matching the UNIX path expansion `subdir/*.dump` (again relative to the sandbox) and copy it to `file_from_subdir.<app>` in a similar way.

The paths identified on the right hand side here should in principle never be absolute paths : they should be relative, implicitly to the sandbox directory. This is because your tests will otherwise have global side effects - making them harder to understand and more prone to occasional failure, particularly if run more than once simultaneously.

Note that this ordering can seem counter-intuitive, in effect you are asking TextTest to copy the text file on the right to the location identified on the left. You might expect the source to be named before the target, but many different config dictionary entries use these TextTest names for result files as keys so this one works the same for consistency.

Note also that TextTest will only collate files that were created or modified by the test run. Unchanged files will not be picked up even if they match a source pattern.

<a id="detect_file_changes_by_checksum"></a>By default TextTest decides whether a pre-existing file has been modified by comparing its modification time before and after the test run. Some programs change a file's contents while keeping its old modification time (copying a file with the win32 CopyFile API does this, for example), so such edits go unnoticed. If your system under test does this, set the config file entry "detect_file_changes_by_checksum" to true. TextTest will then calculate a checksum (SHA256) of each file's contents before and after the run and treat the file as edited if the checksum has changed. This applies both to deciding what to collate and to the [catalogue](#create_catalogues) described above. Note that this means reading every relevant file in full before and after each test, which may take noticeable time if there are many large files.

    detect_file_changes_by_checksum:true

As in the example, standard UNIX file pattern matching (globbing) may be used in the path to the source file. This simply means that the exact name of the file that will be produced may vary, but whatever file matches the pattern will be copied and given the same name each time by TextTest. If multiple files are found by this method, the first one alphabetically will be used : this will now generate a warning, to allow you to identify the desired file more carefully, collate all the files at once, or combine them via a script. See below for details of how to do these things.

It's also possible to provide multiple patterns or names to look in for this situation, where the names of the produced files vary in such a way that writing a pattern isn't possible. The [standard syntax]({{ site.baseurl }}{% link _reference/file_formats.md %}) for a config file list is used.

## <a id="discard_file_text"></a>Discarding files that have been collected {#discard_file}

If comparison of a collected file is not desired for any reason, it can be added to the config file list entry "discard_file". The most common usage of this is to disable the collection of standard output and/or standard error, for example

    discard_file:stdout
    discard_file:stderr

(NOTE: you will need to write "output" and "errors" instead of "stdout" and "stderr" if your test suite is using the classic naming scheme).

It can also be used to discard files that were produced by "collate_file".

<a id="discard_file_if_empty"></a>Sometimes a file is only interesting when it has something in it. A typical example is standard error, which is usually empty but should be compared when the program writes something there. For this, use the config file list entry "discard_file_if_empty":

    discard_file_if_empty:stderr

The file is then discarded if it has zero size or contains only whitespace, but kept and compared as normal if it contains any other text. Files that cannot be read as text (for example binary files) are never treated as empty, so they are kept. The same applies to files produced by "collate_file".

It's also possible to conditionally discard files based on the text in them. This is useful for example if a file contains an intermittent exception which has been determined to be unimportant. Here you can use "discard_file_text", as follows:

    [discard_file_text]
    exception_file:some intermittent exception text

This means that if the collated file "exception_file" contains the text "some intermittent exception text", the entire file will be discarded and not included in the comparison. This is different from filtering it with "[scrubbers]({{ site.baseurl }}{% link _reference/scrubbing.md %})", where you can only discard line-wise and can never remove the file entirely (though you can reduce it to an empty file by removing everything).

## Collecting multiple related files at the same time

This can be done by using asterisks (`*`) in the TextTest name (or "target pattern"). No other types of UNIX-style file pattern matching are allowed here. All files written by the test that match the "source pattern" will be collated. E.g. suppose we have the following entry in the config file:

    [collate_file]
    dumped_data*:data*.dump

Suppose also that the latest run produced data1.dump and data2.dump. These files will then both be collated, to `dumped_data1.<app>` and `dumped_data2.<app>` respectively.

This works in general by replacing the asterisks in the target pattern with whatever was matched by the corresponding pattern element in the source pattern. In this case the `*` on the right hand side was matched by "1", so that string replaces the `*` on the left-hand side to form the new name. If patterns appear in both file names and directory names in the source pattern, those from the file names will be used before those in the parent directory names.

Any left-over matches will simply be thrown away. If there are more asterisks on the left hand side than there are patterns on the right-hand-side, any remaining ones will be replaced by the string "WILDCARD", which is intended as a warning that the pattern isn't quite right.

The following is for example a quick way to collate all files and preserve their names:

    [collate_file]
    *:*

Note that any dots in the names will be replaced by underscores, and files in subdirectories will not be collated.

## Running an arbitrary script on the collected files {#collate_script}

If the file you refer to via "collate_file" is not plain-text or needs to be pre-processed before it can easily be compared, you can tell TextTest to run an arbitrary script on the file(s) matched by the pattern provided. This script should take the file names to read as arguments and should write its output to the standard output. You do this by specifying the composite dictionary entry "collate_script", which has the same form as "collate_file" except the value should be the name of the script to run. "collate_script" has no effect unless "collate_file" is also specified for the same file.

For example, to concatenate all the matched files on linux, you could do as follows:

    [collate_file]
    dumped_data:data*.dump

    [collate_script]
    dumped_data:cat

which would result in data1.dump and data2.dump being concatenated into the file `dumped_data.<app>` and compared in the test. To produce a formatted version of an XML file, you might do as follows:

    [collate_file]
    xmlfile:myfile.xml

    [collate_script]
    xmlfile:xmllint --format

There are several ways that TextTest can find the script. Obviously a full absolute path will work. If a relative path is given, TextTest will also look in its own "libexec" directories where its standard collate scripts live : to avoid mixing your scripts with the standard ones you can create a directory "texttest_config_modules/libexec" in your test suite and scripts in there will be found also. The scripts can also just be placed somewhere on your PATH, which will now work on all platforms.

Note also that you can specify several scripts in a list, in which case they will be chained together using a pipe. On Windows, this chaining will however not work with scripts found only via PATH as the Windows shell cannot handle this piping.

Anything written on standard error by the script will appear in a popup window. To avoid unnecessary popups you should either ensure it writes nothing there, or if this is not possible, use the "[suppress_stderr_text]({{ site.baseurl }}{% link _reference/static_gui.md %}#suppress_stderr_text)" setting which allows you to filter out particular messages as normal.

## Binary Files {#binary_file}

Binary files should be identified as such by listing them in the "binary_file" config file entry - this ensures that TextTest will check whether they are identical but no attempt will be made to run a difference tool on them. Also previews of them will not be shown in the TextTest GUI as this will likely not show anything useful. If they differ, it's then up to the user to examine both files using whatever tools they have available to them.

## New Files and Missing Files

If approved results have not already been collected for a particular file produced when a test is run (as they won't be when you've just enabled the mechanism above), the file is reported under "New Files" and should be checked carefully by hand and approved if correct. New files appearing is also sufficient reason to fail a test, so every test should fail the first time unless the expected results are imported externally. The standard output and standard error are also treated this way.

In the same way, if files are not produced that are present and expected in the approved results, these will be reported under "Missing Files" and the test will fail. Approving such a result will cause the missing files to be removed from the approved results.

## The Severity of Differences in particular Files {#failure_severity}

This is controlled by the dictionary entry "failure_severity", and takes the form:

    [failure_severity]
    <texttest_name>:<severity>

`<severity>` here is a number, where 1 is the most severe and increasing the number means decreasing the severity. If the entry is not present, "stdout", "stderr" and "usecase" files will be given severity 1, "performance" and "catalogue" severity 2, while everything else will have severity 99.

The severity has two effects on how TextTest behaves:

1. When multiple files are found to be different, the difference is always reported in the dynamic GUI "details" column as a difference in the most "severe" file found to be different.
2. If a severity 1 file is found to be different, the whole line will turn red, otherwise only the "details" column will turn red.

As an example, the test below has failed in "performance", which is a severity 2 file. If the text on standard output had also been different, the whole line on the left would be red and the details would report "stdout different(+)".

![TextTest dynamic GUI](/assets/images/screenshots/texttest_performance_severity.png#texttest_screenshot)

For more about comparing performance, see [Measuring system resource usage]({{ site.baseurl }}{% link _reference/system_resource_usage.md %}).
