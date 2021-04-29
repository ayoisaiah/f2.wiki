F2 supports indexing using an auto incrementing number. This makes it easy to product output such as "01 - ABC.mp3", "02 - XYZ.mp3", "03 - 123.mp3", or "log001.txt", "log002.txt", e.t.c. The indexing format can be as simple or as complex as you like. It supports several optional configurations such as step, padding with zeros, numbers to skip, and where the index should begin. The complete syntax is `<start>%<padding>d<format><step><skip>`.

Here are some forms of indexing that can be used:

- `%d`: The most basic way to index with yields: 1, 2, 3, 4, e.t.c.
- `5%d`: `5` is the start number so this yields: 5, 6, 7, 8, e.t.c.
- `5%02d`: `02` here is the minimum width of the number. The number will be padded with zeros to reach this width so: 05, 06, 07, 08, e.t.c. Note that padding does not affect other number systems such as Roman numerals, octal, binary and hexadecimal formats.
- `%02dr`: `r` signifies Roman numerals so we get: "I", "II", "III", "IV", e.t.c. This works well up to 3999 (MMMCMXCIX). From 4000 and above, the number will be in decimal format.
- `%db`: `b` signifies binary format: 1, 10, 11, 100, e.t.c. Similarly, the `h` in `%dh` signifies hexadecimal formal and the `o` in `%do` signifies octal format.
- `10%03d5`: The `5` here signifies the step used to increment the numbers so this yields: 010, 015, 020, 025, e.t.c.
- `%d<1-5,7-8,11>`: The numbers between the angle brackets signify what numbers are to be skipped during the indexing. This yields: 6, 9, 10, 12, e.t.c.