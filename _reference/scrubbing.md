---
layout: reference
title: Scrubbing or Filtering output
---

# Scrubbing or Filtering output
If your program produces output that changes every test run, you will want to remove it before comparing output against the approved version, otherwise your test will fail all the time. Typically this means removing process ids, timestamps or temporary directory names.

There is already a [How-to guide]({{ site.baseurl }}{% link _how_to_guides/filter_varying_output.md  %}) which explains how to handle timestamps and process ids. This reference lists all alternatives.

## Quick start guide
At the end of your config file add a section like this:

    [scrubbers]
    stdout:^\d{4}-\d{2}-\d{2} \d{2}:\d{2}:\d{2},\d{3}{REPLACE timestamp}
    stdout:(process_id)=\d+{REPLACE \1=1234}
    stderr:{INTERNAL writedir}

TextTest uses the [Python regular expression syntax](https://docs.python.org/3/library/re.html#regular-expression-syntax). Replace 'stdout' and 'stderr' with the file alias for the relevant file you want to filter. Note: some documentation refers to `run_dependent_text` instead of `scrubbers`. Both work.

## Filtering out or Scrubbing Run-dependent Text {#run_dependent_text}

This is controlled primarily by the config file dictionary entry `scrubbers` or `run_dependent_text`, whose keys corresponding to the TextTest name of the file : i.e. the stem of the file name. This could be "stdout" or "stderr" for the standard output and error of the application (alternatively "errors" and "output" if you are using the classic naming scheme), or it could be the name of a [collated file]({{ site.baseurl }}{% link _reference/extra_files.md %}) (See also the [file format documentation]({{ site.baseurl }}{% link _reference/file_formats.md %}) for more details of this). The values are lists of strings or regular expressions to search for. For example:

    [scrubbers]
    stdout:Process ID
    stdout:[0-9][0-9]:[0-9][0-9]
    my_file:Machine name

This will cause all lines that contain the string "Process ID" or match the given regular expression on the second line to be filtered out from the standard output. Likewise, the collated file "my_file" will be stripped of lines containing the string "Machine name".

The patterns provided may contain regular expressions. Any line in the file which matches the expression, or contains the text provided, will be filtered out in its entirety from the comparison.

TextTest tries to judge whether a regular expression is intended or not, and it does this by looking for the presence of any of the characters `^$[]{}\*?|+`. If one is found, it will attempt to compile the regular expression, and failure will result in using the string as a literal string to search for. If none is found the string will be interpreted this way to start with.

Therefore a regular expression containing only "." characters, such as "..." to mean any three characters, will not be recognised by TextTest and will be interpreted as three literal dots.

## Remove the temporary 'sandbox' directory
TextTest runs your program in a temporary directory called the ['sandbox']({{ site.baseurl }}{% link _reference/sandbox.md %}). This changes every time and it's annoying to write a RegEx to filter it. TextTest provides a mechanism to remove it like this:

    {INTERNAL writedir}

For example to scrub this directory when shown in standard error:

    [scrubbers]
    stderr:{INTERNAL writedir}

It does not currently work if your temporary path (i.e. $HOME/.texttest/tmp if you haven't overridden it) contains spaces, with the single exception of "Documents and Settings" because this is commonly used on Windows. If you get trouble, set $TEXTTEST_TMP to a path that doesn't contain spaces.

## Scrubbing when you encounter a pattern
If you have a RegEx matching a particular part of your output, you can control how much text is then scrubbed.

### Replace the matching text with some fixed text
Replace the matching text with a fixed text

    <pattern>{REPLACE <text>}

For example replacing a process id i stdout:

    [scrubbers]
    stdout:(process_id)=\d+{REPLACE \1=<process id>}

A line like this:

    AcmeDB Started! process_id=1234

Would be scrubbed to look like this:

    AcmeDB Started! process_id=<process id>

This can be combined with {WORD...} which will replace just the indicated word rather than the text matched. If `<pattern>` is a regular expression, it can include groups (indicated by parentheses) which can then be referred to in the REPLACE text as \1, \2 etc.

### Remove one or more lines
On encountering a match with `<pattern>`, the default is to remove the single line containing the pattern. You can also specify it to remove `<number_of_lines>` using {LINES n}. The count includes the line matched, so {LINES 1} has no effect.

    [scrubbers]
    stdout:Database Started with attributes{LINES 3}

Output like this:

    Some log statement
    Database Started with attributes:
    foo=123
    bar=678
    Some other log statement

Would be scrubbed to look like this:

    Some log statement
    Some other log statement

### `<pattern>{PREVLINES <number_of_lines>}`

On encountering a match with `<pattern>`, remove `<number_of_lines>` lines of text *before* the match. The matched line is also removed. The count does not include the line matched, unlike the {LINES x} matcher above.

### `<pattern>{WORD <word_number>}`

On encountering a match with the pattern, do not remove the whole line but only the word numbered `<word_number>` from the start. Use negative numbers to count from the end of the line: i.e. {WORD -2} will remove the second-to-last word. You can also specify to remove every word after a certain number, for example {WORD 4+} will remove word 4 and the rest of the line after this.

### `<pattern>{MATCH <match_number>}`

On encountering the `<match_number>`th instance of `<pattern>`, remove the line containing the pattern.

### Remove a section between two patterns
You can also specify two patterns marking the beginning and end of a section of lines that should all be removed.
    
    <pattern1>{->}<pattern2>

The directive between curly brackets can be configured as to whether to include the matching lines or not. 

* {->} - scrub all lines between the ones that match the patterns
* {[->]} - as above but additionally scrub the lines that match the patterns
* {[->}  - as the first case, but additionally scrub the first line
* {->]} - as the first case, but additionally scrub the last line

For example:

    [scrubbers]
    stdout:Database Started with attributes{->]}bar=\d+

Output like this:

    Some log statement
    Database Started with attributes:
    foo=123
    bar=678
    Some other log statement

Would be scrubbed to look like this:

    Some log statement
    Database Started with attributes:
    Some other log statement

## Remove a particular line
If it's always a particular line number use this:

    {LINE <line_number>}

For example to scrub the first line in standard output:

    [scrubbers]
    stdout:{LINE 1}

For example:

    [scrubbers]
    stdout:Process ID{WORD 3}
    stdout:[0-9][0-9]:[0-9][0-9]{LINES 3}
    stderr:{LINE 1}
    my_file:Machine name{->}End of Machines Section
    my_file:{INTERNAL writedir}{REPLACE <texttest write dir>}

## Filtering the order of certain lines {#unordered_text}

There is also the config file dictionary entry "unordered_text" which works in a similar way and supports a similar syntax to "scrubbers". In this case the matching text is not removed, but assumed to appear in random order. It is therefore sorted alphabetically and placed in a section of its own at the end of the filtered file, so that the contents are asserted to be as before but the order in which things occur is not important.

## Multiple-OS testing: forcing the filtering to occur {#home_operating_system}

Sometimes you want to create a test suite that will run on multiple operating systems. TextTest's test suite for itself is one such example. The main problem you run into is that different operating systems use different characters for the end of lines, so that an "approved file" from UNIX and a generated file from a test run on Windows will compare as different.

To fix this, set the "home_operating_system" config file entry. This string should be one of the strings Python uses to identify operating systems, i.e. "posix" or "nt" for the platforms supported by TextTest. It defaults to "any" which means don't worry about it.

If the entry is set and different from the running operating system, TextTest will perform the filter operation on all result files even if no filters are defined for them. This makes sure that all files are generated for the target platform and avoids false failures on line endings. See also [approving files for different platforms]({{ site.baseurl }}{% link _how_to_guides/platform_differences.md %}).

## <a id="floating_point_tolerance"></a>Filtering floating point differences {#relative_float_tolerance}

If the output contains floating point values, setting up the tests can be messy because the "exact" values may change depending on compiler, operating system, optimization level, and so on. To cope with this, there is the config file dictionary entry "floating_point_tolerance" and "relative_float_tolerance" which work similar to "scrubbers" and try to filter these changes by detecting floating point data in your input and only report them as a difference if they exceed the tolerance specified, e.g.

    [floating_point_tolerance]
    stdout:0.0101

will report differences only if two floating point values in the standard output differ by more than 0.0101, thus 6.00 will be "equal" to 6.01. The following setting

    [relative_float_tolerance]
    stdout:0.01

will allow for deviations up to 1%, which means 6.00 is still "equal" to 6.01 but 0.51 against 0.52 does not match (which would be tolerated with the absolute tolerance setting). Both filtering mechanisms can be applied on the same file. The former is often useful to cope with rounding errors, the latter to check for deficiencies coming from different floating point precisions.

`floating_point_split`: "Separator to split at when comparing floating point values"

This filtering step is applied after the scrubbers step. Please keep in mind that this filtering might not always work as expected, because it operates based on a textual diff. This means if the numbers you want to be compared are not at the same location in the file this filtering will not work. Furthermore the detection of floating point values is not very elaborate, it supports scientific notation though.

# Run dependent text
Note there is an alias in wide use: 'run_dependent_text' is an alias for 'scrubbers' in the config file.
