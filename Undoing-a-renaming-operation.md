F2 makes it really easy to revert to the previous state after applying a renaming operation on a set of files. A backup file is automatically created for each renaming operation that is performed and stored in the `.f2/backups` directory placed in `/home/<user>/` or `C:\Users\<user>\` on Windows. For example, given the following operation:

```bash
$ pwd
/home/ayo/dev/demo/bench/images
$ f2 -f '.*' -r "unsplash-image-%03d" -e
+----------------------------------------------+-------------------------+--------+
|                    INPUT                     |         OUTPUT          | STATUS |
+----------------------------------------------+-------------------------+--------+
| cedric-letsch-_EHPjZ3aBzU-unsplash.jpeg      | unsplash-image-001.jpeg | ok     |
| photo-1478811482469-30ec30b9f534.jpeg        | unsplash-image-002.jpeg | ok     |
| photo-1479030160180-b1860951d696.jpeg        | unsplash-image-003.jpeg | ok     |
| photo-1488928741225-2aaf732c96cc.jpeg        | unsplash-image-004.jpeg | ok     |
| photo-1491308780069-cad9c43c6fdd.jpeg        | unsplash-image-005.jpeg | ok     |
| photo-1511787532829-ff2eb827cf4c.jpeg        | unsplash-image-006.jpeg | ok     |
| photo-1518516278006-4aca92806257 (copy).jpeg | unsplash-image-007.jpeg | ok     |
| photo-1526726538690-5cbf956ae2fd.jpeg        | unsplash-image-008.jpeg | ok     |
| photo-1533907650686-70576141c030.jpeg        | unsplash-image-009.jpeg | ok     |
| photo-1544672531-10bf64a0da46.jpeg           | unsplash-image-010.jpeg | ok     |
| photo-1554110397-9bac083977c6.jpeg           | unsplash-image-011.jpeg | ok     |
| photo-1555650645-ff8cf7397d9a.jpeg           | unsplash-image-012.jpeg | ok     |
| photo-1592312986148-0286379c890d.jpeg        | unsplash-image-013.jpeg | ok     |
| sami-takarautio-JiqalEW6Ml0-unsplash.jpeg    | unsplash-image-014.jpeg | ok     |
+----------------------------------------------+-------------------------+--------+
```

Executing the operation will produce a JSON backup file in the user's home directory as shown below:

```bash
$ $ pwd
/home/ayo/dev/demo/bench/images
$ f2 -f '.*' -r "unsplash-image-%03d" -ex
$ ls ~/.f2/backups
_home_ayo_dev_demo_bench_images.json
```

This backup file can be used to revert the operation through the `--revert` or `-U` flag. The command to revert an operation must be executed in the directory where the original operation was performed, otherwise the backup file will not be found.

```bash
$ f2 -U # preview the changes
+-------------------------+----------------------------------------------+--------+
|          INPUT          |                    OUTPUT                    | STATUS |
+-------------------------+----------------------------------------------+--------+
| unsplash-image-001.jpeg | cedric-letsch-_EHPjZ3aBzU-unsplash.jpeg      | ok     |
| unsplash-image-002.jpeg | photo-1478811482469-30ec30b9f534.jpeg        | ok     |
| unsplash-image-003.jpeg | photo-1479030160180-b1860951d696.jpeg        | ok     |
| unsplash-image-004.jpeg | photo-1488928741225-2aaf732c96cc.jpeg        | ok     |
| unsplash-image-005.jpeg | photo-1491308780069-cad9c43c6fdd.jpeg        | ok     |
| unsplash-image-006.jpeg | photo-1511787532829-ff2eb827cf4c.jpeg        | ok     |
| unsplash-image-007.jpeg | photo-1518516278006-4aca92806257 (copy).jpeg | ok     |
| unsplash-image-008.jpeg | photo-1526726538690-5cbf956ae2fd.jpeg        | ok     |
| unsplash-image-009.jpeg | photo-1533907650686-70576141c030.jpeg        | ok     |
| unsplash-image-010.jpeg | photo-1544672531-10bf64a0da46.jpeg           | ok     |
| unsplash-image-011.jpeg | photo-1554110397-9bac083977c6.jpeg           | ok     |
| unsplash-image-012.jpeg | photo-1555650645-ff8cf7397d9a.jpeg           | ok     |
| unsplash-image-013.jpeg | photo-1592312986148-0286379c890d.jpeg        | ok     |
| unsplash-image-014.jpeg | sami-takarautio-JiqalEW6Ml0-unsplash.jpeg    | ok     |
+-------------------------+----------------------------------------------+--------+
$ f2 -Ux # revert the operation
```

## Create a backup file manually

Creating a backup file can be done by specifying a file name to the `--output-file` or `-o` flag:

```bash
$ ls
a.txt b.txt
$ f2 -f 'txt' -r 'md' -o backup.json -x
+-------+--------+--------+
| INPUT | OUTPUT | STATUS |
+-------+--------+--------+
| a.txt | a.md   | ok     |
| b.txt | b.md   | ok     |
+-------+--------+--------+
$ ls
a.md b.md backup.json
```

Then all you need to do to reverse the operation is pass the path to the backup file to the `--undo` or `-u` flag. You also need to be in the working directory where the original operation was performed.

```bash
$ f2 -u backup.json
+-------+--------+--------+
| INPUT | OUTPUT | STATUS |
+-------+--------+--------+
| a.md  | a.txt  | ok     |
| b.md  | b.txt  | ok     |
+-------+--------+--------+
$ f2 -ux
```

**Note that**:
* The auto created backup file is specific to the working directory where F2 is executed. It is overwritten each time you rename files in that working directory.
* The backup file (auto created or manually created) is automatically deleted after a successful reversion to the original state.
* A backup file is not created for reversions, but you can easily undo a reversion by repeating the original renaming command.
* A backup file is not auto created for the current operation if you manually create one.
* A backup file is auto created even if there are errors while the renaming operation is being performed. See [recovering from failures](https://github.com/ayoisaiah/f2/wiki/Recovering-from-failures).