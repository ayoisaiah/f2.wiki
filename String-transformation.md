F2 provides options for transforming file names in a variety of ways. For example, you can convert matched characters in a file name to uppercase or lowercase characters. This transformation can be applied to the entire filename (including the extension), or a part of the filename.

## Case transformation

Here's what you need to use in the replacement string:

* `\Tcu` for UPPERCASE.
* `\Tcl` for lowercase.
* `\Tct` for Title Case. Note that this converts all the characters to lowercase first.

**Examples**

Make all letters lowercase:

```bash
$ f2 -f '.*.TXT' -r '\Tcl'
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
$ f2 -f '.*.txt' -r '\Tcu'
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
$ f2 -f '^t.*g.' -r '\Tct'
+-------------------------------------------------+-------------------------------------------------+--------+
|                      INPUT                      |                     OUTPUT                      | STATUS |
+-------------------------------------------------+-------------------------------------------------+--------+
| the quick brown fox jumps over the lazy dog.txt | The Quick Brown Fox Jumps Over The Lazy Dog.txt | ok     |
+-------------------------------------------------+-------------------------------------------------+--------+
```

## Clean up filenames

Remove characters not allowed in Windows' file names (`<`, `>`, `"`, `:`, `\`, `/`, `|`, `?` and `*`) using `\Twin`:

```bash
$ f2 -f 'abc.*' -r '\Twin' -e
+-----------------+-------------+--------+
|      INPUT      |   OUTPUT    | STATUS |
+-----------------+-------------+--------+
| abc<>_{}*?.epub | abc_{}.epub | ok     |
+-----------------+-------------+--------+
```

Remove characters not allowed in macOS file names (`:`) using `\Tmac`:

```bash
$ f2 -f 'abc.*' -r '\Tmac' -e
+-------------+---------+--------+
|    INPUT    | OUTPUT  | STATUS |
+-------------+---------+--------+
| abc::::.txt | abc.txt | ok     |
+-------------+---------+--------+
```