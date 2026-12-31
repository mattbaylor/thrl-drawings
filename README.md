# Drawings for sand tables

The drawings people share at [thrl.ing/drawings](https://thrl.ing/drawings/). Each is a `.thrl` file: a track for a sand table with the light that goes with it.
[The format](https://github.com/mattbaylor/oss-sand-table/blob/main/oasis-lab/format/THRL-1.1.md) is open, and [the editor](https://thrl.ing/editor/) is free.

## Send a drawing in

You need a free GitHub account.

1. Open your drawing in [the editor](https://thrl.ing/editor/). It also takes `.thr` and `.svg` files.
2. On the Save tab, fill in the title, your name, a few tags and a license, then save it as a `.thrl` file.
3. [Upload it here](https://github.com/mattbaylor/thrl-drawings/upload/main/drawings) and propose the change. GitHub makes a copy of this repository for you and opens a pull request.
4. Matt, who looks after this, starts a program that checks the file and says what to fix, if anything. After that, Matt looks at the drawing.

Once it's approved, it shows up on the site within minutes. One person looks after this in spare time, so an answer can take a while.

Send only what you made yourself, or what its license lets you share. If you started from somebody else's drawing, name them and their license in the `about` line.

## Which license?

You keep your copyright. The license says what others may do with your drawing. Pick one and put it in the file's `license` line.

| Write this | Pick it if |
|---|---|
| [`CC-BY-4.0`](https://creativecommons.org/licenses/by/4.0/) | You're happy for anyone to use and change your drawing, as long as they credit you. |
| [`CC-BY-SA-4.0`](https://creativecommons.org/licenses/by-sa/4.0/) | You want credit, and you want changed versions that people share to stay under the same license. |
| [`CC0-1.0`](https://creativecommons.org/publicdomain/zero/1.0/) | You want anyone to use it for anything, without having to credit you. |

## What the program checks

- The format's own checker finds no mistakes, and the file is plain text, 1 MB at most.
- It has a title, a `by` line, tags and one of the three licenses.
- The name fits a table: letters, digits, `_` or `-`, ending in `.thrl`, 27 characters at most in all, and not taken yet.
- The same file isn't here already.
- The pull request changes nothing but drawings.

The person looks at how it draws and how its light looks, whether the words are fit to publish, and whether it might be somebody else's art.

## Something wrong with a drawing?

[Open an issue](https://github.com/mattbaylor/thrl-drawings/issues/new) and name the file. If it's your work and you didn't agree to share it, say so, and it comes down.

## License

Each drawing is under the license its own `license` line names.
