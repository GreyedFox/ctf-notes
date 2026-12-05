# Bandit Level 00 → 01

## Objective
Log into the game server over SSH and find the password for the next level in a `readme` file in the home directory.

- Host: `bandit.labs.overthewire.org`
- Port: `2220`
- Username: `bandit0`
- Password: `bandit0`

## Commands Used
```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220   # connect via SSH
ls                                                # list files in the home directory
cat readme                                        # print the file contents
exit                                              # close the SSH session
```

## Explanation
- `ssh user@host -p port` opens a remote terminal session. `-p` is needed because the server uses port 2220 instead of the default 22.
- `ls` showed a file named `readme` in the home directory.
- `cat readme` printed its contents, which contained the password for `bandit1`.

## What I Learned
- How to connect to a remote machine with SSH on a non-default port
- Basic navigation and file reading in a Linux shell
- Each level's password is the key to the next level

## Key Takeaways
- Syntax: `ssh <user>@<host> -p <port>`
- `ls` lists, `cat` reads
- Don't commit real passwords to a public repo; store them privately
- Next: log in as `bandit1` using the password found here

**Password for next level:** `<stored privately>`