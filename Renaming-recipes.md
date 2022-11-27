# Tutorial

This document presents several ways in which F2 may be utilised to perform a
bulk renaming operation.

**Important note for Windows users**: Always use double quotes when passing
arguments to any flag in Command Prompt (CMD). PowerShell users may use single
or double quotes.

## General usage

```bash
f2 FLAGS [OPTIONS] [PATHS TO FILES OR DIRECTORIES]
f2 FIND [REPLACE] [PATHS TO FILES OR DIRECTORIES...]
```

### Things to note

- When using F2, you must provide one of the `-f`, `-u`, `-r`, or `--csv` flags.
  The other flags are optional (see `f2 -h`).

- F2 defaults to searching the current directory by default if no paths are
  specified after the options.

- You may provide one or more paths to files and directories after all the
  options. They can be relative or absolute paths or a combination of the two.

  ```bash
  f2 -f 'a' -r 'b' paths/to/dir paths/to/file.txt
  ```

  If the argument is a directory, F2 will search inside the directory for
  matches. If its a file, F2 will run the find string against the file to see if
  it matches.

- The entire filename (including its extension) is included in the renaming
  operation by default.

- Hidden files are excluded by default.

- F2 runs in dry run mode by default. To execute the renaming operation, you
  must include the `-x` or `--exec` option.

## Basic find and replace

Replace one or more consecutive spaces with a single underscore:

```bash
f2 -f '[ ]{1,}' -r '_'
```

```text
┌────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
| ORIGINAL                                          | RENAMED                                           | STATUS |
| ************************************************************************************************************** |
| Screenshot from 2022-04-12 14:37:35.png           | Screenshot_from_2022-04-12_14:37:35.png           | ok     |
| Screenshot from 2022-04-12 15:58:55.png           | Screenshot_from_2022-04-12_15:58:55.png           | ok     |
| Screenshot from 2022-06-03 11:29:16.png           | Screenshot_from_2022-06-03_11:29:16.png           | ok     |
| Screenshot from 2022-09-26 21:19:15.png           | Screenshot_from_2022-09-26_21:19:15.png           | ok     |
└────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘
```

Arguments to `-f` are treated as [regular expressions]() by default. When you
need to rename files containing regex special characters (such as . + ? ^ { }
and others), you may escape the characters by prefixing them with a backslash:

