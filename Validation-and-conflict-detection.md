F2 tries to prevent common renaming problems by analysing the target destinations for conflicts and other potential problems. The following problems are detected automatically for each renaming operation:

* Overwriting a newly renamed path.
* Target destination contains forbidden characters (varies based on the operating system).
* Target destination already exists on the file system.
* Target name exceeds the maximum allowed length (260 characters in windows, and 255 bytes on Linux and macOS).
* Target destination contains trailing periods in any of the sub paths (Windows only).
* Target destination is empty.

When a problem is discovered, the renaming operation fails and all the problematic items are listed out for inspection. The renaming operation cannot proceed unless the errors are fixed.

**Examples**

Target destination already exists:
```bash
$ f2 -f 'operation' -r 'validate'
+---------------------------+--------------------------+--------------------------+
|           INPUT           |          OUTPUT          |          STATUS          |
+---------------------------+--------------------------+--------------------------+
| operation.go              | validate.go              | ❌ [Path already exists] |
| operation_test.go         | validate_test.go         | ❌ [Path already exists] |
| operation_unix_test.go    | validate_unix_test.go    | ❌ [Path already exists] |
| operation_windows_test.go | validate_windows_test.go | ❌ [Path already exists] |
+---------------------------+--------------------------+--------------------------+
```

Invalid characters error in Windows:
```bash
$ f2 -f 'validate' -r 'val>?dat:e' # windows
+--------------------------+----------------------------+------------------------------------------+
|          INPUT           |           OUTPUT           |                  STATUS                  |
+--------------------------+----------------------------+------------------------------------------+
| validate.go              | val>?dat:e.go              | ❌ [Invalid characters present: (>,?,:)] |
| validate_darwin_test.go  | val>?dat:e_darwin_test.go  | ❌ [Invalid characters present: (>,?,:)] |
| validate_test.go         | val>?dat:e_test.go         | ❌ [Invalid characters present: (>,?,:)] |
| validate_unix_test.go    | val>?dat:e_unix_test.go    | ❌ [Invalid characters present: (>,?,:)] |
| validate_windows_test.go | val>?dat:e_windows_test.go | ❌ [Invalid characters present: (>,?,:)] |
+--------------------------+----------------------------+------------------------------------------+
```

## Auto fixing conflicts

Fixing each conflict manually can be tedious and time consuming, so F2 provides a way to automatically fix all conflicts in one fell swoop. All you need to do is include the `--fix-conflicts` or `-F` flag. Here's the defined behaviour for how F2 fixes each type of conflict:

#### 1. Target destination already exists

```bash
$ f2 -f 'a' -r 'b'
+-------+--------+--------------------------+
| INPUT | OUTPUT |          STATUS          |
+-------+--------+--------------------------+
| a.txt | b.txt  | ❌ [Path already exists] |
+-------+--------+--------------------------+
```

Using the `-F` flag will add a number suffix to the target destination to differentiate it from the existing one.

```bash
$ f2 -f "a" -r "b" -F
+-------+-----------+--------+
| INPUT |  OUTPUT   | STATUS |
+-------+-----------+--------+
| a.txt | b (2).txt | ok     |
+-------+-----------+--------+
```

#### 2. Overwriting newly renamed path

```bash
$ f2 -f 'a|b' -r 'c'
+-------+--------+-------------------------------------+
| INPUT | OUTPUT |               STATUS                |
+-------+--------+-------------------------------------+
| a.txt | c.txt  | ❌ [Overwriting newly renamed path] |
| b.txt | c.txt  | ❌ [Overwriting newly renamed path] |
+-------+--------+-------------------------------------+
```

Using the `-F` flag will add a number suffix to the target destination to differentiate it from the other renamed files.

```bash
$ f2 -f 'a|b' -r 'c' -F
+-------+-----------+--------+
| INPUT |  OUTPUT   | STATUS |
+-------+-----------+--------+
| a.txt | c.txt     | ok     |
| b.txt | c (2).txt | ok     |
+-------+-----------+--------+
```

#### 3. Empty filename

```bash
$ f2 -f 'a.txt' # if omitted, -r defaults to an empty string
+-------+--------+---------------------+
| INPUT | OUTPUT |       STATUS        |
+-------+--------+---------------------+
| a.txt |        | ❌ [Empty filename] |
+-------+--------+---------------------+
```
Using the `-F` flag will fix the conflict by leaving the file name unchanged.

```bash
$ f2 -f 'a.txt' -F
+-------+--------+-----------+
| INPUT | OUTPUT |   STATUS  |
+-------+--------+-----------+
| a.txt | a.txt  | unchanged |
+-------+--------+-----------+
```

#### 4. Target path contains invalid characters

```bash
$ f2 -f 'f2.exe' -r 'f2:.msi'
+--------+---------+--------------------------------------+
| INPUT  | OUTPUT  |                STATUS                |
+--------+---------+--------------------------------------+
| f2.exe | f2:.msi | ❌ [Invalid characters present: (:)] |
+--------+---------+--------------------------------------+
```

Using the `-F` flag will remove all the offending characters from the target path.

```bash
$ f2 -f 'f2.exe' -r 'f2:.msi' -F
+--------+--------+--------+
| INPUT  | OUTPUT | STATUS |
+--------+--------+--------+
| f2.exe | f2.msi | ok     |
+--------+--------+--------+
```

#### 5. Target path contains trailing periods in file or sub directory name (Windows only)

Windows does not allow trailing periods in a file name or directory name they are auto detected as problems:

```bash
$ f2 -f '(go).*' -r '$1..\{{f}}{{ext}}'
+--------+-------------+--------------------------------------+
| INPUT  |   OUTPUT    |                STATUS                |
+--------+-------------+--------------------------------------+
| go.mod | go..\go.mod | ❌ [trailing periods are prohibited] |
| go.sum | go..\go.sum | ❌ [trailing periods are prohibited] |
+--------+-------------+--------------------------------------+
```

Using the `-F` option strips the trailing periods from all subpaths:

```bash
$ f2 -f '(go).*' -r '$1..\{{f}}{{ext}}' -F
+--------+-----------+--------+
| INPUT  |  OUTPUT   | STATUS |
+--------+-----------+--------+
| go.mod | go\go.mod | ok     |
| go.sum | go\go.sum | ok     |
+--------+-----------+--------+
```

#### 6. Target path exceeds maximum allowed length

The `-F` flag will strip characters from the end of the destination path until its length no longer exceeds the maximum allowed number.

## Renaming directories

When you rename a directory and some or all of its contents in a single run, F2 organises the renaming operation so that the contents are renamed first before the directory itself to avoid errors. This process is automatic so you don't need to worry about it.