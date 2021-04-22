F2 provides options for converting file names to uppercase or lowercase characters. You can apply this transformation to the entire filename (including the extension), or a part of the filename. Here's what you need to use in the replacement string:

* `\Cu` for UPPERCASE.
* `\Cl` for lowercase.
* `\Ct` for Title Case. Not that this converts all the characters to lowercase first.

Make all letters lowercase:

```bash
$ f2 -f '.*.TXT' -r '\Cl'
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
$ f2 -f '.*.txt' -r '\Cu'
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
$ f2 -f '^t.*g.' -r '\Ct'
+-------------------------------------------------+-------------------------------------------------+--------+
|                      INPUT                      |                     OUTPUT                      | STATUS |
+-------------------------------------------------+-------------------------------------------------+--------+
| the quick brown fox jumps over the lazy dog.txt | The Quick Brown Fox Jumps Over The Lazy Dog.txt | ok     |
+-------------------------------------------------+-------------------------------------------------+--------+
```