```bash
f2 -f '\(2021\)' -r '[2022]'
```

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
| ORIGINAL                             | RENAMED                              | STATUS |
| ************************************************************************************ |
| No Pressure (2021) S01.E01.2160p.mp4 | No Pressure [2022] S01.E01.2160p.mp4 | ok     |
| No Pressure (2021) S01.E02.2160p.mp4 | No Pressure [2022] S01.E02.2160p.mp4 | ok     |
| No Pressure (2021) S01.E03.2160p.mp4 | No Pressure [2022] S01.E03.2160p.mp4 | ok     |
└──────────────────────────────────────────────────────────────────────────────────────┘
```

Another option is to apply the `-s` option to treat the search pattern as a
non-regex string, hence no need to escape the characters anymore:

```bash
f2 -f '(2021)' -r '[2022]' -s
```

```text
┌──────────────────────────────────────────────────────────────────────────────────────┐
| ORIGINAL                             | RENAMED                              | STATUS |
| ************************************************************************************ |
| No Pressure (2021) S01.E01.2160p.mp4 | No Pressure [2022] S01.E01.2160p.mp4 | ok     |
| No Pressure (2021) S01.E02.2160p.mp4 | No Pressure [2022] S01.E02.2160p.mp4 | ok     |
| No Pressure (2021) S01.E03.2160p.mp4 | No Pressure [2022] S01.E03.2160p.mp4 | ok     |
└──────────────────────────────────────────────────────────────────────────────────────┘
```

## Limit the number of replacements

F2 replaces all matches in a filename by default. In situations where this
behavior is not desired, you may use the `-l` option as follows:

```bash
f2 -f 'abc' -r '123' -l 1
```

```text
┌────────────────────────────────────────────┐
| ORIGINAL        | RENAMED         | STATUS |
| ****************************************** |
| abc.txt         | 123.txt         | ok     |
| abc_abc.txt     | 123_abc.txt     | ok     |
| abc_abc_abc.txt | 123_abc_abc.txt | ok     |
└────────────────────────────────────────────┘
```

This means that only one match will be replaced in each filename. If you want to
replace two matches, set `-l` to 2, and so on.

Notice that the matches at the beginning of the file are replaced first. This
can be reversed by setting `-l` to a negative integer. For example, here's how
to replace the last two matches:

```bash
f2 -f 'abc' -r '123' -l -2
```

```text
┌────────────────────────────────────────────┐
| ORIGINAL        | RENAMED         | STATUS |
| ****************************************** |
| abc.txt         | 123.txt         | ok     |
| abc_abc.txt     | 123_123.txt     | ok     |
| abc_abc_abc.txt | abc_123_123.txt | ok     |
└────────────────────────────────────────────┘
```

If you set `-l` to zero, all matches in each filename will be replaced (the
default).

## Renaming files recursively (with or without depth limit)

When you want to apply a renaming operation to subdirectories, you can use the
`-R` option. This option does not impose a depth limit when searching for
matches.

When recursively replacing files (through `-R` or `--recursive`), there is no
depth limit to the amount of directories that will be traversed by default.
Here's an example that replaces all instances of `js` to `ts` in the current
directory and all sub directories.

```bash
f2 -f 'js' -r 'ts' -R
+---------------------+---------------------+--------+
|        INPUT        |       OUTPUT        | STATUS |
+---------------------+---------------------+--------+
| index-01.js         | index-01.ts         | ok     |
| index-02.js         | index-02.ts         | ok     |
| one/index-03.js     | one/index-03.ts     | ok     |
| one/index-04.js     | one/index-04.ts     | ok     |
| one/two/index-05.js | one/two/index-05.ts | ok     |
| one/two/index-06.js | one/two/index-06.ts | ok     |
+---------------------+---------------------+--------+
```

The `--max-depth` or `-m` flag can be used to provide a maximum depth limit:

```bash
f2 -f 'js' -r 'ts' -R -m 1
+---------------------+---------------------+--------+
|        INPUT        |       OUTPUT        | STATUS |
+---------------------+---------------------+--------+
| index-01.js         | index-01.ts         | ok     |
| index-02.js         | index-02.ts         | ok     |
| one/index-03.js     | one/index-03.ts     | ok     |
| one/index-04.js     | one/index-04.ts     | ok     |
+---------------------+---------------------+--------+
```

## Include directories

Directories are exempted from the renaming operation by default. Use the `-d` or
`--include-dir` flag to include them.

_Original tree_:

```plaintext
.
├── pic-1.avif
└── pics
    ├── pic-02.avif
    └── pic-03.avif
```

```bash
f2 -f 'pic' -r 'image' -d -x
```

_Renamed tree_:

```plaintext
.
├── image-1.avif
└── images
    ├── pic-02.avif
    └── pic-03.avif
```

You can also rename only directories by using the `-D` or `--only-dir` flag:

_Original tree_:

```plaintext
.
├── pic-1.avif
└── pics
    ├── pic-02.avif
    └── pic-03.avif
```

```bash
f2 -f 'pic' -r 'image' -D -x
```

_Renamed tree_:

```plaintext
.
├── pic-1.avif
└── images
    ├── pic-02.avif
    └── pic-03.avif
