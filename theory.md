# Part 1: Signals & Process Control

## What is a Signal?

A signal is the kernel's way of tapping a process on the shoulder and saying *"something happened — deal with it."* It's asynchronous — the process can be in the middle of anything when it arrives.

```
Who can send signals:
  - You (kill command)
  - The kernel (OOM, illegal instruction, segfault)
  - Another process (if same UID or root)
  - The terminal (Ctrl+C, Ctrl+Z)
```

## The Signal Table — the ones that matter

| Signal | Number | Default action | Catchable? | When it fires |
|---|---|---|---|---|
| SIGHUP | 1 | Terminate | Yes | Terminal closed / reload config |
| SIGINT | 2 | Terminate | Yes | Ctrl+C |
| SIGQUIT | 3 | Core dump | Yes | Ctrl+\ |
| SIGKILL | 9 | Terminate | **NO** | Force kill — kernel handles it |
| SIGTERM | 15 | Terminate | Yes | Graceful shutdown request |
| SIGSTOP | 19 | Pause | **NO** | Freeze process |
| SIGCONT | 18 | Resume | Yes | Unfreeze process |
| SIGCHLD | 17 | Ignore | Yes | Child process changed state |
| SIGSEGV | 11 | Core dump | Yes | Segmentation fault |

**The critical distinction — SIGTERM vs SIGKILL:**

```
SIGTERM (15)                    SIGKILL (9)
─────────────────               ──────────────────────
→ sent to process               → sent to KERNEL
→ process can catch it          → process never sees it
→ process can clean up          → kernel rips it out immediately
→ process can ignore it!        → cannot be ignored, blocked, caught
→ try this FIRST                → last resort only
```

**Always try `kill -15` before `kill -9`.** A `kill -9` leaves temp files, locks, and sockets in dirty state. Databases especially hate it.

## How Signals Are Delivered

```
1. You run: kill -SIGTERM 1234
2. Kernel marks signal as "pending" on PID 1234's task_struct
3. Next time PID 1234 gets CPU time, kernel checks pending signals
4. If process has a handler registered → runs the handler
5. If no handler → default action (terminate, ignore, dump core)
```

## Process Groups & Sessions — why killing a parent sometimes leaves children

```
Session (one per terminal)
└── Process Group
    ├── bash (PID 100)          ← group leader
    │   └── grep (PID 101)     ← child
    │       └── awk (PID 102)  ← grandchild
    └── another group...
```

```bash
kill -TERM 100        # kills bash, but 101 and 102 may survive
kill -TERM -100       # negative PID = kill the entire process GROUP
kill -TERM 0          # kill your own process group
```

**This is why orphan processes exist** — parent dies, children keep running with PPID reassigned to PID 1 (systemd/init).

## Practical Commands

```bash
# Send signals
kill -15 <PID>          # graceful terminate
kill -9 <PID>           # force kill
kill -1 <PID>           # SIGHUP — reload config (nginx, sshd do this)
kill -STOP <PID>        # freeze a process
kill -CONT <PID>        # unfreeze it
killall nginx           # kill all processes named nginx
pkill -u bob            # kill all processes owned by user bob

# See pending/blocked signals
cat /proc/<PID>/status | grep -i sig
# SigPnd: pending signals (bitmask)
# SigBlk: blocked signals
# SigCgt: caught signals (has handler)

# Debug what a process does with signals
strace -p <PID> -e signal
```

## Classic Exam Scenario

> *"Process won't die after kill -9"*

This is a trap. `kill -9` **always works** unless the process is in **D state** (uninterruptible sleep waiting for kernel I/O). You can't kill a D-state process because it's not even in user space — it's inside a kernel function. Fix the underlying I/O problem (disk, NFS mount) and it will either complete or be killable.

```bash
ps aux | awk '$8 == "D"'    # find D-state processes
dmesg | tail -20            # look for I/O errors
ls -la /proc/<PID>/fd       # what's it waiting on?
```

---

# Part 2: systemd & Unit Files

## What systemd Actually Does

systemd is PID 1. It's the first userspace process the kernel starts. It does two things:

```
1. BOOT: starts all services in the right order (dependency graph)
2. RUNTIME: supervises services — restarts them if they crash
```

The old way (SysV init) used shell scripts that ran sequentially. systemd uses **unit files** (declarative config) and starts things in **parallel** where possible, tracking dependencies.

## The Dependency Graph

```
graphical.target
└── multi-user.target
    ├── network.target
    │   └── NetworkManager.service
    ├── sshd.service
    │   └── Wants: network.target
    ├── postgresql.service
    │   └── After: network.target
    └── nginx.service
        └── After: network.target, postgresql.service
```

systemd builds this graph from unit files and starts things in parallel where the graph allows it.

## Anatomy of a Unit File

