Although F2 provides its own [built-in variables](https://github.com/ayoisaiah/f2/wiki/Built-in-variables), it also provides an interface for accessing file tags provided by the popular [exiftool](https://exiftool.org/) program. This allows you to access almost 25,000 unique tags for a wide variety of file formats!

Before you can use `exiftool` variables with F2, you need to have the program installed on your machine. The syntax for inserting an exiftool variable in the new file name is `{{xt.<tag>}}` where `<tag>` is the desired tag name. To find out the available tag names for a given file, use the following command:

```bash
$ exiftool -j 1984-george-orwell.epub
[{
  "SourceFile": "/mnt/c/Users/blitzkrieg/MEGA/books/Fiction/1984-george-orwell.epub",
  "ExifToolVersion": 11.88,
  "FileName": "1984-george-orwell.epub",
  "Directory": "/mnt/c/Users/blitzkrieg/MEGA/books/Fiction",
  "FileSize": "285 kB",
  "FileModifyDate": "2020:03:20 18:32:42+01:00",
  "FileAccessDate": "2021:04:27 09:49:19+01:00",
  "FileInodeChangeDate": "2020:10:21 00:43:56+01:00",
  "FilePermissions": "rwxrwxrwx",
  "FileType": "EPUB",
  "FileTypeExtension": "epub",
  "MIMEType": "application/epub+zip",
  "MetaContent": "cover-image",
  "MetaName": "cover",
  "Type": "Text",
  "IdentifierId": "bookid",
  "Identifier": "1984GeorgeOrwell_201506",
  "Creator": "George Orwell",
  "Date": 1948,
  "Description": "The dystopian novel about the totalitarian world of three major governments that would emerge after world war two was lost by the Germans. <br /><br />Part of the ironic inversion of reality that the post war \"1984\" government would create is that of Emanuel Goldstein, he would be the symbol of the bad guy, even though his co-religionists in real life are the ones pulling the strings of the world governments behind the scenes. <br />",
  "Language": "en",
  "Subject": [1984,"George Orwell","Dystopian","Totalitarianism"],
  "Title": "1984 George Orwell",
  "ManifestItemHref": "stylesheet.css",
  "ManifestItemId": "css",
  "ManifestItemMedia-type": "text/css",
  "SpineToc": "ncx",
  "SpineItemrefIdref": "leaf0000",
  "SpineItemrefLinear": "yes",
  "GuideReferenceHref": "leaf0000.html",
  "GuideReferenceTitle": "Title Page",
  "GuideReferenceType": "title-page"
}]
```

The tag names in this example are: `SourceFile`, `FileName`, `Creator`, `Title`, e.t.c. Here's an example that utilises some of these tags in a renaming operation for a set of EPUB files:

```
$ f2 -r '{{xt.Title}} - {{xt.Creator}}{{ext}}'
+----------------------------------------------------------------------------+---------------------------------------------------------------------------+--------+
|                                   INPUT                                    |                                  OUTPUT                                   | STATUS |
+----------------------------------------------------------------------------+---------------------------------------------------------------------------+--------+
| 1984-george-orwell.epub                                                    | 1984 George Orwell - George Orwell.epub                                   | ok     |
| A Journey to the Centre of the Earth by Jules Verne.epub                   | A Journey to the Centre of the Earth - Jules Verne.epub                   | ok     |
| Benjamin Hoff - The Te of Piglet-Penguin (Non-Classics) (1993).epub        | The Te of Piglet - Benjamin Hoff.epub                                     | ok     |
| bunyan-pilgrim-s-progress.epub                                             | The Pilgrim's Progress - John Bunyan.epub                                 | ok     |
| Dracula.epub                                                               | Dracula - Bram Stoker.epub                                                | ok     |
| Friend Island.epub                                                         | Friend Island - Francis Stevens.epub                                      | ok     |
| hill-think-and-grow-rich.epub                                              | Think and Grow Rich - Napoleon Hill.epub                                  | ok     |
| Leviathan by Thomas Hobbes.epub                                            | Leviathan - Thomas Hobbes.epub                                            | ok     |
| The Lost World by Arthur Conan Doyle.epub                                  | The Lost World - Arthur Conan Doyle.epub                                  | ok     |
| The Mysteries of Udolpho.epub                                              | The Mysteries of Udolpho - Ann Ward Radcliffe.epub                        | ok     |
| The Night Land.epub                                                        | The Night Land - William Hope Hodgson.epub                                | ok     |
| The Parasite.epub                                                          | The Parasite: A Story - Arthur Conan Doyle.epub                           | ok     |
| The Raven.epub                                                             | The Raven - Edgar Allan Poe.epub                                          | ok     |
| The Strange Case of Dr. Jekyll and Mr. Hyde by Robert Louis Stevenson.epub | The Strange Case of Dr. Jekyll and Mr. Hyde - Robert Louis Stevenson.epub | ok     |
| The Trial.epub                                                             | The Trial - Franz Kafka.epub                                              | ok     |
| the-shunned-house.epub                                                     | The Shunned House - H. P. Lovecraft.epub                                  | ok     |
| Ulysses by James Joyce.epub                                                | Ulysses - James Joyce.epub                                                | ok     |
| War and Peace by Graf Leo Tolstoy.epub                                     | War and Peace - Graf Leo Tolstoy.epub                                     | ok     |
+----------------------------------------------------------------------------+---------------------------------------------------------------------------+--------+
```

As you can see, the naming scheme is now consistent for all the files: `<Title> - <Author>.epub`.