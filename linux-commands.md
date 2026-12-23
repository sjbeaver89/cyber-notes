# Linux Commands

All commands are lowercase. Linux is case-sensitive.

## Getting around
- `whoami`: which user am I?
- `pwd`: which folder am I in?
- `ls`: list files
- `ls -la`: list everything, including hidden files
- `cd /var/log`: go to a folder

## Reading and finding files
- `cat file`: print the whole file
- `head file` / `tail file`: first or last 10 lines
- `find -name notes.txt`: find a file by name
- `grep "word" file`: show only lines with that word
- `grep -i "word" file`: same, but ignore capitals
- `wc -l file`: count lines

## Symbols
- `|` sends one command's output into the next
- `&` runs a command in the background
- `&&` runs the second command only if the first one worked
- `>` saves output to a file and **replaces** what was there
- `>>` saves output to a file and **adds** to the end

## Example: count failed logins
```
grep "Failed password" auth.log | wc -l
```
If I get 0 and didn't expect it, check the command first.

## Pivoting
Use a clue from one search in the next one:
IP → username → what they did → new account → new IP

## Red flags
- A script running from `/tmp`
- A hidden file (starts with a dot) in an odd place
- `www-data`, the website's account, owning a strange script
- `*/5 * * * *` in cron means it runs every 5 minutes