```

## Ignore file extensions

The file extension is matched by default. If this behaviour is not desired, use
the `--ignore-ext` or `-e` flag.

```bash
ls
a-jpeg-file.jpeg file.jpeg
```

**Without the `-e` flag**

```bash
f2 -f 'jpeg' -r 'jpg'
+------------------+----------------+--------+
|      INPUT       |     OUTPUT     | STATUS |
+------------------+----------------+--------+
| a-jpeg-file.jpeg | a-jpg-file.jpg | ok     |
| file.jpeg        | file.jpg       | ok     |
+------------------+----------------+--------+
```

**With the `-e` flag**

```bash
f2 -f 'jpeg' -r 'jpg' -e
+------------------+-----------------+--------+
|      INPUT       |     OUTPUT      | STATUS |
+------------------+-----------------+--------+
| a-jpeg-file.jpeg | a-jpg-file.jpeg | ok     |
+------------------+-----------------+--------+
```

## Strip out unwanted text

You can strip out text by leaving out the `-r` or `--replace` flag. Here's an
example that removes all spaces from a file name

```bash
f2 -f ' '
+------------------------------------------------------------------+--------------------------------------------------------------+--------+
|                              INPUT                               |                            OUTPUT                            | STATUS |
+------------------------------------------------------------------+--------------------------------------------------------------+--------+
| 2020-06-17 09.43.54 github.com 157b128ef9cd.png                  | 2020-06-1709.43.54github.com157b128ef9cd.png                 | ok     |
| 2020-06-18 11.03.58 insights.stackoverflow.com b733180999f8.png  | 2020-06-1811.03.58insights.stackoverflow.comb733180999f8.png | ok     |
| 2020-06-18 11.13.46 insights.stackoverflow.com  1c5cf25b37a0.png | 2020-06-1811.13.46insights.stackoverflow.com1c5cf25b37a0.png | ok     |
| 2020-07-14 21.50.24 localhost ebe423 b5bfec.png                  | 2020-07-1421.50.24localhostebe423b5bfec.png                  | ok     |
| 2020-09-29 16.03.44 tmuxcheatsheet.com 2c07e621f49f.png          | 2020-09-2916.03.44tmuxcheatsheet.com2c07e621f49f.png         | ok     |
+------------------------------------------------------------------+--------------------------------------------------------------+--------+
```

## Rename using an auto incrementing number

You can specify an
[auto incrementing integer](https://github.com/ayoisaiah/f2/wiki/Indexing) in
the replacement string using the format below:

- `%d`: 1,2,3 e.t.c
- `%02d`: 01, 02, 03, e.t.c.
- `%03d`: 001, 002, 003, e.t.c.

```bash
f2 -f '.*\.' -r '%03d.'
+-----------------------------------------+---------+--------+
|                  INPUT                  | OUTPUT  | STATUS |
+-----------------------------------------+---------+--------+
| Screenshot from 2020-04-19 22-17-02.png | 001.png | ok     |
| Screenshot from 2020-04-19 23-17-02.png | 002.png | ok     |
| Screenshot from 2020-04-19 24-17-02.png | 003.png | ok     |
+-----------------------------------------+---------+--------+
```

More details on how to customise the indexing (such as the number to start from,
numbers to skip, e.t.c) can be found
[here](https://github.com/ayoisaiah/f2/wiki/Indexing).

## Ignore cases

F2 is case sensitive by default, but the `-i` or `--ignore-case` flag can be
used to make it insensitive to letter cases:

```bash
f2 -f 'jpeg' -r 'jpg' -i
+--------+--------+--------+
| INPUT  | OUTPUT | STATUS |
+--------+--------+--------+
| a.JPEG | a.jpg  | ok     |
| b.jpeg | b.jpg  | ok     |
| c.jPEg | c.jpg  | ok     |
+--------+--------+--------+
```

## Use regex capture variables

[Regex](https://github.com/ayoisaiah/f2/wiki/Regular-expressions) capture
variables are supported:

```bash
f2 -f '.* S(\d+).E(\d+).*.(mp4)' -r 'S$1 E$2.$3'
+--------------------------------------+-------------+--------+
|                INPUT                 |   OUTPUT    | STATUS |
+--------------------------------------+-------------+--------+
| No Pressure (2021) S01.E01.2160p.mp4 | S01 E01.mp4 | ok     |
| No Pressure (2021) S01.E02.2160p.mp4 | S01 E02.mp4 | ok     |
| No Pressure (2021) S01.E03.2160p.mp4 | S01 E03.mp4 | ok     |
+--------------------------------------+-------------+--------+
```

```bash
f2 -f '(\w+) \((\d+)\).(\w+)' -r '$2-$1.$3'
+--------------------+------------------+--------+
|       INPUT        |      OUTPUT      | STATUS |
+--------------------+------------------+--------+
| Screenshot (1).png | 1-Screenshot.png | ok     |
| Screenshot (2).png | 2-Screenshot.png | ok     |
| Screenshot (3).png | 3-Screenshot.png | ok     |
+--------------------+------------------+--------+
```

## Directories are auto created if necessary

If a path separator (`/` in all OSes and `\` in Windows only) is present in the
replacement string, it will be treated as a path with the last portion being the
file or directory name.

Assuming the following directory:

```bash
ls
x-y-z.pdf
```

Replacing `-` with `/` causes the `x` and `y` directories to be created leaving
`z.pdf` as the file name.

```bash
f2 -f '-' -r '/' -x
```

_Result_

```bash
.
└── x
    └── y
        └── z.pdf
