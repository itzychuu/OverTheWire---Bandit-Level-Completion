# OverTheWire: Bandit — Linux & SSH Learning Notes

> Personal learning log and command reference based on my handwritten notes and the GitHub write-up I used as a reference. Commands have been cleaned up and common syntax mistakes corrected.
>
> **Progress documented:** Bandit Level 0 through Level 23 (last documented transition: Level 22 → Level 23).
>
> **Important:** Passwords and private keys are intentionally not included. They are challenge credentials, can change, and publishing them makes the notes less useful as a learning log. Retrieve each password from your own Bandit session and use it to continue.

## Table of Contents

- [Getting Started](#getting-started)
- [Level 0 → Level 1](#level-0--level-1)
- [Level 1 → Level 2](#level-1--level-2)
- [Level 2 → Level 3](#level-2--level-3)
- [Level 3 → Level 4](#level-3--level-4)
- [Level 4 → Level 5](#level-4--level-5)
- [Level 5 → Level 6](#level-5--level-6)
- [Level 6 → Level 7](#level-6--level-7)
- [Level 7 → Level 8](#level-7--level-8)
- [Level 8 → Level 9](#level-8--level-9)
- [Level 9 → Level 10](#level-9--level-10)
- [Level 10 → Level 11](#level-10--level-11)
- [Level 11 → Level 12](#level-11--level-12)
- [Level 12 → Level 13](#level-12--level-13)
- [Level 13 → Level 14](#level-13--level-14)
- [Level 14 → Level 15](#level-14--level-15)
- [Level 15 → Level 16](#level-15--level-16)
- [Level 16 → Level 17](#level-16--level-17)
- [Level 17 → Level 18](#level-17--level-18)
- [Level 18 → Level 19](#level-18--level-19)
- [Level 19 → Level 20](#level-19--level-20)
- [Level 20 → Level 21](#level-20--level-21)
- [Level 21 → Level 22](#level-21--level-22)
- [Level 22 → Level 23](#level-22--level-23)
- [Command Cheat Sheet](#command-cheat-sheet)
- [Learning Notes](#learning-notes)

## Getting Started

Bandit is a Linux command-line wargame. Each level provides a way to find the password or authentication method for the next level.

### Connect to Bandit

From a terminal with SSH installed:

```bash
ssh bandit0@bandit.labs.overthewire.org -p 2220
```

When prompted, enter the password provided for Level 0 by the game.

After finding a password for the next level, log in as that level:

```bash
ssh bandit1@bandit.labs.overthewire.org -p 2220
```

Replace `bandit1` with the level you are entering. Passwords are entered at the SSH prompt; they usually do not appear while typing.

### Basic workflow

1. Read the level's goal carefully.
2. Explore the current directory with `pwd` and `ls -la`.
3. Identify the relevant file, command, permission, or service.
4. Read or process the file using the command suggested by the goal.
5. Use the resulting password or key to authenticate to the next level.
6. Record the command and the concept learned, but avoid publishing credentials.

---

## Level 0 → Level 1

**Concept:** SSH login and reading a normal file.

The password for the next level is in a file named `readme` in the home directory.

```bash
cat readme
```

Copy the password from the output and log in as `bandit1` on port `2220`.

**Learned:** `cat` prints the contents of a file.

## Level 1 → Level 2

**Concept:** Reading a file whose name begins with a dash.

The file is named `-`. A dash can be interpreted as a command-line option, so specify the path explicitly or use `--` to end option parsing.

```bash
cat ./-
```

Alternative:

```bash
cat -- -
```

**Correction:** `cat -` alone may treat `-` as standard input rather than as the filename.

**Learned:** `./` identifies a file in the current directory; `--` marks the end of options.

## Level 2 → Level 3

**Concept:** Filenames containing spaces.

The file is named `spaces in this filename`.

```bash
cat "spaces in this filename"
```

Alternative using escaped spaces:

```bash
cat spaces\ in\ this\ filename
```

**Learned:** Quote a filename containing spaces, or escape each space with `\`.

## Level 3 → Level 4

**Concept:** Hidden files.

Navigate to the `inhere` directory and list all files, including hidden ones:

```bash
cd inhere
ls -la
```

Read the hidden file:

```bash
cat .hidden
```

**Learned:** Linux filenames beginning with `.` are hidden from a normal `ls` listing. `ls -a` or `ls -la` includes them.

## Level 4 → Level 5

**Concept:** Identify file types.

The `inhere` directory contains several files. Use `file` to identify which one contains readable text:

```bash
cd inhere
file ./*
```

The readable file is commonly identified as ASCII text. Read the exact file reported by `file`, for example:

```bash
cat ./-file07
```

**Correction:** `file ./-file*` expands to several filenames and describes each one; it does not itself display the password. Use `cat` on the identified text file.

**Learned:** `file` checks a file's type using its contents rather than relying only on its extension.

## Level 5 → Level 6

**Concept:** Find a file by multiple properties.

The target is somewhere under `inhere` and is:
- human-readable,
- exactly 1033 bytes,
- not executable.

```bash
find inhere -type f -readable ! -executable -size 1033c
```

Then read the path returned by `find`:

```bash
cat <found-file-path>
```

**Command explanation:**
- `-type f`: regular files only.
- `-readable`: readable by the current user.
- `! -executable`: not executable by the current user.
- `-size 1033c`: exactly 1033 bytes (`c` means bytes).

**Learned:** Combine `find` predicates to narrow down a search.

## Level 6 → Level 7

**Concept:** Search the filesystem using ownership and size.

The target is somewhere on the system and is owned by user `bandit7`, group `bandit6`, and is 33 bytes long.

```bash
find / -type f -user bandit7 -group bandit6 -size 33c 2>/dev/null
```

Read the accessible result:

```bash
cat <found-file-path>
```

**Correction:** Start from `/` because the target is not restricted to the home directory. Redirect `Permission denied` messages with `2>/dev/null` to keep the output readable.

**Learned:** `find` can filter by owner (`-user`), group (`-group`), and exact size (`-size`).

## Level 7 → Level 8

**Concept:** Search for a word in a file.

The password is on the line containing `millionth` in `data.txt`.

```bash
grep millionth data.txt
```

**Learned:** `grep` prints lines matching a pattern.

## Level 8 → Level 9

**Concept:** Find the only line that appears once.

```bash
sort data.txt | uniq -u
```

Alternative:

```bash
cat data.txt | sort | uniq -u
```

**Why it works:** `sort` puts identical lines together. `uniq -u` prints only lines that occur exactly once. `uniq` normally compares adjacent lines, which is why sorting first matters.

**Learned:** Pipes (`|`) send one command's output to another command.

## Level 9 → Level 10

**Concept:** Extract readable strings from binary data.

First inspect the file:

```bash
file data.txt
```

Then extract printable strings and filter for the line beginning with several equals signs:

```bash
strings data.txt | grep '==='
```

**Learned:** `strings` extracts printable character sequences from files that are not plain text.

## Level 10 → Level 11

**Concept:** Decode Base64.

```bash
base64 -d data.txt
```

**Learned:** Base64 is an encoding, not encryption. `-d` means decode.

## Level 11 → Level 12

**Concept:** ROT13 and character translation.

The letters in `data.txt` have been rotated by 13 positions.

```bash
cat data.txt | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

**Learned:** `tr` translates characters. ROT13 maps A–M to N–Z and N–Z to A–M, preserving case.

## Level 12 → Level 13

**Concept:** Hex dumps and repeatedly compressed files.

Work in a temporary directory so the original file is not changed.

```bash
mkdir -p /tmp/<your-unique-directory>
cp data.txt /tmp/<your-unique-directory>/
cd /tmp/<your-unique-directory>
```

Convert the hex dump back to binary:

```bash
xxd -r data.txt > decoded
file decoded
```

The `file` output tells you which compression format or archive is next. For this challenge, follow the layers below and run `file` after every step.

```bash
# 1. Convert the hexdump to binary
xxd -r data.txt > newdata
file newdata

# 2. The first layer is gzip
mv newdata newdata.tar.gz
gunzip newdata.tar.gz
file newdata.tar

# 3. The next layer is bzip2
mv newdata.tar newdata.bz2
bunzip2 newdata.bz2
file newdata

# 4. The next layer is gzip again
mv newdata newdata.tar.gz
gunzip newdata.tar.gz
file newdata.tar

# 5. This layer is a POSIX tar archive
tar -xf newdata.tar
file data5.bin

# 6. data5.bin is another POSIX tar archive
tar -xf data5.bin
file data6.bin

# 7. data6.bin is bzip2-compressed
mv data6.bin data6.bz2
bunzip2 data6.bz2
file data6

# 8. data6 is a POSIX tar archive
tar -xf data6
file data8.bin

# 9. data8.bin is gzip-compressed
mv data8.bin data8.tar.gz
gunzip data8.tar.gz
file data8.tar

# 10. The final archive output is ASCII text
cat data8.tar
```

If a command produces a different output filename, use the filename actually shown by the command. The `file` output is the authority for identifying the next format.

### Important file-extension note

Some decompression tools expect a matching suffix. If `gunzip` or `bunzip2` reports an unknown or unsupported suffix, rename the file to the appropriate extension first. The extension does not change the data; it helps the utility recognize the format.

**Learned:** `xxd -r` reverses a hexdump; `file` identifies formats; `gunzip`, `bunzip2`, and `tar` unpack different layers.

## Level 13 → Level 14

**Concept:** SSH authentication with a private key.

This level provides an SSH private key instead of the next password. Use it to log in as `bandit14` on the same host:

```bash
ssh -i sshkey.private bandit14@localhost -p 2220
```

If SSH refuses the key because its permissions are too open:

```bash
chmod 600 sshkey.private
```

Once logged in as `bandit14`, the current-level password can be read from:

```bash
cat /etc/bandit_pass/bandit14
```

**Learned:** `ssh -i` specifies an identity (private-key) file. `localhost` means the current server.

## Level 14 → Level 15

**Concept:** Send a password to a TCP service.

The current password must be submitted to port `30000` on localhost.

```bash
nc localhost 30000
```

Paste the current level's password and press Enter. The service responds with the next password.

Alternative, if `telnet` is available:

```bash
telnet localhost 30000
```

**Learned:** `nc` (netcat) can connect to a TCP port and send input.

## Level 15 → Level 16

**Concept:** Send data over SSL/TLS.

Connect to port `30001` using OpenSSL:

```bash
openssl s_client -connect localhost:30001 -quiet
```

Paste the current password and press Enter. The service returns the next password.

If the connection remains open or displays `HEARTBEATING` / `Read R BLOCK`, try:

```bash
openssl s_client -connect localhost:30001 -quiet -ign_eof
```

**Learned:** `openssl s_client` is useful for testing TLS-enabled services. A plain `nc` connection does not perform TLS.

## Level 16 → Level 17

**Concept:** Scan ports, identify TLS services, and use a private key.

Scan the specified local port range:

```bash
nmap -sT -p 31000-32000 localhost
```

For each open port, test whether it speaks TLS:

```bash
openssl s_client -connect localhost:<port> -quiet
```

Submit the current password. Most services echo the input; the correct service returns an SSH private key.

Create a file in a temporary directory and paste the entire private key into it, including the BEGIN/END lines:

```bash
mkdir -p /tmp/<your-unique-directory>
cd /tmp/<your-unique-directory>
nano bandit17.key
```

Restrict its permissions:

```bash
chmod 600 bandit17.key
```

Use it to log in:

```bash
ssh -i bandit17.key bandit17@localhost -p 2220
```

**Correction:** Use a colon between the host and port in `openssl s_client -connect localhost:<port>`. Do not put a comma there.

**Learned:** `nmap` discovers open ports; `openssl s_client` tests TLS; SSH private keys must be protected with restrictive permissions.

## Level 17 → Level 18

**Concept:** Compare files.

There are two files, `passwords.old` and `passwords.new`. The next password is the line that changed.

```bash
diff passwords.old passwords.new
```

The changed line in the second file (`passwords.new`) contains the next password.

**Learned:** `diff` displays differences between files. The order of the filenames affects how additions and removals are shown.

## Level 18 → Level 19

**Concept:** SSH remote command and a shell that exits on login.

The `readme` file contains the next password, but the usual login shell logs you out immediately.

Run a command directly over SSH:

```bash
ssh bandit18@bandit.labs.overthewire.org -p 2220 cat readme
```

If you need an interactive shell, force a pseudo-terminal and start `/bin/sh`:

```bash
ssh -t bandit18@bandit.labs.overthewire.org -p 2220 /bin/sh
```

**Learned:** SSH can execute a remote command without starting the normal interactive login flow. `-t` requests a pseudo-terminal.

## Level 19 → Level 20

**Concept:** Set-user-ID (SUID) executable.

Inspect the provided binary and its usage:

```bash
ls -l
./bandit20-do
```

Use the binary to run a command with the privileges it provides:

```bash
./bandit20-do cat /etc/bandit_pass/bandit20
```

**Learned:** SUID programs may execute with the file owner's effective user ID. Only use this mechanism within the authorized Bandit challenge.

## Level 20 → Level 21

**Concept:** A network listener and a client that validates input.

The `suconnect` program connects to a port you specify, reads a line from that connection, and compares it with the Level 20 password. If it matches, the program returns the next password.

Open two SSH sessions as `bandit20`.

### Terminal A — start a listener

Choose an unused port, such as `1234`:

```bash
nc -l 1234
```

Keep this terminal waiting.

### Terminal B — run the setuid client

```bash
./suconnect 1234
```

When the connection is established, type the current Level 20 password into Terminal A and press Enter. The client in Terminal B should print the next password.

**Learned:** A listener waits for incoming connections; a client connects to it. The data sent over the connection is what `suconnect` validates.

## Level 21 → Level 22

**Concept:** Read cron configuration and scripts.

Cron runs commands automatically on a schedule. Inspect the configuration directory:

```bash
cd /etc/cron.d
ls -la
cat cronjob_bandit22
```

The configuration points to a script. Read it:

```bash
cat /usr/bin/cronjob_bandit22.sh
```

Follow the script to understand what it executes and where it writes the result. The script copies the password into a predictable temporary file.

Inspect the script's destination and read the resulting file from `/tmp`:

```bash
cat /tmp/<destination-name-from-script>
```

**Learned:** `/etc/cron.d` contains cron job definitions. `@reboot` means run when the system starts; five fields such as `* * * * *` represent minute, hour, day of month, month, and day of week.

## Level 22 → Level 23

**Concept:** Understand a cron script's username-based filename.

Inspect the cron entry and its script:

```bash
cat /etc/cron.d/cronjob_bandit23
cat /usr/bin/cronjob_bandit23.sh
```

The scheduled script runs as `bandit23` and creates a temporary output file whose name is the MD5 digest of the text `I am user bandit23`.

Calculate the exact digest (do not add a newline):

```bash
echo -n "I am user bandit23" | md5sum
```

The output contains a hash followed by a filename marker. Use only the hash portion as the temporary filename, then read the file:

```bash
cat /tmp/<md5-hash>
```

The result is the password for Level 23.

**Correction to my rough handwritten note:** You do not need to manually modify the system cron script or run a modified copy to obtain the result. Read the cron script, determine the username it uses, calculate the corresponding hash, and read the output file created by the scheduled job.

**Learned:** Cron jobs often run under a specific account. MD5 is used here to generate a predictable filename, not to protect the password.

---

## Command Cheat Sheet

| Command | Purpose |
|---|---|
| `pwd` | Show current directory |
| `ls -la` | List files, including hidden files, with details |
| `cat FILE` | Print a file |
| `file FILE` | Identify file type |
| `find PATH ...` | Search files by properties |
| `grep PATTERN FILE` | Find matching lines |
| `sort FILE` | Sort lines |
| `uniq -u` | Print lines that occur only once in adjacent sorted input |
| `strings FILE` | Extract printable strings |
| `base64 -d FILE` | Decode Base64 |
| `tr SET1 SET2` | Translate characters |
| `xxd -r FILE` | Convert a hex dump back to binary |
| `gunzip FILE.gz` | Decompress gzip |
| `bunzip2 FILE.bz2` | Decompress bzip2 |
| `tar -xf ARCHIVE` | Extract a tar archive |
| `diff FILE1 FILE2` | Compare files |
| `ssh -i KEY USER@HOST` | SSH using a private key |
| `chmod 600 FILE` | Allow only owner read/write |
| `nc HOST PORT` | Connect to a TCP service |
| `nmap -sT -p RANGE HOST` | TCP connect scan of a port range |
| `openssl s_client -connect HOST:PORT` | Connect to a TLS service |
| `md5sum` | Calculate an MD5 digest |

## Learning Notes

- Always check the exact spelling of a filename. Linux filenames are case-sensitive.
- Use quotes or backslashes for filenames containing spaces.
- Use `./filename` when a filename could be interpreted as an option.
- Use `file` before choosing a decompression command.
- When a command searches the whole filesystem, expect permission errors; redirect them only when they obscure useful results.
- Use temporary directories for challenge files and private keys.
- Keep private keys permission-restricted (`chmod 600`).
- Never paste your actual challenge passwords or private keys into a public repository. Record the method and command instead.
- This write-up documents the levels I have worked through. Update the progress section as I continue.

## References

- OverTheWire Bandit: https://overthewire.org/wargames/bandit/
- GitHub reference notes provided while preparing this write-up: used for level descriptions and cross-checking command flow.