```ini
# /etc/systemd/system/myapp.service

[Unit]
Description=My Application
After=network.target postgresql.service   # start after these
Requires=postgresql.service               # hard dependency — if pg fails, I fail
Wants=redis.service                       # soft dependency — I prefer redis, but optional

[Service]
Type=simple           # process stays in foreground (most common)
User=appuser          # run as this user, not root
WorkingDirectory=/opt/myapp
ExecStart=/opt/myapp/bin/server --port 8080
ExecReload=/bin/kill -HUP $MAINPID       # what kill -1 does
ExecStop=/bin/kill -TERM $MAINPID
Restart=on-failure    # auto-restart if it crashes
RestartSec=5          # wait 5s before restarting
StandardOutput=journal  # logs go to journald
StandardError=journal
Environment=NODE_ENV=production
EnvironmentFile=/etc/myapp/env            # or load from file

[Install]
WantedBy=multi-user.target   # enables at what target (runlevel)
```

## Service Types — this trips people up

| Type | Meaning | Use when |
|---|---|---|
| `simple` | ExecStart process IS the service | App stays in foreground |
| `forking` | Process forks and parent exits | Old-style daemons (nginx, apache default) |
| `oneshot` | Runs and exits, unit stays "active" | Setup scripts |
| `notify` | Process tells systemd when ready via sd_notify | Sophisticated daemons |
| `dbus` | Ready when D-Bus name acquired | Desktop services |

**If a service is Type=forking but set to Type=simple**, systemd thinks it failed immediately when the parent exits and keeps restarting it. This is a very common misconfiguration bug.

## Essential systemctl Commands

```bash
# Status & inspection
systemctl status nginx           # state, last logs, PID, memory
systemctl list-units             # all active units
systemctl list-units --failed    # ← run this first when something is broken
systemctl list-unit-files        # all unit files + enabled/disabled state
systemctl cat nginx              # show the actual unit file
systemctl show nginx             # all properties (verbose)
systemctl show nginx -p Restart  # single property

# Control
systemctl start nginx
systemctl stop nginx
systemctl restart nginx          # stop + start
systemctl reload nginx           # sends SIGHUP (no downtime if supported)
systemctl enable nginx           # create symlink → starts at boot
systemctl disable nginx          # remove symlink
systemctl mask nginx             # symlink to /dev/null → cannot start at all
systemctl daemon-reload          # MUST run after editing a unit file

# Dependencies
systemctl list-dependencies nginx         # what does nginx need?
systemctl list-dependencies --reverse nginx  # what needs nginx?
```

## journald — Reading Logs

```bash
journalctl -u nginx                  # all logs for nginx unit
journalctl -u nginx -f               # follow (like tail -f)
journalctl -u nginx --since "1 hour ago"
journalctl -u nginx -p err           # only errors and above
journalctl -b                        # this boot only
journalctl -b -1                     # previous boot (crash debugging!)
journalctl --disk-usage              # how much space logs take
journalctl --vacuum-time=7d          # clean logs older than 7 days
```

## Classic Exam Scenarios

**Service fails to start:**
```bash
systemctl status myapp          # read the "Active:" line and last few log lines
journalctl -u myapp -n 50       # last 50 lines of logs
systemctl cat myapp             # is the unit file correct?
# Look for: wrong path, wrong user, missing file, permission denied
```

**Service keeps restarting:**
```bash
systemctl status myapp          # shows restart count
journalctl -u myapp -p err      # what error triggers the restart?
# Common: app crashes on startup due to missing config/db connection
```

**Changes to unit file not taking effect:**
```bash
# Did you forget this?
systemctl daemon-reload
systemctl restart myapp
```

---

# Part 3: Network Troubleshooting

## The Mental Model — Layers of Failure

```
Can the process bind to the port?   ← permissions, port in use
      ↓
Is the socket actually listening?   ← ss -tulnp
      ↓
Can packets reach the machine?      ← ping, traceroute
      ↓
Can packets reach the port?         ← firewall (iptables/nftables)
      ↓
Does the app respond correctly?     ← curl, telnet, nc
```

Always work **bottom-up** from physical connectivity to application behavior.

## Socket States — what ss shows you

```
State        Meaning
─────────    ──────────────────────────────────────────
LISTEN       Waiting for incoming connections
ESTABLISHED  Active connection, data flowing
TIME_WAIT    Connection closed, waiting for stray packets (normal)
CLOSE_WAIT   Remote side closed, local app hasn't called close() yet
SYN_SENT     Trying to connect, waiting for SYN-ACK
FIN_WAIT     Local side closed, waiting for remote
```

**CLOSE_WAIT accumulation** is a classic bug — your app isn't closing connections properly. You'll see thousands of CLOSE_WAIT sockets → eventual fd exhaustion.

## The Essential Network Commands