```

The backslash character is also supported (Windows only).

```bash
ls
x-y-z.pdf
```

```bash
f2 -f '-' -r '\' -x
```

## Filter out matches

F2 provides the `--exclude` or `-E` flag for the excluding files that would have
been matched with the find pattern. This allows you to drill down your search as
specifically as possible. Assuming the following directory:

```bash
ls
bike.jpeg  bike.json  index.yml  proraw.dng  proraw_exiftool.json  proraw.json  tractor-raw.cr2  tractor-raw.json
```

How do you select the all image files while excluding the JSON and YML files?
One way is through the `--exclude` flag as shown below:

```bash
f2 -r "{{x.make}}_{{x.model}}{{ext}}" -E 'json' -E 'yml'
+-----------------+---------------------------------+--------+
|      INPUT      |             OUTPUT              | STATUS |
+-----------------+---------------------------------+--------+
| bike.jpeg       | samsung_SM-G975F.jpeg           | ok     |
| proraw.dng      | Apple_iPhone 12 Pro Max.dng     | ok     |
| tractor-raw.cr2 | Canon_Canon EOS 5D Mark III.cr2 | ok     |
+-----------------+---------------------------------+--------+
```

Omitting the `--find` flag causes F2 to match every single file in the
directory, but the `-E` flag above then filters out the files containing `json`
and `yml` so that all that's left are the image files.

## Target specific files

Another way to narrow down the find and replace operation to specific files is
to list the paths to the desired files directly after all the command line
options. Assuming the following directory:

```bash
ls
sample_flac.flac  sample_flac.json  sample_mp3.json  sample_mp3.mp3  sample_ogg.json  sample_ogg.ogg
```

Suppose you want to rename `sample` to `example` but only on the
`sample_flac.flac` and `sample_flac.json` files, you can specify the files that
should be matched directly:

```bash
f2 -f "sample" -r "example" sample_flac.flac sample_flac.json
+------------------+-------------------+--------+
|      INPUT       |      OUTPUT       | STATUS |
+------------------+-------------------+--------+
| sample_flac.flac | example_flac.flac | ok     |
| sample_flac.json | example_flac.json | ok     |
+------------------+-------------------+--------+
```

When you only specify a list of files as above, the find pattern will only match
those set of files even if other files in the current directory match the
specified pattern.

## Multiple find and replace operations

With F2, you can chain as many find and replace operations as you want. This
makes it easy to selectively replace different aspects of file names. The first
find and replace combo selects the pool of files that will be worked on, while
subsequent ones act on the results of the previous one. If that sounds
confusing, this short example should clarify the concept.

```bash
ls
abc_test.txt 123_test.txt

