# git-sup

Quick and not-so-dirty bash script to show the status of multiple Git 
repositories in a concise manner.

## Usage

```text
Usage: git-sup [OPTION] [GIT_REPOSITORY]...

Show the status of multiple Git repositories given in arguments, or of 
all repositories found in the current working directory when no 
arguments are specified. The listing is done into less, press 'r' to
refresh, and 'q' to quit.

Options:
    -f, -F
        Do not (f), or do (F) run git fetch.
        Git fetch is not done by default, unless configured in
        the gitconfig file.

    -l
        Level of git logs for the commits behind/ahead.
        0: no logs
        1: only for HEAD
        2: for all branches

Git config:
    gitsup.rungitfetch
        true/false valued. Overridden by option -f, -F.

    gitsup.gitloglevel
        {0, 1, 2} valued. Overridden by option -l.
```

## Example

![Project Screenshot](assets/screenshot.png?v=2)