```bash
# What's listening?
ss -tulnp                  # t=TCP u=UDP l=listening n=numeric p=process
# output:
# Netid  State   Recv-Q Send-Q  Local Address:Port   Peer Address:Port  Process
# tcp    LISTEN  0      128     0.0.0.0:80            0.0.0.0:*         nginx

# All connections
ss -tp                     # established TCP + process info
ss -s                      # summary statistics

# Who owns a port
lsof -i :80
lsof -i :80 -i :443        # multiple ports

# Test connectivity
ping <host>                # ICMP — is it reachable at all?
traceroute <host>          # where does the path break?
curl -v http://host:port   # full HTTP transaction, verbose
nc -zv host port           # TCP connect test (no data)
telnet host port           # interactive TCP test

# DNS
dig google.com             # full DNS query with timing
dig @8.8.8.8 google.com   # query specific resolver
nslookup google.com        # simpler alternative
cat /etc/resolv.conf       # what DNS servers am I using?
cat /etc/hosts             # local overrides

# Routing
ip route show              # routing table
ip route get 8.8.8.8       # which interface/gateway for this destination?

# Interface info
ip addr show               # all interfaces + IPs
ip link show               # link state (UP/DOWN)
```

## Firewall — iptables vs nftables

Most modern distros use **nftables** now, but iptables is still everywhere.

```bash
# iptables
iptables -L -n -v           # list all rules, numeric, with counters
iptables -L INPUT -n -v     # just the INPUT chain
iptables -L --line-numbers  # show rule numbers (for deletion)

# nftables
nft list ruleset
nft list table inet filter

# firewalld (RHEL/CentOS wrapper)
firewall-cmd --list-all
firewall-cmd --list-ports
firewall-cmd --add-port=8080/tcp --permanent
firewall-cmd --reload
```

**The packet journey through iptables:**
```
Incoming packet
     ↓
  PREROUTING (NAT: DNAT happens here)
     ↓
  Is destination local?
  ├─ YES → INPUT → local process
  └─ NO  → FORWARD → POSTROUTING → out
                          ↑
            Outgoing from local process → OUTPUT → POSTROUTING
```

## Classic Exam Scenarios

**"Connection refused" on port 80:**
```bash
ss -tulnp | grep :80        # is nginx even listening?
systemctl status nginx      # is it running?
curl -v localhost:80        # try locally first
iptables -L INPUT -n -v     # is firewall blocking it?
```

**"Connection timed out" (hangs forever):**
```bash
# Refused = port reached, nothing listening
# Timeout = firewall dropping packets silently
ping <host>                 # can I reach the machine?
traceroute <host>           # where does it stop?
iptables -L -n -v           # is there a DROP rule?
```

**App can't connect to database:**
```bash
ss -tulnp | grep 5432       # is postgres listening?
ss -tulnp | grep -v 127     # is it only on localhost? (common!)
# postgres default: listens on 127.0.0.1 only
# need listen_addresses = '*' in postgresql.conf + pg_hba.conf entry
nc -zv dbhost 5432          # can I even reach it?
```

**Too many open connections / fd exhaustion:**
```bash
ss -s                        # total connection counts
cat /proc/sys/net/core/somaxconn    # max listen backlog
ulimit -n                    # max FDs for current shell
cat /proc/<PID>/limits       # limits for a specific process
cat /etc/security/limits.conf       # system-wide limits
```

---

# Part 4: Disk I/O & Storage

## The Stack — from file to physical disk

```
Your app calls: write("data")
      ↓
glibc buffers it (stdio buffer)
      ↓
write() syscall → kernel
      ↓
Page Cache (RAM) ← kernel writes here first, returns immediately
      ↓
Writeback thread flushes dirty pages to disk (async)
      ↓
I/O scheduler queues requests
      ↓
Block device driver
      ↓
Physical disk / SSD / RAID / LVM / network storage
```

**This is why writes are fast** — the kernel lies to you, says "done" once it's in RAM. The `sync` / `fsync()` syscall forces it all the way to physical disk.

## Filesystem Concepts

```
File on disk:
┌────────────────────────────────────┐
│ inode (metadata)                   │
│   - size, permissions, timestamps  │
│   - owner UID/GID                  │
│   - pointer to data blocks         │
│   NOT the filename!                │
└──────────────┬─────────────────────┘
               │
┌──────────────▼─────────────────────┐
│ directory entry                    │
│   "nginx.conf" → inode #48291      │  ← this is the filename
└────────────────────────────────────┘
               │
┌──────────────▼─────────────────────┐
│ data blocks (actual content)       │
└────────────────────────────────────┘
```

**Why this matters:**
- `rm` removes the directory entry, not the inode — if a process has the file open (FD), the inode + data survive until FD is closed → "deleted file still using disk space" bug
- Hard links = multiple directory entries pointing to same inode
- Symlinks = a file whose content is another path

