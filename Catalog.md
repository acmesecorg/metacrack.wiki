Add contents of files to a data catalog.

## Usage

`meta catalog values.txt d:\data` 

Adds the first column of data (after the email identifier) to the default catalog located in the `d:\data` folder.

## Parameters

| Command | Description |
| --- | --- |
| `git status` | List all *new or modified* files |
| `git diff` | Show file differences that **haven't been** staged |

## Notes

Files should start with an identifier such as an email address and contain one or more values, seperated by the `:` character e.g.
 
```
alice@acme.org:password::
bob@acme.org:letmein:Robert Plant:1979
carol@acme.org:ilovecats:Carol Smith:
```