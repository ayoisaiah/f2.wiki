F2 is written in Go, so you can install it through `go install` (requires Go 1.16 or later):

```bash
$ go install github.com/ayoisaiah/f2/cmd/f2@latest
```

You can also install it via [npm](https://www.npmjs.com/) or [yarn](https://yarnpkg.com/):

With `npm`:

```bash
$ npm i @ayoisaiah/f2 -g
```

With `yarn`:

```bash
$ yarn global add @ayoisaiah/f2
```

## Download pre-compiled binaries

Pre-compiled binaries for Linux, Windows, and macOS on the [releases page](https://github.com/ayoisaiah/f2/releases). Download the file archive for your operating system and architecture, then copy it to your `$PATH`:

**For Linux**:

```bash
# download archive
$ curl -LO https://github.com/ayoisaiah/f2/releases/download/v1.5.7/f2_1.5.7_linux_amd64.tar.gz

# extract archive
$ tar -xvzf f2_1.5.7_linux_amd64.tar.gz

# make binary executable
$ chmod +x f2

# move binary to path
$ sudo mv f2 /usr/local/bin
```