## Essential Disk Commands

```bash
# Space usage
df -h                        # filesystem usage (inodes + blocks)
df -ih                       # inode usage ← often forgotten!
du -sh /var/log/*            # size of each item
du -sh * | sort -h           # sorted, find the big ones
ncdu /                       # interactive disk usage browser

# I/O activity (live)
iostat -x 1                  # per-device I/O stats, 1 second interval
# Key columns:
# %util — how busy the device is (100% = saturated)
# await — average I/O wait time in ms (>20ms = slow)
# r/s w/s — reads and writes per second

iotop                        # per-process I/O (like top but for disk)
iotop -o                     # only show processes doing I/O now

# What's using a mount / file
lsof /mnt/data               # who has files open here?
fuser -m /mnt/data           # PIDs using this filesystem

# Filesystem check & info
mount | column -t            # all mounted filesystems
cat /proc/mounts             # same, from kernel
tune2fs -l /dev/sda1         # ext4 filesystem info
xfs_info /dev/sda1           # xfs filesystem info
dmesg | grep -i 'error\|EXT4\|XFS\|I/O error'   # disk errors in kernel log
```

## LVM — Logical Volume Manager

```
Physical disks (/dev/sda, /dev/sdb)
         ↓
Physical Volumes (PV) — pvcreate
         ↓
Volume Group (VG) — vgcreate  ← pool of all space
         ↓
Logical Volumes (LV) — lvcreate  ← these get formatted + mounted
         ↓
Filesystem (ext4, xfs...)
         ↓
Mount point (/var, /home, /data...)
```

```bash
pvs                          # physical volumes
vgs                          # volume groups (total/free space)
lvs                          # logical volumes
lvdisplay /dev/vgname/lvname # detailed info

# Extend a logical volume (online, no downtime on xfs/ext4)
lvextend -L +10G /dev/vgdata/lvol0          # add 10G
resize2fs /dev/vgdata/lvol0                 # ext4: resize filesystem
xfs_growfs /mountpoint                      # xfs: resize filesystem

# If VG is full, add a disk first
pvcreate /dev/sdb
vgextend vgdata /dev/sdb
# now you have space to lvextend
```

## Classic Exam Scenarios

**"Disk full" but df shows space:**
```bash
df -ih                       # check INODE usage — might be 100% inodes
# Inodes are fixed at format time. Millions of tiny files exhaust inodes.
find / -xdev -printf '%h\n' | sort | uniq -c | sort -rn | head
# finds directories with most files
```

**"Disk full" but du doesn't add up to df:**
```bash
lsof | grep deleted          # deleted files still held open by processes
# restart those processes to free the space
```

**Service slow, high iowait:**
```bash
iostat -x 1                  # which device? what %util and await?
iotop -o                     # which process is doing the I/O?
# If it's legitimate (backup, build): nice/ionice it
ionice -c 3 -p <PID>         # set to idle I/O class
```

**Can't unmount a filesystem:**
```bash
lsof /mnt/data               # find processes with open files
fuser -km /mnt/data          # kill them all and unmount (nuclear option)
```

---

# The Full Troubleshooting Flowchart

When you sit down at an exam problem, run through this:

```
1. READ THE ERROR first. Don't just start running commands.
   What does it say? Permission? Not found? Timeout? No space?

2. IS THE SERVICE RUNNING?
   → systemctl status <service>
   → ps aux | grep <name>

3. WHAT STATE IS THE PROCESS IN?
   → D-state = I/O hang → check disk/NFS
   → Z-state = zombie → check parent process

4. WHAT DOES THE LOG SAY?
   → journalctl -u <service> -n 100
   → tail /var/log/<service>/<logfile>

5. IS IT A RESOURCE PROBLEM?
   → CPU: top (look at load avg vs core count)
   → RAM: free -h, dmesg | grep oom
   → DISK: df -h, df -ih, iostat -x 1
   → FDs: lsof -p <PID> | wc -l

6. IS IT A NETWORK PROBLEM?
   → ss -tulnp (is it listening?)
   → nc / curl (can I reach it?)
   → iptables -L (is firewall blocking?)
   → dig / cat /etc/resolv.conf (DNS?)

7. WHAT FILES/SOCKETS DOES IT HAVE OPEN?
   → lsof -p <PID>
   → ls /proc/<PID>/fd

8. WATCH IT LIVE with strace
   → strace -p <PID> -e trace=open,read,write,connect,socket
   → This shows you EXACTLY what syscall is failing and why
```

`strace` is your final answer when everything else fails. The kernel doesn't lie — if the process is getting `ENOENT`, `EACCES`, or `ECONNREFUSED` on a syscall, strace will show you exactly which file, path, or socket triggered it.
