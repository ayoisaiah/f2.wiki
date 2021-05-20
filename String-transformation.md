F2 provides options for transforming file names in a variety of ways. For example, you can convert matched characters in a file name to uppercase or lowercase characters. This transformation can be applied to the entire filename (including the extension), or a part of the filename.

## Case transformation

Here's what you need to use in the replacement string:

* `{{tr.up}}` for UPPERCASE.
* `{{tr.lw}}` for lowercase.
* `{{tr.ti}}` for Title Case. Note that this converts all the characters to lowercase first.

**Examples**

Make all letters lowercase:

```bash
$ f2 -f '.*.TXT' -r '{{tr.up}}'
+---------+---------+--------+
|  INPUT  | OUTPUT  | STATUS |
+---------+---------+--------+
| 123.TXT | 123.txt | ok     |
| ABC.TXT | abc.txt | ok     |
| DEF.TXT | def.txt | ok     |
| HIJ.TXT | hij.txt | ok     |
+---------+---------+--------+
```

Make all letters uppercase:

```bash
$ f2 -f '.*.txt' -r '{{tr.up}}'
+-------------------------------------------------+-------------------------------------------------+--------+
|                      INPUT                      |                     OUTPUT                      | STATUS |
+-------------------------------------------------+-------------------------------------------------+--------+
| abc def.txt                                     | ABC DEF.TXT                                     | ok     |
| the quick brown fox jumps over the lazy dog.txt | THE QUICK BROWN FOX JUMPS OVER THE LAZY DOG.TXT | ok     |
| xyz.txt                                         | XYZ.TXT                                         | ok     |
+-------------------------------------------------+-------------------------------------------------+--------+
```

Transform each word to title case:

```bash
$ f2 -f '^t.*g.' -r '{{tr.ti}}'
+-------------------------------------------------+-------------------------------------------------+--------+
|                      INPUT                      |                     OUTPUT                      | STATUS |
+-------------------------------------------------+-------------------------------------------------+--------+
| the quick brown fox jumps over the lazy dog.txt | The Quick Brown Fox Jumps Over The Lazy Dog.txt | ok     |
+-------------------------------------------------+-------------------------------------------------+--------+
```

## Clean up filenames

The following set of transformations can help you clean up file names when moving the files to a different operating system. For example, when switching from from Linux to Windows or from macOS to Windows.

Here are the available options:

- `{{tr.win}}`: Remove characters not allowed in Windows' file names (`<`, `>`, `"`, `:`, `\`, `/`, `|`, `?` and `*`).
- `{{tr.mac}}`: Remove characters not allowed in macOS file names (`:`).
- `{{tr.di}}`: Replace diacritics in file names so that `très bien.jpg` becomes `tres bien.jpg`.

**Examples**

Strip file name of windows forbidden characters:

```bash
$ f2 -f 'abc.*' -r '{{tr.win}}' -e
+-----------------+-------------+--------+
|      INPUT      |   OUTPUT    | STATUS |
+-----------------+-------------+--------+
| abc<>_{}*?.epub | abc_{}.epub | ok     |
+-----------------+-------------+--------+
```

Strip file name of macOS forbidden characters:

```bash
$ f2 -f 'abc.*' -r '{{tr.mac}}' -e
+-------------+---------+--------+
|    INPUT    | OUTPUT  | STATUS |
+-------------+---------+--------+
| abc::::.txt | abc.txt | ok     |
+-------------+---------+--------+
```

Remove diacritics from file names:

```bash
$ f2 -f 'žůžo' -r '{{tr.di}}'
+----------+----------+--------+
|  INPUT   |  OUTPUT  | STATUS |
+----------+----------+--------+
| žůžo.txt | zuzo.txt | ok     |
+----------+----------+--------+
```