f2 -f '_test' -r '' -f 'abc' -r '{{tr.up}}'
+--------------+---------+--------+
|    INPUT     | OUTPUT  | STATUS |
+--------------+---------+--------+
| 123_test.txt | 123.txt | ok     |
| abc_test.txt | ABC.txt | ok     |
+--------------+---------+--------+
```

The first find and replace operation removes "\_test" from matching file names,
while the second finds "abc" in the resulting names and
[transforms](https://github.com/ayoisaiah/f2/wiki/String-transformation) it to
uppercase. You can chain as many operations as you like, and only the first
`--find` flag is compulsory. If the `--find` flag for subsequent operations are
omitted, it matches all the files and defaults to the entire file name.

```bash
f2 -f '_test' -r '' -r '{{tr.up}}'
+--------------+---------+--------+
|    INPUT     | OUTPUT  | STATUS |
+--------------+---------+--------+
| 123_test.txt | 123.TXT | ok     |
| abc_test.txt | ABC.TXT | ok     |
+--------------+---------+--------+
Append the -x flag to apply the above changes
```

## Integration with other programs

You can combine F2 with other tools using pipes to pass arguments.

### Usage with find and xargs

**Find files modified before the last 30 days and rename them**

```shell
find -type f -mtime +30 | xargs f2 -r '{{mtime.YYYY}}-{{mtime.MM}}_{{mtime.DD}}_{{f}}{{ext}}'
+------------------------------------+-----------------------------------------------+--------+
|               INPUT                |                    OUTPUT                     | STATUS |
+------------------------------------+-----------------------------------------------+--------+
| distributing-go-binaries.md        | 2021-06_21_distributing-go-binaries.md        | ok     |
| javascript-calculator.md           | 2020-10_21_javascript-calculator.md           | ok     |
| migrating-from-google-analytics.md | 2020-10_21_migrating-from-google-analytics.md | ok     |
| pomodoro.md                        | 2020-10_21_pomodoro.md                        | ok     |
| simon-game.md                      | 2020-10_21_simon-game.md                      | ok     |
+------------------------------------+-----------------------------------------------+--------+
```

### Usage with fd

You can use [fd](https://github.com/sharkdp/fd) (`find` alternative) to generate
input for F2.

**Find files modified since 2020-04-01 and rename them**

```shell
fd --change-newer-than '2020-04-01 00:00:00' | f2 -r '{{mtime.YYYY}}-{{mtime.MM}}-{{mtime.DD}}_{{f}}' -e --sortr 'mtime'
+------------------------------------+-----------------------------------------------+--------+
|               INPUT                |                    OUTPUT                     | STATUS |
+------------------------------------+-----------------------------------------------+--------+
| javascript-calculator.md           | 2020-10-21_javascript-calculator.md           | ok     |
| migrating-from-google-analytics.md | 2020-10-21_migrating-from-google-analytics.md | ok     |
| pomodoro.md                        | 2020-10-21_pomodoro.md                        | ok     |
| simon-game.md                      | 2020-10-21_simon-game.md                      | ok     |
| distributing-go-binaries.md        | 2021-06-21_distributing-go-binaries.md        | ok     |
| philosophy-of-software-design.md   | 2021-07-07_philosophy-of-software-design.md   | ok     |
| windows-terminal.md                | 2021-07-18_windows-terminal.md                | ok     |
| typescript-rails.md                | 2021-07-26_typescript-rails.md                | ok     |
| upload-files-go.md                 | 2021-07-30_upload-files-go.md                 | ok     |
| rust-coreutils.md                  | 2021-07-31_rust-coreutils.md                  | ok     |
| first-chrome-extension.md          | 2021-08-01_first-chrome-extension.md          | ok     |
| linting-go.md                      | 2021-08-01_linting-go.md                      | ok     |
| fish-shell-3.md                    | 2021-08-01_fish-shell-3.md                    | ok     |
| mongodb-golang.md                  | 2021-08-06_mongodb-golang.md                  | ok     |
+------------------------------------+-----------------------------------------------+--------+
```

---

F2 can do so much more than what has been covered above. See the following links
to learn more:

- [Auto-indexing with incrementing integers](https://github.com/ayoisaiah/f2/wiki/Indexing).
- [String transformation](https://github.com/ayoisaiah/f2/wiki/String-transformation).
- [Built-in variables](https://github.com/ayoisaiah/f2/wiki/Built-in-variables).
- [Exiftool variables](https://github.com/ayoisaiah/f2/wiki/Exiftool-variables).
- [Renaming from a CSV file](https://github.com/ayoisaiah/f2/wiki/Renaming-from-a-CSV-file).

## Simple mode

Simple mode was introduced in v1.8.0 to make it easy to perform quick find and
replace operations without specifying command-line flags.

For example, instead of using the command below to replace 'abc' with '123':

```shell
f2 -f abc -r 123 -x
```

You can use:

```shell
f2 abc 123
```

Here's a table showing the differences between normal and simple mode:

| Normal mode                                                                                                   | Simple mode                                            |
| ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------ |
| Runs in dry run mode by default                                                                               | Runs in execute mode only, but prints the changes made |
| Respects [F2_DEFAULT_OPTS](https://github.com/ayoisaiah/f2/wiki/Command-line-options#setting-default-options) | Does not support default options                       |
| Hidden files and directories are not matched by default                                                       | Hidden files and directories are matched by default    |
| Supports command-line options                                                                                 | Does not support command-line options                  |
| Supports auto fixing conflicts                                                                                | Does not support auto fixing conflicts                 |

Aside from the differences above, the string arguments for find and replace are
exactly the same in either mode. You can also use `f2 -u` to undo an operation
regardless of whether normal or simple mode was used.
