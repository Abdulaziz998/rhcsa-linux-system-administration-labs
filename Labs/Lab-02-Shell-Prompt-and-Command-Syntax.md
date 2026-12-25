# Lab 02 — Access a Shell Prompt and Issue Commands with Correct Syntax

## Objective
Practice essential shell tools and correct command syntax for RHCSA EX200, following the supplied second lesson transcript (Haruna Adoga course sequence).

## Environment
RHEL 10.3 ARM64, Server1, UTM on macOS, Bash over SSH as a regular user. GUI preferences were skipped because the lab uses a minimal installation.

## Command syntax
`command [options] [arguments]` — for example, `ls -l /etc`. Options modify behavior; arguments identify targets.

## Verified exercises

### List files and combine options
```bash
ls
ls -a
ls -l
ls -al
```
The initial home directory contained no visible entries. `ls -l` returned `total 0`. `ls -a` revealed `.`, `..`, `.bash_history`, `.bash_logout`, `.bash_profile`, and `.bashrc`. `ls -al` displayed permissions, link counts, owners, groups, sizes and timestamps. The `.bashrc` file was 522 bytes. `d` indicates a directory and `-` a regular file in the first character of the mode field.

### Navigate directories
```bash
pwd
cd /etc
pwd
cd
pwd
```
Verified working directories: `/home/Abdul`, `/etc`, then `/home/Abdul`. Used `/etc` instead of the GUI Desktop directory. Tab completion of `cd /et` produced `cd /etc/` and navigation succeeded.

### Short and long options
```bash
ls --all /etc
```
Verified listing included hidden entries such as `.pwd.lock` and `.updated`. An earlier attempt used `ls -all`, which is valid but combines short options `-a`, `-l`, and repeated `-l`; it is not the same as `--all`. `ls -a` and `ls --all` are equivalent.

### Shell keyboard shortcuts
Practiced Ctrl+A (beginning of line), Ctrl+E (end), Ctrl+U (erase before cursor), and Up/Down arrows (history), as confirmed by the learner. Ctrl+L clears the screen; it was instructed but not independently confirmed.

### Comments
```bash
#ls -al /etc
```
Observed the next shell prompt with no command output, confirming the line was treated as a comment.

## Results
Core command syntax, listing, navigation, completion, history, and comments practiced successfully. No system configuration changes were required. GUI-only preferences were not applicable. No screenshots or sensitive file contents were collected.

## Status
Complete — core Lab 02 objectives practiced. Proceed to the next course lesson.
