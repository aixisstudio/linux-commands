# Linux Commands

**English** | [Francais](README.fr.md) | [Espanol](README.es.md) | [Chinese](README.zh-CN.md) | [Japanese](README.ja.md) | [Russian](README.ru.md)

The command reference people actually use - organized by task, with the non-obvious invocations that save you at 2am. Not a man-page dump: every entry shows the form you will actually type.

## Files and directories

| Task | Command | Why this form |
|------|---------|---------------|
| Find files by name anywhere | `find / -name "*.log" 2>/dev/null` | stderr silenced - permission noise hides results |
| Find large files eating disk | `find / -type f -size +500M -exec ls -lh {} \; 2>/dev/null` | exec with ls shows sizes inline |
| Find files modified in last hour | `find . -type f -mmin -60` | mmin beats parsing ls output |
| Disk usage by directory, sorted | `du -h --max-depth=1 . | sort -hr` | the one-liner everyone googles |
| Which process fills the disk | `lsof +L1` | deleted-but-open files invisible to du |
| Tree view without tree | `find . -type d | sed 's/[^/]*\//  /g'` | works on barebones systems |
| Copy with progress | `rsync -avh --progress src/ dst/` | trailing slash matters: contents vs dir |
| Safe mass rename | `for f in *.jpeg; do mv "$f" "${f%.jpeg}.jpg"; done` | parameter expansion, no external tools |

## Text processing - the awk/sed/grep that matters

```
# Extract the 4th column of only the lines matching ERROR:
grep ERROR app.log | awk '{print $4}'

# Sum a column of numbers (total bytes in a log):
awk '{sum+=$10} END {print sum}' access.log

# Print lines between two patterns (a config block):
sed -n '/^\[database\]/,/^\[/p' config.ini

# Count occurrences, sorted by frequency:
grep -oE 'user_id=[0-9]+' app.log | sort | uniq -c | sort -rn | head

# Remove duplicate lines WITHOUT sorting (preserve order):
awk '!seen[$0]++' file.txt

# In-place edit with backup:
sed -i.bak 's/old-host/new-host/g' *.conf

# Everything after the last colon:
echo "a:b:c" | awk -F: '{print $NF}'
```

## Processes

| Task | Command |
|------|---------|
| What is eating CPU right now | `ps aux --sort=-%cpu \| head -10` |
| Kill by name pattern, safely | `pkill -f "python worker.py"` (check with `pgrep -af` first) |
| Full process tree of a PID | `pstree -p PID` |
| What is process N doing | `strace -p N` (the truth serum) |
| Which binary is really running | `readlink /proc/PID/exe` |
| Environment of a running process | `cat /proc/PID/environ \| tr '\0' '\n'` |

## Network

```
# Who is listening on what:
ss -tlnp                                  # TCP listeners + process
ss -ulnp                                  # UDP listeners

# Every established connection, no DNS resolution lag:
ss -tn state established

# Which process owns port 8080:
sudo lsof -i :8080

# Watch connections appear in real time:
watch -n1 'ss -tn state established'

# DNS debugging that bypasses the local resolver cache:
dig example.com @1.1.1.1 +short
dig -x 8.8.8.8                            # reverse lookup
cat /etc/resolv.conf                      # what the system actually uses

# Is it the network or the app?
curl -v --max-time 5 https://endpoint     # verbose handshake timing
mtr --report-wide target.com              # per-hop loss, better than traceroute

# Capture like a professional:
sudo tcpdump -i any -n port 443 -c 50     # no DNS resolution, 50 packets
sudo tcpdump -i eth0 -w capture.pcap      # to file for Wireshark
```

## Permissions and ownership

```
# The permission arithmetic that confuses everyone:
chmod 640 file        # owner rw, group r, other nothing
chmod u+x script.sh   # just add execute for owner - no octal needed

# Fix a whole tree correctly (dirs need x, files do not):
find . -type d -exec chmod 755 {} \;
find . -type f -exec chmod 644 {} \;

# Who owns what in this mess:
ls -la | awk '{print $3}' | sort | uniq -c

# Sticky bit for shared dirs (users delete only their own files):
chmod +t /shared
```

## System state

```
# Why is this machine slow - the 10-second triage:
uptime                # load average vs core count
free -h               # memory: look at available, not free
df -h                 # full disks cause weirdness everywhere
dmesg -T | tail -20   # hardware errors, OOM kills

# OOM killer strikes:
dmesg -T | grep -i "killed process"

# Systemd reality check:
systemctl status servicename
journalctl -u servicename --since "1 hour ago" --no-pager
journalctl -f -u servicename          # tail the logs live
systemctl list-units --failed

# Boot performance archaeology:
systemd-analyze blame | head
```

## The meta-commands

```
# The command you ran last Tuesday with "export" in it:
history | grep export
Ctrl-R then type fragments              # reverse search - learn this one

# Rerun the previous command as root:
sudo !!

# The argument of the previous command:
mkdir /tmp/test && cd !$

# Explain any command before running it:
# paste it into explainshell.com - or read: man -k keyword
```

## Honest advice

The 20 commands above the fold cover 95% of real work. The mastery is not in knowing more commands - it is in knowing what these actually do when piped together. Type them until they are muscle memory; reading references is for everything else.
