1. [ffmpeg-related](https://github.com/mrdwab/kpec/wiki/ffmpeg-conversions)
2. [pdftk-related](https://github.com/mrdwab/kpec/wiki/pdftk-conversions)

# Using this repository

For a simple one-time use, you can [download this repo as a zip file](https://github.com/mrdwab/kpec/archive/master.zip).

A better alternative, though, is to create an account on GitHub and [install GitHub for Windows](https://windows.github.com/). Once that is done, you can *clone* the repository, and whenever we have *pushed* updates to it, you can *pull* them to your local repo.

The R script would eventually be made into a self-contained package.

## Directory Listings

Do what? | Command
---------|--------
Single directory, everything | `dir`
Single directory, just names | `dir /b`
Single directory, just names, only txt files | `dir *.txt /b`
Subdirectories | `dir /s`
Tree view, just folders, ASCII | `tree /a`
Tree view, with files, ASCII | `tree /f /a`

Pipe the output to a file if you wish with `>`. Example: 

    dir *.pdf /b > all_the_pdfs_in_this_folder.txt`