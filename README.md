*This project has been created as part of the 42 curriculum by hbani-at.*

# Born2beroot

> Build a small, secure Linux server from scratch, and be able to explain every part of it.

Born2beroot is a system administration project from the 42 Common Core. There is no program to write apart from one Bash script. The work is to install a minimal server in a virtual machine, encrypt its disk, lock it down, and defend every choice in front of an evaluator.

This README is my write-up of the project: the concepts behind it, the configuration step by step, and what to know for the defense.

| Item | What I used |
|------|-------------|
| Operating system | Debian (stable), no graphical interface |
| Hypervisor | VirtualBox |
| Storage | LVM inside a LUKS-encrypted partition, partitioned manually |
| Remote access | OpenSSH on port 4242 |
| Firewall | UFW |
| Mandatory access control | AppArmor |
| Password rules | `login.defs`, `chage`, `pam_pwquality` |
| Monitoring | Bash, `wall` and cron |
| Subject | Version 4, included as [`born2beroot.pdf`](born2beroot.pdf) |

Wherever you see `your_login`, replace it with your own 42 login.

---

## Table of Contents

**[Part 1: The project](#part-1-the-project)**
- [What the subject asks for](#what-the-subject-asks-for)
- [What gives you a 0](#what-gives-you-a-0)
- [How the pieces fit together](#how-the-pieces-fit-together)

**[Part 2: Concepts](#part-2-concepts)**
- [Virtualization](#virtualization)
- [Hypervisors](#hypervisors)
- [Linux and Debian](#linux-and-debian)
- [apt and aptitude](#apt-and-aptitude)
- [Disks, partitions and filesystems](#disks-partitions-and-filesystems)
- [LVM](#lvm)
- [Encryption and LUKS](#encryption-and-luks)

**[Part 3: Building the server](#part-3-building-the-server)**
- [Step 1: Create the virtual machine](#step-1-create-the-virtual-machine)
- [Step 2: Install Debian with encrypted LVM](#step-2-install-debian-with-encrypted-lvm)
- [Step 3: First boot, packages and groups](#step-3-first-boot-packages-and-groups)
- [Step 4: Hostname](#step-4-hostname)
- [Step 5: sudo](#step-5-sudo)
- [Step 6: SSH](#step-6-ssh)
- [Step 7: Firewall (UFW)](#step-7-firewall-ufw)
- [Step 8: AppArmor](#step-8-apparmor)
- [Step 9: Password policy](#step-9-password-policy)
- [Step 10: monitoring.sh](#step-10-monitoringsh)
- [Step 11: Cron](#step-11-cron)
- [Step 12: signature.txt](#step-12-signaturetxt)

**[Part 4: The defense](#part-4-the-defense)**
- [Checklist](#checklist)
- [Tasks you do live](#tasks-you-do-live)
- [Questions and answers](#questions-and-answers)

**[Part 5: Reference](#part-5-reference)**
- [Users and groups](#users-and-groups)
- [Important files](#important-files)
- [Command cheat sheet](#command-cheat-sheet)
- [Troubleshooting](#troubleshooting)
- [Resources](#resources)

---

# Part 1: The project

## What the subject asks for

Every mandatory requirement, and where it is covered:

| Area | Requirement | Where |
|------|-------------|-------|
| Machine | Runs in VirtualBox (UTM only if VirtualBox can't be used), no snapshots | [Step 1](#step-1-create-the-virtual-machine) |
| System | Latest stable Debian, minimum of services, no graphical server | [Step 2](#step-2-install-debian-with-encrypted-lvm) |
| Storage | At least 2 encrypted partitions using LVM | [Step 2](#step-2-install-debian-with-encrypted-lvm) |
| Users | Besides root, a user named after your login, in the groups `user42` and `sudo` | [Step 3](#step-3-first-boot-packages-and-groups) |
| Hostname | Your login followed by `42`, for example `wil42` | [Step 4](#step-4-hostname) |
| sudo | 3 attempts, custom error message, input and output logged in `/var/log/sudo/`, TTY required, restricted paths | [Step 5](#step-5-sudo) |
| SSH | Runs on port 4242, root cannot log in | [Step 6](#step-6-ssh) |
| Firewall | UFW active at boot, only port 4242 open | [Step 7](#step-7-firewall-ufw) |
| AppArmor | Running at startup | [Step 8](#step-8-apparmor) |
| Passwords | Expiry rules and complexity rules, applied to root too | [Step 9](#step-9-password-policy) |
| Monitoring | `monitoring.sh`, written in Bash, shown on all terminals at startup and every 10 minutes, with no visible errors | [Steps 10](#step-10-monitoringsh) and [11](#step-11-cron) |
| Submission | `signature.txt` at the root of the repository, holding the SHA-1 of the virtual disk | [Step 12](#step-12-signaturetxt) |

## What gives you a 0

The subject is explicit about these:

- **A graphical server is installed** (X.org or any equivalent).
- **A snapshot exists** when the evaluation starts.
- **The signature doesn't match** the virtual disk.

Also, never push the virtual machine itself to the repository. It is forbidden: only its signature goes there.

## How the pieces fit together

```
 Your computer (host)
 └── VirtualBox (hypervisor)
     └── Virtual disk (.vdi file)  ──── its SHA-1 goes in signature.txt
         └── Debian (guest)
             ├── Storage:   LUKS encryption → LVM → /, /home, /var, /srv, /tmp, /var/log, swap
             ├── Network:   UFW → only port 4242 → SSH → no root login
             ├── Identity:  users, groups, PAM password rules, sudo
             ├── Programs:  confined by AppArmor profiles
             └── Automation: cron → monitoring.sh → wall
```

Each security layer covers a different risk:

| If this happens | This is what helps |
|-----------------|--------------------|
| Someone steals the disk | LUKS encryption |
| Someone scans the machine for open services | UFW |
| Someone tries to log in as `root` over the network | SSH refuses root |
| Someone guesses passwords | The password policy |
| Someone with admin rights makes a mistake or misuses them | sudo rules and logs |
| A program with a profile gets hacked | AppArmor limits what it can touch |

---

# Part 2: Concepts

## Virtualization

### What it is

Virtualization uses software to split one physical computer into several **virtual machines (VMs)**. Each VM has its own virtual CPU, memory, disk and network card, runs its own operating system, and behaves like a separate computer.

Think of an apartment building. Everyone shares the same structure, but each apartment has its own door, furniture and residents.

```
              Physical computer
         CPU • RAM • Disk • Network
                     │
                     ▼
                Hypervisor
                     │
         ┌───────────┼───────────┐
         ▼           ▼           ▼
     Debian VM   Ubuntu VM   Windows VM
```

Two words you will use all the time:

- **Host**: the real computer and its operating system.
- **Guest**: the operating system inside the VM. Here, Debian.

### Why it was invented

The idea goes back to IBM mainframes in the 1960s. On ordinary servers, companies used to give each application its own physical machine, because that was the reliable way to do it. The database had one, the website had another, the mail server had a third. Most of them sat idle most of the time but still needed space, power, cooling and maintenance.

With virtualization, those servers become VMs sharing the same hardware. This is also what makes cloud computing possible: when you rent a cloud server, you usually get a VM.

### What you gain

| Benefit | What it means |
|---------|---------------|
| Better use of hardware | Several systems share one machine instead of leaving it idle |
| Lower cost | Fewer machines to buy, power, cool and maintain |
| Isolation | If one VM crashes or is compromised, the others are separated from it |
| Fast setup | Creating or cloning a VM is much quicker than installing a physical server |
| Portability | A VM is a set of files, so it can be copied or moved |
| Safe testing | You can break the guest without touching your own system |

VMs can also be saved with **snapshots**, which record their state so you can go back to it. They are useful in general, but **this project forbids them**.

### What a VM is made of

| Virtual part | What it really is |
|--------------|-------------------|
| vCPU | Time on the host's CPU |
| RAM | Memory reserved from the host |
| Disk | A file on the host |
| Network card | A software network adapter |
| BIOS/UEFI | Virtual firmware that starts the VM |

The disk file's format depends on the software: `.vdi` for VirtualBox, `.qcow2` for QEMU and UTM, `.vmdk` for VMware. The guest doesn't know the difference. Debian just sees a disk called `/dev/sda`.

### How the VM boots

```
Virtual BIOS/UEFI
      ↓
GRUB (bootloader), read from the disk
      ↓
Linux kernel and initramfs, loaded from /boot
      ↓
LUKS passphrase prompt → disk unlocked → LVM volumes appear
      ↓
systemd starts the services: AppArmor, UFW, SSH, cron...
      ↓
Login prompt
```

This explains why `/boot` isn't encrypted in this setup. The kernel and the small system that asks for the passphrase must be readable **before** the disk is unlocked.

### Virtualization, emulation and containers

These three get mixed up often:

| | What it does | Speed |
|---|---|---|
| **Virtualization** | Runs a full OS made for the **same** CPU architecture. Most instructions run directly on the real CPU | Close to native |
| **Emulation** | Imitates a **different** CPU, translating its instructions in software | Much slower |
| **Containers** | Don't run a full OS. They share the host's kernel and package only the application and its dependencies | Lightest |

*Sources: [IBM: What is virtualization?](https://www.ibm.com/think/topics/virtualization), [VMware: Bare-metal hypervisor](https://www.vmware.com/topics/bare-metal-hypervisor)*

## Hypervisors

A **hypervisor**, or Virtual Machine Monitor (VMM), is the software that creates and runs VMs. It gives each VM its share of CPU, memory and storage, and keeps VMs from interfering with each other.

Without it, several operating systems on one machine would all try to control the same hardware at the same time.

### Type 1 and Type 2

```
     Type 1 (bare-metal)              Type 2 (hosted)

  ┌──────┐ ┌──────┐ ┌──────┐      ┌──────┐ ┌──────┐
  │  VM  │ │  VM  │ │  VM  │      │  VM  │ │  VM  │
  └──────┘ └──────┘ └──────┘      └──────┘ └──────┘
  ┌────────────────────────┐      ┌───────────────┐
  │       Hypervisor       │      │  Hypervisor   │  ← a normal application
  └────────────────────────┘      ├───────────────┤
  ┌────────────────────────┐      │    Host OS    │
  │        Hardware        │      ├───────────────┤
  └────────────────────────┘      │   Hardware    │
                                  └───────────────┘
```

| | Type 1 (bare-metal) | Type 2 (hosted) |
|---|---|---|
| Runs on | The hardware directly | An existing operating system |
| Performance | Better, with no OS in between | Some overhead, because requests go through the host OS |
| Security | Smaller attack surface | If the host OS is compromised, its VMs are exposed too |
| Setup | More complex, often managed from another machine | Installed like any program |
| Typical use | Data centers and cloud | Personal computers, development, testing |
| Examples | VMware ESXi, Xen, Microsoft Hyper-V | **VirtualBox**, VMware Workstation, Parallels Desktop |

VirtualBox is Type 2: it runs as an application on your normal system. That suits this project, where ease of use matters more than getting the most performance.

### KVM

**KVM (Kernel-based Virtual Machine)** is part of the Linux kernel and has been since 2007. It lets Linux itself act as a hypervisor, and each VM runs as a regular Linux process scheduled by the kernel.

It's often used to test whether you understand the two types, because it doesn't fit neatly. It works inside a full operating system, like Type 2, but at kernel level with direct access to the hardware, like Type 1. IBM and VMware both list it as Type 1.

### Hardware support

Modern CPUs have built-in features for virtualization: **VT-x** on Intel and **AMD-V** on AMD. They let the guest's code run directly on the processor while staying isolated. If VirtualBox refuses to start a 64-bit VM, check that this is enabled in your computer's BIOS/UEFI.

*Sources: [IBM: What are hypervisors?](https://www.ibm.com/think/topics/hypervisors), [Red Hat: What is KVM?](https://www.redhat.com/en/topics/virtualization/what-is-KVM), [VMware: Bare-metal hypervisor](https://www.vmware.com/topics/bare-metal-hypervisor)*

## Linux and Debian

### What an operating system does

An operating system sits between programs and hardware. It manages processes, memory, storage, users, permissions, networking and devices, so that programs don't each have to do it themselves.

### Kernel and distribution

Strictly speaking, **Linux is a kernel**: the core that talks to the hardware, schedules processes, manages memory and provides system calls. On its own, it isn't a usable system.

A **distribution** adds everything else: an installer, a package manager, a shell, the GNU tools, an init system and software repositories.

```
  Applications       ssh, bash, nano...
  System tools       GNU utilities, systemd, apt
  Kernel             Linux
  Hardware           CPU, RAM, disk, network
```

### Why Debian

Debian was started in 1993 by Ian Murdock and is developed by a worldwide community of volunteers. It puts stability ahead of having the newest versions.

I chose it because:

- The subject highly recommends it if you're new to system administration.
- The stable release is predictable, which is what you want on a server.
- It is very well documented, with a large community.
- It works well in VirtualBox.
- AppArmor is enabled by default, and UFW is one `apt install` away.

Debian has three main branches: **stable** (released and supported), **testing** (the next release in preparation) and **unstable** (active development). The subject only accepts stable.

## apt and aptitude

A **package manager** installs, updates and removes software from trusted repositories, and takes care of **dependencies**: the other packages a program needs.

On Debian there are layers:

```
  apt / aptitude     find packages, resolve dependencies, download them
        ↓
      dpkg           installs the actual .deb files
```

`dpkg` handles a single `.deb` file and doesn't fetch missing dependencies. That is the job of `apt` and `aptitude`.

| | apt | aptitude |
|---|---|---|
| Installed by default | Yes | No, needs `apt install aptitude` |
| Interface | Command line | Command line **and** a text-based visual interface |
| When packages conflict | Reports the problem, and often leaves it to you | Suggests solutions you can choose from |
| Best for | Everyday use, and what most documentation uses | Browsing packages, untangling difficult dependencies |

I used `apt`. It is already there, it does everything this project needs, and installing a second package manager would go against the subject's "minimum of services" idea.

You will also see `apt-get`. It is the older command, and its output is kept stable so scripts can rely on it. `apt` is the friendlier version for people typing in a terminal.

*Source: [Packagecloud: apt vs aptitude](https://blog.packagecloud.io/know-the-difference-between-apt-and-aptitude/)*

## Disks, partitions and filesystems

### Why split a disk

A partition is a section of a disk that the system treats as separate. Splitting a disk limits damage. If logs fill up `/var`, for example, `/` still has space and the system keeps running.

### Partition tables: MBR and GPT

The **partition table** records where each partition starts and ends.

| | MBR | GPT |
|---|---|---|
| Age | Introduced in 1983 | Newer, part of the UEFI standard |
| Largest disk | About 2 TB | Far larger than any current disk |
| Partitions | 4 primary | 128 by default, with no need for tricks |
| Backup copy of the table | No | Yes, at the end of the disk |

### Primary, extended and logical partitions

MBR only has room for **four** entries. To get around that, one of them can be an **extended** partition: a container that holds as many **logical** partitions as you need.

```
MBR disk
├── sda1   primary       /boot
├── sda2   extended      (container, holds no data itself)
└── sda5   logical       lives inside sda2
```

| | Primary | Logical |
|---|---|---|
| Where it's listed | In the partition table itself | Inside the extended partition |
| Limit on MBR | 4, or 3 plus one extended | Many |
| Storing data | No difference | No difference |

**This explains the strange numbering in `lsblk`.** Numbers 1 to 4 are reserved for primary and extended partitions, so the first logical partition is always `sda5`. And `sda2` shows a size of only `1K` because it's just the container.

With GPT, none of this is needed: there are no extended or logical partitions.

### Filesystems and mount points

A new partition is just empty space. It needs a **filesystem** to organize files. Debian uses **ext4** by default. It keeps a journal of changes, which helps it recover after a crash.

**Swap** isn't a filesystem. It's disk space the kernel can use when memory runs low, by moving rarely used memory pages there.

Linux has no drive letters. Each filesystem is attached to a directory, called its **mount point**:

| Mount point | What it holds |
|-------------|---------------|
| `/` | The root of the whole system |
| `/boot` | The kernel, the initramfs and GRUB's files |
| `/home` | Users' personal files |
| `/var` | Data that changes: logs, caches, databases |
| `/srv` | Data served by the machine, such as websites |
| `/tmp` | Temporary files |
| `[SWAP]` | Not a directory: it's used by the kernel |

*Source: [EaseUS: Logical vs primary partition](https://www.easeus.com/partition-master/logical-vs-primary.html)*

## LVM

### The problem it solves

Normal partitions have a fixed size. If `/home` is full while `/var` is almost empty, `/home` can't simply borrow the space. Resizing partitions is slow and risky, because they sit one after another on the disk.

**LVM (Logical Volume Manager)** adds a layer between the disk and the filesystems. You put your storage in one pool and take pieces from it, and those pieces can be resized later.

### The three layers

```
 Disks or partitions        /dev/sda5       /dev/sdb
                                │               │
 1. Physical Volumes (PV)      PV              PV
                                └───────┬───────┘
 2. Volume Group (VG)            one storage pool
                                        │
                        ┌───────────────┼───────────────┐
 3. Logical Volumes    root            home            swap
    (LV)                │               │               │
 Filesystem            ext4            ext4            swap
 Mount point            /              /home          [SWAP]
```

1. **Physical Volume (PV)**: a disk or partition prepared for LVM. It's the raw material.
2. **Volume Group (VG)**: one or more PVs combined into a single pool. You can add a disk to it later.
3. **Logical Volume (LV)**: a piece of the pool that you format and mount like a partition.

A simple way to remember it: a VG plays the role of the disk, and an LV plays the role of the partition.

### How it works underneath

LVM cuts PVs into small blocks called **extents**, 4 MB by default. An LV is a list of extents, and they don't need to be next to each other on the disk. That's why growing an LV is easy: LVM just adds more extents to its list.

The kernel's **device mapper** then presents each LV as a normal block device under `/dev/mapper/`. LUKS uses the device mapper too, which is why both show up there.

### Partitions compared with LVM

| | Partitions | LVM |
|---|---|---|
| Resizing | Difficult | Easy. ext4 can even grow while mounted |
| Using several disks as one | No | Yes |
| Snapshots of a volume | No | Yes |
| Complexity | Simple | One more layer to understand |

LVM snapshots belong to the guest's storage. They are not the VirtualBox snapshots that the subject forbids.

### What it looks like in this project

I partitioned the disk manually, to get separate volumes for the directories that tend to grow or that deserve isolation. This is the layout, as shown by `lsblk` (the sizes are the subject's example):

```
NAME                      MAJ:MIN RM  SIZE RO TYPE  MOUNTPOINT
sda                         8:0    0 30.8G  0 disk
├─sda1                      8:1    0  500M  0 part  /boot
├─sda2                      8:2    0    1K  0 part
└─sda5                      8:5    0 30.3G  0 part
  └─sda5_crypt            254:0    0 30.3G  0 crypt
    ├─LVMGroup-root       254:1    0   10G  0 lvm   /
    ├─LVMGroup-swap       254:2    0  2.3G  0 lvm   [SWAP]
    ├─LVMGroup-home       254:3    0    5G  0 lvm   /home
    ├─LVMGroup-var        254:4    0    3G  0 lvm   /var
    ├─LVMGroup-srv        254:5    0    3G  0 lvm   /srv
    ├─LVMGroup-tmp        254:6    0    3G  0 lvm   /tmp
    └─LVMGroup-var--log   254:7    0    4G  0 lvm   /var/log
```

How to read it:

- `sda1` is `/boot`, the only part that isn't encrypted.
- `sda2` is the extended partition, and `sda5` is the logical partition inside it.
- `sda5_crypt` is `sda5` once LUKS has unlocked it.
- The `lvm` lines are logical volumes inside the encrypted space. That's how the "at least 2 encrypted partitions using LVM" rule is met.
- `LVMGroup-var--log` means volume `var-log` in group `LVMGroup`. The device mapper doubles any dash that belongs to a name, so it isn't confused with the separator.

Why these directories get their own volume:

| Volume | Reason |
|--------|--------|
| `/home` | Users can't fill up the system, and their files stay separate from it |
| `/var` | Caches and databases grow over time |
| `/var/log` | Runaway logs can't fill the rest of `/var` |
| `/tmp` | Any program can write there, so it's kept contained |
| `/srv` | Data served by the machine is separate from the system |

The sizes are only an example. You are expected to choose sizes that make sense for your disk.

### LVM commands

The names follow a pattern: `pv`, `vg` or `lv`, followed by the action.

```bash
# Look (safe)
sudo pvs                # physical volumes, short
sudo vgs                # volume groups, short
sudo lvs                # logical volumes, short
sudo pvdisplay          # the same, in detail
sudo vgdisplay
sudo lvdisplay
```

You don't need the next ones for this project, because the installer does it all. They do help to show that you know what happened. **They modify disks**, so only try them on a spare virtual disk:

```bash
sudo pvcreate /dev/sdb                 # prepare a disk
sudo vgcreate my_vg /dev/sdb           # create a pool from it
sudo lvcreate -L 2G -n my_lv my_vg     # take 2 GB from the pool
sudo mkfs.ext4 /dev/my_vg/my_lv        # format it
sudo mount /dev/my_vg/my_lv /mnt       # use it

sudo lvresize -L +1G my_vg/my_lv       # grow the volume...
sudo resize2fs /dev/my_vg/my_lv        # ...then the filesystem inside it
```

*Sources: [Linux Handbook: LVM guide](https://linuxhandbook.com/lvm-guide/), [Wikipedia: Logical Volume Manager](https://en.wikipedia.org/wiki/Logical_Volume_Manager_(Linux))*

## Encryption and LUKS

### Symmetric and asymmetric encryption

Encryption turns readable data into something useless without the right key.

| | Symmetric | Asymmetric |
|---|---|---|
| Keys | One shared key, for both encrypting and decrypting | A pair: a public key you can share and a private key you never do |
| Speed | Fast | Slow |
| Good for | Large amounts of data | Proving identity, agreeing on a key |
| Examples | AES, ChaCha20 | RSA, ECDSA, Ed25519 |
| In this project | LUKS, and the content of SSH sessions | SSH host keys, user keys and key exchange |

The weak point of symmetric encryption is sharing the key safely. Asymmetric techniques solve that, but they are slow. SSH combines them: asymmetric to begin, symmetric for the rest.

### What LUKS is

**LUKS (Linux Unified Key Setup)** is the standard format for disk encryption on Linux. It isn't the encryption algorithm. The data is encrypted by an algorithm such as AES, inside the kernel (`dm-crypt`). LUKS defines how the keys and settings are stored, and the `cryptsetup` command manages them.

### How it works

Your passphrase does **not** encrypt the disk directly:

```
 your passphrase
        │   slow key derivation, to make guessing expensive
        ▼
 unlocks a key slot in the LUKS header
        │
        ▼
 master key
        │
        ▼
 decrypts the data, block by block, as it is read
```

```
┌──────────────────────────────┐
│ LUKS header                  │
│   settings (cipher, sizes)   │
│   key slot 0   ← passphrase  │
│   key slot 1   (free)        │
│   ...                        │
├──────────────────────────────┤
│ Encrypted data               │
│   here: the whole LVM group  │
└──────────────────────────────┘
```

Because the passphrase only protects the master key:

- You can change the passphrase without encrypting the whole disk again.
- Several passphrases can open the same disk, one per key slot. LUKS1 has 8 slots, and LUKS2, the current version, supports up to 32.
- You can revoke one passphrase by clearing its slot.

It also means the header is precious. If it's destroyed, the data is lost even if you know the passphrase.

### What it protects, and what it doesn't

LUKS protects **data at rest**. Someone who steals the disk, or copies your `.vdi` file, can't read it without the passphrase.

Once the machine is running and unlocked, the data is readable by the system. At that point it's up to the firewall, SSH, permissions and passwords.

### Why LVM is inside LUKS

The order here is **LUKS first, LVM inside it**. One passphrase unlocks everything, including swap, and even the names and sizes of the volumes are hidden. Swap matters because it can contain pieces of memory, including secrets.

### Checking the encryption

```bash
lsblk                                  # look for the "crypt" type
sudo cryptsetup status sda5_crypt      # cipher, key size, device
sudo cryptsetup luksDump /dev/sda5     # header: version and key slots
cat /etc/crypttab                      # encrypted devices opened at boot
```

---

# Part 3: Building the server

The order matters in a few places, so follow the steps from top to bottom. Each one explains the idea, gives the configuration, and ends with a check.

Commands without `sudo` are run as root, before sudo is configured.

## Step 1: Create the virtual machine

You need VirtualBox and the Debian **netinst** image from [debian.org](https://www.debian.org/). It's small, and downloads the rest during installation.

In VirtualBox, click **New**:

| Setting | Value |
|---------|-------|
| Name | `Born2beroot` (this also names the folder and disk file) |
| Type / version | Linux / Debian (64-bit) |
| Memory | 1024 MB is enough without a graphical interface |
| Disk | VDI, dynamically allocated, about 30 GB for the layout below. The file only takes the space that is really used |

If VirtualBox offers an **unattended installation**, skip it. You need to make the choices yourself.

### Port forwarding

By default the VM is behind **NAT**: it can reach the internet, but your host can't reach it. To use SSH from your computer you need a forwarding rule.

**Settings → Network → Adapter 1 (NAT) → Port Forwarding**, then add:

| Name | Protocol | Host port | Guest port |
|------|----------|-----------|------------|
| ssh | TCP | 4242 | 4242 |

Leave the IP fields empty. Connections to port 4242 on your computer now go to port 4242 in the VM. If 4242 is already used on your computer, choose another **host** port. The guest port has to stay 4242.

> **Don't take snapshots at any point.** If you want a safety copy, shut down the VM and copy its folder.

## Step 2: Install Debian with encrypted LVM

Boot the VM with the ISO and choose **Install**, not "Graphical install". (That option only changes how the installer looks, but the text version is lighter.)

### Basic answers

1. Choose the language, location and keyboard.
2. **Hostname**: `your_login42`.
3. **Domain name**: leave it empty.
4. **Root password**: set one. The subject needs a root account with a password. If you leave it empty, Debian disables the root account and installs sudo instead.
5. **New user**: use your 42 login as the username.

Choose passwords that already follow the [password policy](#step-9-password-policy), even though you'll have to change them later.

### Manual partitioning

Choose **Manual** when the installer reaches the disk. The work goes from the outside in: partitions, then encryption, then LVM, then filesystems.

**1. Create the partition table**

Select the virtual disk (`sda`) and confirm that you want a new, empty partition table.

**2. Create `/boot`**

Select the free space, then **Create a new partition**:

| Setting | Value |
|---------|-------|
| Size | `500 MB` |
| Type | Primary |
| Location | Beginning |
| Mount point | `/boot` |

Finish with **Done setting up the partition**.

**3. Create the partition that will be encrypted**

Select the remaining free space, then **Create a new partition**:

| Setting | Value |
|---------|-------|
| Size | `max` |
| Type | Logical |
| Mount point | Do not mount it |

This is what becomes `sda5`.

**4. Encrypt it**

1. Choose **Configure encrypted volumes** and accept writing the changes.
2. Choose **Create encrypted volumes** and select `/dev/sda5`. Leave `/dev/sda1` (`/boot`) out.
3. Keep the default settings, choose **Done setting up the partition**, then **Finish**.
4. The installer overwrites the partition with random data. This hides how much of the disk is really used. It can take a while, and you can cancel it on a test VM.
5. Enter the **encryption passphrase**. You'll type it at every boot, and there is no way to recover it.

**5. Create the volume group and logical volumes**

1. Choose **Configure the Logical Volume Manager** and accept writing the changes.
2. Choose **Create volume group**, name it `LVMGroup`, and select `/dev/mapper/sda5_crypt`.
3. Choose **Create logical volume** once for each volume: `root`, `swap`, `home`, `var`, `srv`, `tmp` and `var-log`. Each time, select `LVMGroup`, then type the name and the size.
4. Choose **Finish**.

**6. Give each volume a filesystem and a mount point**

Back in the main list, select the line under each logical volume and set:

| Volume | Use as | Mount point |
|--------|--------|-------------|
| `root` | Ext4 | `/` |
| `swap` | swap area | none |
| `home` | Ext4 | `/home` |
| `var` | Ext4 | `/var` |
| `srv` | Ext4 | `/srv` |
| `tmp` | Ext4 | `/tmp` |
| `var-log` | Ext4 | `/var/log`, using **Enter manually** because it isn't in the list |

**7. Write everything**

Choose **Finish partitioning and write changes to disk**, check the summary, and confirm.

> The installer can also do a simpler version by itself, with **Guided - use entire disk and set up encrypted LVM**. That meets the "2 encrypted partitions" rule, but doing it by hand gives you this layout and shows you how the layers stack.

### Software selection

This screen is important. **Uncheck "Debian desktop environment" and every desktop in the list**, such as GNOME. Keep only:

- **SSH server**
- **standard system utilities**

A desktop would install a graphical server, which means a 0.

Finally, install GRUB on `/dev/sda` and reboot.

### Check

```bash
head -n 2 /etc/os-release                      # Debian version
lsblk                                          # crypt and lvm types
dpkg -l | grep -E 'xserver|xorg|wayland'       # should show no graphical server
```

## Step 3: First boot, packages and groups

Enter the disk passphrase, then log in as root.

```bash
apt update
apt upgrade
apt install sudo ufw openssh-server libpam-pwquality
```

| Package | Why |
|---------|-----|
| `sudo` | Not installed when you set a root password in the installer |
| `ufw` | The firewall. Debian doesn't install it by default |
| `openssh-server` | Already there if you selected "SSH server" |
| `libpam-pwquality` | Checks password complexity |

Now create the `user42` group, which doesn't exist by default, and add your user to both groups:

```bash
groupadd user42
usermod -aG sudo,user42 your_login
```

> **Never forget the `-a`.** `usermod -aG` **adds** groups. `usermod -G` without it **replaces** the whole list, and can remove you from `sudo`.

Group changes only apply to new sessions, so log out and back in.

### Check

```bash
id your_login
# uid=1000(your_login) gid=1000(your_login) groups=1000(your_login),27(sudo),1001(user42)
```

The numbers, and any extra default groups, may differ. What matters is that `sudo` and `user42` are there. The files behind this are explained in [Users and groups](#users-and-groups).

## Step 4: Hostname

The hostname is the machine's name on the network and in your prompt. It must be your login followed by `42`.

If you set it during installation, just check it. Otherwise:

```bash
sudo hostnamectl set-hostname your_login42
sudo nano /etc/hosts
```

In `/etc/hosts`, the second line must have the same name:

```
127.0.0.1   localhost
127.0.1.1   your_login42
```

`/etc/hostname` stores the name, and `/etc/hosts` lets the machine find itself by that name. If they don't match, `sudo` complains with `unable to resolve host`.

### Check

```bash
hostnamectl
```

The prompt shows the new name once you log in again.

## Step 5: sudo

### What sudo is for

`sudo` lets an authorized user run one command as root, or as another user, with their **own** password. This follows the principle of **least privilege**: work as a normal user, and use extra power only when you need it.

| | `su` | `sudo` |
|---|---|---|
| Password asked | The target user's (root's) | Your own |
| What you get | A full session as that user | One command, by default |
| Sharing the root password | Necessary | Not needed |
| Record | Only that someone switched user | Every command, and who ran it |
| Fine-grained rules | No | Yes |

On Debian, members of the `sudo` group can use it because of this line in `/etc/sudoers`:

```
%sudo   ALL=(ALL:ALL) ALL
```

In order: the group `sudo`, on any host, as any user and any group, can run any command.

### Configuration

Never edit sudo's files with a normal editor. `visudo` checks the syntax before saving, because a mistake can lock everyone out of sudo.

```bash
mkdir -p /var/log/sudo
visudo -f /etc/sudoers.d/sudoconfig
```

```
Defaults  passwd_tries=3
Defaults  badpass_message="Incorrect password. Please try again."
Defaults  log_input, log_output
Defaults  iolog_dir="/var/log/sudo"
Defaults  requiretty
Defaults  secure_path="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/snap/bin"
```

Use a separate file in `/etc/sudoers.d/` so the main file stays untouched. Don't put a dot in its name, because sudo ignores those files.

| Rule | What it does | Why |
|------|--------------|-----|
| `passwd_tries=3` | Stops after 3 wrong passwords | Slows down guessing |
| `badpass_message` | Your own message after a wrong password | Required by the subject |
| `log_input`, `log_output` | Records what is typed and what is displayed | You can see exactly what happened |
| `iolog_dir` | Where those records go | The subject requires `/var/log/sudo/` |
| `requiretty` | sudo only works from a real terminal session | Blocks it from cron jobs or a hacked background service |
| `secure_path` | The only directories sudo searches for commands | Stops a fake `ls` planted in another directory from running as root |

### The logs

Each sudo command gets its own numbered folder inside `/var/log/sudo/`. The files aren't meant to be read directly. Use `sudoreplay`, which can play a session back like a recording:

```bash
sudo ls /var/log/sudo
sudo sudoreplay -d /var/log/sudo -l            # list recorded sessions
sudo sudoreplay -d /var/log/sudo 000001        # replay one, using its TSID
```

### Check

From your normal user:

```bash
sudo visudo -c           # syntax of all sudo files
sudo -k                  # forget the cached password
sudo whoami              # try a wrong password first, to see your message
sudo -l                  # rules that apply to you
```

## Step 6: SSH

### What SSH does

**SSH (Secure Shell)** gives you a terminal on a remote machine through an encrypted connection. It provides:

- **Confidentiality**: nobody on the network can read the traffic.
- **Integrity**: changed data is detected.
- **Authentication**: the server proves who it is, and so do you.

The server program is `sshd`. One main process listens for connections and starts a separate one for each session. That's why restarting the service doesn't usually cut the sessions that are already open.

### What happens when you connect

```
Client                                         Server
  │ ─────────── TCP connection ───────────────►  │   port 4242
  │ ◄────────── protocol versions ────────────►  │
  │ ◄────────── key exchange ─────────────────►  │   Diffie-Hellman
  │ ◄────────── host key ──────────────────────  │   checked in known_hosts
  │                                              │
  │ ══════ everything is encrypted from here ═══ │
  │                                              │
  │ ─────────── user authentication ──────────►  │   password or key
  │ ◄────────── shell ─────────────────────────  │
```

1. **Agreeing on a key.** With the Diffie-Hellman method, both sides exchange public values and each calculates the **same** secret key. The secret itself never travels over the network.
2. **Checking the server.** The server proves it owns its **host key**. The first time, SSH asks if you trust it and saves it in `~/.ssh/known_hosts`. If it changes later, you get a loud warning, because someone could be impersonating the server.
3. **Encrypting.** The rest of the session uses fast symmetric encryption with the shared key.
4. **Authenticating you.** Only now do you send a password or use a key, so even a password is protected.

SSH uses three techniques:

| Technique | Used for | Examples |
|-----------|----------|----------|
| Symmetric encryption | The session's content | ChaCha20, AES |
| Asymmetric cryptography | Key exchange, host keys, user keys | Curve25519, Ed25519, RSA |
| Hashing (HMAC) | Checking that messages weren't changed | SHA-256 |

Hashing isn't encryption. It only goes one way: you can't get the original back from a hash. A common mistake is to think your SSH key pair encrypts the session. It doesn't. It's only used to prove who you are.

### Configuration

Edit the **server** file, `sshd_config`. The similar `ssh_config` is for the client.

```bash
sudo nano /etc/ssh/sshd_config
```

Find these lines, remove the `#` in front, and set:

```
Port 4242
PermitRootLogin no
```

Test the file before restarting, so a typo doesn't take the service down:

```bash
sudo sshd -t                     # no output means it's valid
sudo systemctl restart ssh
```

**Why change the port?** Many bots only try port 22, so there is less noise in the logs. It isn't real protection by itself, because a port scan will still find it.

**Why block root?**

- Every Linux system has a `root` user, so an attacker already knows half of the login.
- A successful guess would give full control at once.
- If people log in as themselves and use sudo, the logs show who did what.

The default is `prohibit-password`, which still lets root log in with a key. The subject wants no root login at all, so it must be `no`.

### Connecting

From your computer, using the [port forwarding](#port-forwarding) from Step 1:

```bash
ssh your_login@localhost -p 4242
```

### Logging in with a key (optional)

The subject doesn't ask for this, but it helps to understand it. A key pair is safer than a password, because it's far too long to guess.

```bash
ssh-keygen -t ed25519                                               # on your computer
ssh-copy-id -i ~/.ssh/id_ed25519.pub -p 4242 your_login@localhost   # send the public key
```

The public key goes in `~/.ssh/authorized_keys` on the server. When you connect, your client **signs** data tied to that session with the private key, and the server verifies it with the public key. The private key never leaves your computer.

> The DigitalOcean article in the resources describes an older method, where the server encrypts a random number for the client to decrypt. The idea is the same: prove you own the private key without showing it. Current SSH uses signatures.

### Check

```bash
sudo systemctl status ssh                                 # active (running)
sudo ss -tlnp | grep ssh                                  # listening on 4242
sudo sshd -T | grep -E '^(port|permitrootlogin)'          # settings really in use
```

From your computer:

```bash
ssh your_login@localhost -p 4242       # works
ssh root@localhost -p 4242             # refused, even with the right password
```

*Sources: [DigitalOcean: SSH encryption and connection process](https://www.digitalocean.com/community/tutorials/understanding-the-ssh-encryption-and-connection-process), [SSH Academy: sshd](https://www.ssh.com/academy/ssh/sshd)*

## Step 7: Firewall (UFW)

### What a firewall does

A firewall decides which network traffic is allowed, following rules you set. Even if you install a service by mistake, nobody outside can reach it unless its port is open.

### UFW and iptables

The filtering itself is done inside the Linux kernel. `iptables` is a tool to set its rules, and it's powerful but wordy. **UFW (Uncomplicated Firewall)** is a simpler front end that writes those rules for you.

The same idea in both:

```bash
sudo ufw allow 4242/tcp
sudo iptables -A INPUT -p tcp --dport 4242 -j ACCEPT
```

UFW also handles things you'd otherwise have to do yourself: its rules survive a reboot, while plain `iptables` rules don't, and it covers both IPv4 and IPv6.

### Configuration

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 4242
sudo ufw enable
```

The logic is to block everything coming in, then open only what's needed. Outgoing traffic stays allowed so that `apt` works.

> **Allow the port before enabling the firewall.** If you're connected over SSH and do it the other way round, you lock yourself out.

`ufw allow 4242` opens the port for TCP and UDP, which matches the subject's example. SSH only uses TCP, so `4242/tcp` is stricter and works too.

### Check

```bash
sudo ufw status verbose
```

```
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)

To                         Action      From
--                         ------      ----
4242                       ALLOW IN    Anywhere
4242 (v6)                  ALLOW IN    Anywhere (v6)
```

If `22` or `OpenSSH` is in the list, delete it. Only 4242 should be there.

These two commands answer different questions:

- `ss -tuln` shows what is **listening** on the machine.
- `ufw status` shows what is **allowed in** from outside.

### Managing rules

```bash
sudo ufw status numbered      # rules with their numbers
sudo ufw allow 8080           # add a rule
sudo ufw delete 3             # delete rule number 3
sudo ufw delete allow 8080    # delete a rule by its content
sudo ufw disable              # turn the firewall off
sudo ufw reset                # delete every rule and turn it off
```

When you delete by number, **the numbers change after each deletion**. Run `status numbered` again before deleting another one. Each port also has an IPv4 rule and an IPv6 rule, so there are usually two to delete.

*Sources: [DigitalOcean: UFW essentials](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands), [DigitalOcean: iptables essentials](https://www.digitalocean.com/community/tutorials/iptables-essentials-common-firewall-rules-and-commands)*

## Step 8: AppArmor

### What it adds

Normal Linux permissions are **discretionary** (DAC): a program can do whatever the user running it can do. If a program running as root is hacked, the attacker can do anything.

**AppArmor** adds **Mandatory Access Control (MAC)**. Each protected program has a **profile** listing the files, network access and privileges it may use. The kernel enforces it, even for root.

```
 Program asks to open a file
        │
        ▼
 Normal permissions allow it? ──no──► denied
        │ yes
        ▼
 AppArmor profile allows it? ──no──► denied and logged
        │ yes
        ▼
      allowed
```

AppArmor identifies files by their **path**, which makes profiles fairly easy to read. They are stored in `/etc/apparmor.d/`.

| Mode | What happens when a rule is broken |
|------|------------------------------------|
| **enforce** | Blocked and logged |
| **complain** | Allowed, but logged. Useful when writing a profile |

A program without a profile is **unconfined**: only the normal permissions apply to it. AppArmor doesn't protect everything automatically.

### Setup

Nothing to install: Debian enables AppArmor by default. You only need to check it.

### Check

```bash
sudo aa-status                                  # "apparmor module is loaded." and the profiles
sudo systemctl is-enabled apparmor              # enabled: it starts at boot
cat /sys/module/apparmor/parameters/enabled     # Y
```

If you want to change a profile's mode, the tools are in a separate package:

```bash
sudo apt install apparmor-utils
sudo aa-complain /path/to/program
sudo aa-enforce /path/to/program
```

## Step 9: Password policy

### The rules

| Rule | Value | Set in |
|------|-------|--------|
| Password expires | Every 30 days | `login.defs`, `chage` |
| Minimum time between changes | 2 days | `login.defs`, `chage` |
| Warning before expiry | 7 days | `login.defs`, `chage` |
| Minimum length | 10 characters | `pam_pwquality` |
| Must contain | Uppercase, lowercase and a number | `pam_pwquality` |
| Identical characters in a row | 3 at most | `pam_pwquality` |
| Contains the username | Not allowed | `pam_pwquality` |
| Characters not in the old password | At least 7 (**not for root**) | `pam_pwquality` |

There are two separate systems here. One controls **when** a password must change, and the other controls **what** it can be.

### Part A: Expiry

```bash
sudo nano /etc/login.defs
```

```
PASS_MAX_DAYS   30
PASS_MIN_DAYS   2
PASS_WARN_AGE   7
```

> **This only affects users created from now on.** Existing accounts keep their old values, so root and your own user must be updated by hand.

```bash
sudo chage -M 30 -m 2 -W 7 your_login
sudo chage -M 30 -m 2 -W 7 root
```

`-M` is the maximum, `-m` the minimum and `-W` the warning.

The minimum of 2 days can seem odd. Without it, someone forced to change their password could change it several times in a row and go straight back to the old one.

### Part B: Complexity

Linux programs don't check passwords themselves. They ask **PAM (Pluggable Authentication Modules)**, a shared system made of small modules. Change the PAM configuration and every program using it follows.

```
 passwd, login, sshd, sudo...
            │
            ▼
           PAM  ── reads /etc/pam.d/
            │
            ├── pam_pwquality    is the new password strong enough?
            └── pam_unix         check it, or save it in /etc/shadow
```

`pam_pwquality` comes from the `libpam-pwquality` package installed in Step 3. Edit:

```bash
sudo nano /etc/pam.d/common-password
```

Find the line with `pam_pwquality.so` and complete it, all on **one line**:

```
password  requisite  pam_pwquality.so retry=3 minlen=10 ucredit=-1 lcredit=-1 dcredit=-1 maxrepeat=3 usercheck=1 difok=7 enforce_for_root
```

Keep it **above** the `pam_unix.so` line. Modules run from top to bottom, and the check must come before the password is saved.

| Option | Meaning |
|--------|---------|
| `retry=3` | 3 tries before giving up |
| `minlen=10` | At least 10 characters |
| `ucredit=-1` | At least 1 uppercase letter |
| `lcredit=-1` | At least 1 lowercase letter |
| `dcredit=-1` | At least 1 digit |
| `maxrepeat=3` | No more than 3 identical characters in a row |
| `usercheck=1` | Refuses passwords containing the username. It's on by default, and written here to make it visible |
| `difok=7` | At least 7 characters changed from the old password |
| `enforce_for_root` | Root must follow the rules too |

**Why negative numbers?** A positive value gives "credit": using a digit would make the required length shorter. A negative value means "at least this many are required".

**What about root?** The subject says that root must follow the policy, except for the rule about 7 different characters. `enforce_for_root` does exactly that. Without it, root gets a warning but the weak password is accepted. With it, bad passwords are refused, but `difok` still doesn't apply, because root is never asked for the old password and there is nothing to compare.

The word `requisite` tells PAM what to do with the result:

| Control | If the module fails |
|---------|---------------------|
| `required` | The operation will fail, but the remaining modules still run |
| `requisite` | It fails immediately |
| `sufficient` | Nothing serious. But if it **succeeds**, PAM can stop there and accept |

### Part C: Change every password

The subject requires this once the policy is in place, because the old passwords were never checked:

```bash
sudo passwd your_login
sudo passwd root
```

If you use plain `passwd` as your normal user, it may refuse because of the 2-day minimum. Using `sudo passwd` avoids that.

### Check

```bash
sudo chage -l your_login
sudo chage -l root
```

```
Last password change                                    : Jul 21, 2026
Password expires                                        : Aug 20, 2026
Password inactive                                       : never
Account expires                                         : never
Minimum number of days between password change          : 2
Maximum number of days between password change          : 30
Number of days of warning before password expires       : 7
```

Then try some bad passwords on a test user and see them refused:

| Password | Why it should be refused |
|----------|--------------------------|
| `Short1` | Under 10 characters |
| `alllowercase1` | No uppercase letter |
| `NoNumbersHere` | No digit |
| `Baaaad12345` | More than 3 identical characters in a row |

*Source: [OSTechNix: Password policies in Linux](https://ostechnix.com/how-to-set-password-policies-in-linux/)*

## Step 10: monitoring.sh

The script collects information about the server and shows it on every open terminal with `wall` ("write to all").

```bash
sudo nano /usr/local/bin/monitoring.sh
```

### The full script

```bash
#!/bin/bash

# cron starts jobs with a very short PATH, and the parsing below expects English output
export PATH=/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin
export LC_ALL=C

# System
arch=$(uname -a)

# Processors
pcpu=$(grep "physical id" /proc/cpuinfo | sort -u | wc -l)
vcpu=$(grep -c "^processor" /proc/cpuinfo)

# Memory
ram_total=$(free --mega | awk '$1 == "Mem:" {print $2}')
ram_used=$(free --mega | awk '$1 == "Mem:" {print $3}')
ram_percent=$(free --mega | awk '$1 == "Mem:" {printf "%.2f", $3 / $2 * 100}')

# Disk (real filesystems only)
disk_total=$(df -BG --total -x tmpfs -x devtmpfs | awk '$1 == "total" {print $2}')
disk_used=$(df -BG --total -x tmpfs -x devtmpfs | awk '$1 == "total" {print $3}')
disk_percent=$(df -B1 --total -x tmpfs -x devtmpfs | awk '$1 == "total" {printf "%.2f", $3 / $2 * 100}')

# CPU load: 100 minus the idle percentage, from top's second reading
cpu_idle=$(top -bn2 -d1 | grep "^%Cpu" | tail -n 1 | sed 's/.*[ ,]\([0-9.]*\) id.*/\1/')
cpu_load=$(awk -v idle="$cpu_idle" 'BEGIN {printf "%.1f", 100 - idle}')

# Last boot
last_boot=$(uptime -s | cut -d ':' -f 1,2)

# LVM
if lsblk | grep -q "lvm"; then lvm_status="yes"; else lvm_status="no"; fi

# Connections and users
tcp_connections=$(ss -Ht state established | wc -l)
user_log=$(who | awk '{print $1}' | sort -u | wc -l)

# Network
ipv4=$(hostname -I | awk '{print $1}')
mac=$(ip link show | awk '/link\/ether/ {print $2; exit}')

# sudo
sudo_count=$(journalctl -q _COMM=sudo | grep -c "COMMAND=")

wall "
#Architecture: $arch
#CPU physical: $pcpu
#vCPU: $vcpu
#Memory Usage: $ram_used/${ram_total}MB ($ram_percent%)
#Disk Usage: $disk_used/$disk_total ($disk_percent%)
#CPU load: $cpu_load%
#Last boot: $last_boot
#LVM use: $lvm_status
#Connections TCP: $tcp_connections ESTABLISHED
#User log: $user_log
#Network: IP $ipv4 ($mac)
#Sudo: $sudo_count cmd
"
```

Make it executable and test it:

```bash
sudo chmod 755 /usr/local/bin/monitoring.sh
sudo /usr/local/bin/monitoring.sh
```

### Example output

```
Broadcast message from root@wil42 (tty1) (Sun Apr 25 15:45:00 2021):

#Architecture: Linux wil42 4.19.0-16-amd64 #1 SMP Debian 4.19.181-1 (2021-03-19) x86_64 GNU/Linux
#CPU physical: 1
#vCPU: 1
#Memory Usage: 74/987MB (7.50%)
#Disk Usage: 1G/8G (12.60%)
#CPU load: 6.7%
#Last boot: 2021-04-25 14:45
#LVM use: yes
#Connections TCP: 1 ESTABLISHED
#User log: 1
#Network: IP 10.0.2.15 (08:00:27:51:9b:a5)
#Sudo: 42 cmd
```

### Line by line

You will be asked to explain this script, so make sure each line is clear to you.

**The tools used everywhere**

| Tool | What it does here |
|------|-------------------|
| `$(...)` | Runs a command and keeps its output in a variable |
| `\|` | Sends the output of one command to the next |
| `grep` | Keeps matching lines (`-c` counts them, `-q` prints nothing) |
| `awk` | Splits a line into columns: `$1` is the first, `$2` the second |
| `sort -u` | Sorts and removes duplicates |
| `wc -l` | Counts lines |

**Architecture**: `uname -a` prints the kernel name, hostname, kernel version and architecture.

**Physical CPUs**: `/proc/cpuinfo` has a block for each virtual processor, with a `physical id` showing which real chip it belongs to. Counting the different ids gives the number of chips.

**vCPUs**: each virtual processor has a line starting with `processor`, so we count those.

**Memory**: `free --mega` shows memory in megabytes. On the `Mem:` line, column 2 is the total and column 3 is what's used. `printf "%.2f"` keeps two decimals.

**Disk**: `df` shows disk usage, and `--total` adds a line with the sum. `-x tmpfs -x devtmpfs` leaves out filesystems that live in memory, because they'd make the total wrong. `-BG` shows gigabytes for display, while `-B1` counts in bytes for an accurate percentage.

**CPU load**: `top -b` prints plain text and `-n2` takes two readings. The first one isn't reliable, because it isn't measured over a recent interval, so `tail -n 1` keeps the second. `sed` picks out the `id` (idle) value, and 100 minus idle is how busy the CPU is. Reading only the first number (`us`) would leave out the time spent in the kernel.

**Last boot**: `uptime -s` prints the date and time the system started. `cut` splits it at each `:` and keeps the first two parts, which drops the seconds.

**LVM**: `lsblk` lists disks with their type. If `lvm` appears, LVM is in use.

**TCP connections**: `ss` lists sockets. `-t` keeps TCP, `state established` keeps the active connections, and `-H` removes the header so it isn't counted. Using `ss -tln` here would be a mistake: `-l` lists ports **waiting** for connections, not connections.

**Users**: `who` prints one line per session. The same person can be logged in twice, so `sort -u` counts each user once.

**Network**: `hostname -I` lists the machine's addresses, and we keep the first one. The MAC address is on the `link/ether` line of `ip link`, and `exit` stops at the first network card.

**sudo**: sudo writes a `COMMAND=` line in the system journal each time it runs something. `_COMM=sudo` keeps only messages from the `sudo` program, so nothing else is counted by mistake.

## Step 11: Cron

**Cron** runs commands on a schedule. Its background service checks the schedule every minute. Each user can have their own table of jobs, called a **crontab**.

```
┌───────────── minute (0-59)
│ ┌─────────── hour (0-23)
│ │ ┌───────── day of the month (1-31)
│ │ │ ┌─────── month (1-12)
│ │ │ │ ┌───── day of the week (0-7, 0 and 7 are Sunday)
│ │ │ │ │
* * * * *  command
```

| Schedule | Meaning |
|----------|---------|
| `*/10 * * * *` | Every 10 minutes |
| `*/1 * * * *` | Every minute |
| `0 * * * *` | Every hour, on the hour |
| `0 0 * * *` | Every day at midnight |
| `@reboot` | Once, when cron starts at boot |

### Setup

Open **root's** crontab. The script needs root to read the whole journal and to write to every terminal.

```bash
sudo crontab -e
```

```
@reboot      /usr/local/bin/monitoring.sh
*/10 * * * * /usr/local/bin/monitoring.sh
```

Two details worth knowing:

- `*/10` follows the clock: it runs at :00, :10, :20 and so on, not 10 minutes after the boot.
- `@reboot` can run before anyone has logged in, and `wall` only reaches open terminals. If you never see the startup message, delay it a little: `@reboot sleep 30 && /usr/local/bin/monitoring.sh`, and log in during that time.

### Check

```bash
sudo crontab -l                      # the jobs
sudo systemctl status cron           # the service
sudo journalctl -u cron -n 20        # what it ran recently
```

### Stopping it without touching the script

This is a guaranteed question in the defense. The script doesn't schedule itself, cron does, so you act on cron:

| Method | Command | After a reboot |
|--------|---------|----------------|
| Stop the service | `sudo systemctl stop cron` | It comes back |
| Stop it and keep it stopped | `sudo systemctl disable --now cron` | Still stopped |
| Remove only this job | `sudo crontab -e`, put `#` before both lines | Still removed, and other jobs keep running |

To bring it back: `sudo systemctl enable --now cron`.

## Step 12: signature.txt

The signature is the **SHA-1 hash** of the VM's disk file. A hash is a fingerprint: change a single bit in the file and the result is completely different. It proves that the VM you defend is the one you submitted.

### Create it

1. Finish everything. Any change after this makes the signature wrong.
2. Shut the VM down properly with `sudo poweroff`.
3. On your **computer**, not in the VM, calculate the hash:

| Host | Default folder | Command |
|------|----------------|---------|
| Linux | `~/VirtualBox VMs/` | `sha1sum Born2beroot.vdi` |
| macOS | `~/VirtualBox VMs/` | `shasum Born2beroot.vdi` |
| Windows | `%HOMEDRIVE%%HOMEPATH%\VirtualBox VMs\` | `certUtil -hashfile Born2beroot.vdi sha1` |

4. Put the hash in `signature.txt` at the root of the repository:

```bash
sha1sum ~/"VirtualBox VMs"/Born2beroot/Born2beroot.vdi | cut -d ' ' -f 1 > signature.txt
```

It should look like this: `6e657c4619944be17df3c31faa030c25e43e40af`

### Keep it valid

**Just booting the VM changes the disk**, because logs and timestamps are written. After one start, the hash no longer matches. Since you may have several evaluations, prepare for this.

**Keep a clean copy (simplest).** With the VM off, copy the disk file right after calculating the hash:

```bash
cd ~/"VirtualBox VMs"/Born2beroot
cp Born2beroot.vdi ~/Born2beroot-clean.vdi
```

Before each evaluation, with the VM off, put the clean copy back in place:

```bash
cp ~/Born2beroot-clean.vdi ~/"VirtualBox VMs"/Born2beroot/Born2beroot.vdi
```

Copy the file back rather than adding the copy as a second VM. VirtualBox identifies disks by an ID stored inside the file, and refuses two disks with the same one.

**Clone the VM.** You can also use VirtualBox's **Clone** and defend with the clone. The clone's disk gets a new ID, so its hash is different: calculate the signature **from the clone**.

**Save state.** The subject mentions this too. Saving the state pauses the VM, so the disk stops changing. Calculate the hash **after** saving. It stays valid only until you resume the VM.

Whichever you choose, compare the hash with the evaluator **before** starting the VM.

---

# Part 4: The defense

## Checklist

Reboot the VM before going through this. Some settings work right after you make them but are lost at the next boot.

**System**
- [ ] Debian stable: `head -n 2 /etc/os-release`
- [ ] No graphical interface
- [ ] No VirtualBox snapshots
- [ ] Hostname is `your_login42`: `hostnamectl`

**Storage**
- [ ] `lsblk` shows `crypt`, with all the `lvm` volumes inside and mounted in the right place

**Users**
- [ ] Your user is in `sudo` and `user42`: `id your_login`

**SSH**
- [ ] Running, on port 4242 only: `sudo ss -tlnp`
- [ ] You can connect as your user
- [ ] Root is refused

**Firewall and AppArmor**
- [ ] UFW is active, with only 4242 open: `sudo ufw status`
- [ ] AppArmor is loaded: `sudo aa-status`

**Passwords**
- [ ] 30 / 2 / 7 in `/etc/login.defs`
- [ ] 30 / 2 / 7 for your user **and** root: `sudo chage -l`
- [ ] Weak passwords are refused, for root too
- [ ] All passwords were changed after setting the policy

**sudo**
- [ ] A wrong password shows your message, and you get 3 tries
- [ ] Commands are recorded in `/var/log/sudo/`
- [ ] `requiretty` and `secure_path` are set
- [ ] `sudo visudo -c` finds no errors

**Monitoring**
- [ ] The script shows all 12 values, with no errors
- [ ] It runs at startup and every 10 minutes
- [ ] You can explain each line, and stop it without editing it

**Submission**
- [ ] `signature.txt` matches the disk
- [ ] You have a clean copy of the disk

## Tasks you do live

### Create a user and add it to a group

```bash
sudo adduser new_user                  # asks for a password, which must follow the policy
sudo groupadd evaluating
sudo usermod -aG evaluating new_user

id new_user                            # check the groups
getent group evaluating                # check the group's members
sudo chage -l new_user                 # check that 30 / 2 / 7 was applied
```

`adduser` is Debian's friendly tool: it creates the home directory and asks for the password. The lower-level version is `sudo useradd -m -s /bin/bash new_user`, followed by `sudo passwd new_user`.

### Connect over SSH with the new user

The subject says SSH will be tested with a new account:

```bash
ssh new_user@localhost -p 4242
ssh root@localhost -p 4242             # must be refused
```

### Change the hostname

```bash
sudo hostnamectl set-hostname new_name42
sudo nano /etc/hosts                   # change the 127.0.1.1 line too
sudo reboot
```

Check with `hostnamectl` after the reboot, then put the original name back the same way.

### Open and close a port

```bash
sudo ufw allow 8080
sudo ufw status numbered
sudo ufw delete allow 8080
sudo ufw status
```

### Show a sudo log

```bash
sudo ls /var/log/sudo
sudo sudoreplay -d /var/log/sudo -l
```

### Change how often the script runs

```bash
sudo crontab -e                        # change */10 to */1 for every minute
```

### Stop the script without editing it

```bash
sudo systemctl disable --now cron
sudo systemctl status cron
```

After a reboot, nothing should appear and the script file should be unchanged.

### Make a small change to the script

The subject warns that you may be asked for a quick modification. Practice adding a line, for example the uptime:

```bash
up=$(uptime -p)          # with the other variables
#Uptime: $up             # inside the wall message
```

## Questions and answers

Short answers to say in your own words. The links go to the full explanation.

### Virtualization

**What is a virtual machine, and how does it work?**
A computer made of software. A hypervisor gives it a share of the real CPU, memory and disk, and it runs its own operating system, isolated from the host and other VMs. [More](#virtualization)

**What is it good for?**
Using hardware fully, saving money, isolating systems, and testing without risk.

**What is the difference between Type 1 and Type 2 hypervisors?**
Type 1 runs directly on the hardware, like ESXi. Type 2 runs as an application on an operating system, like VirtualBox. Type 1 is faster and used in data centers. Type 2 is easier and used on personal computers. [More](#type-1-and-type-2)

**What is KVM?**
The part of the Linux kernel that turns Linux into a hypervisor. [More](#kvm)

### Debian

**Why did you choose Debian?**
It's stable, well documented, and recommended by the subject for beginners. [More](#why-debian)

**What is the difference between apt and aptitude?**
Both install packages and handle dependencies. `apt` is the standard command-line tool. `aptitude` isn't installed by default, has a visual text interface, and suggests solutions when packages conflict. [More](#apt-and-aptitude)

**What is AppArmor?**
A kernel security module that limits what each program can do, using profiles. Even a program running as root can't go beyond its profile. [More](#step-8-apparmor)

### Storage

**What is LVM, and why use it?**
A layer between disks and filesystems. Physical volumes are combined into a volume group, and logical volumes are taken from it. They're much easier to resize than partitions. [More](#lvm)

**What is LUKS?**
The Linux standard for disk encryption. The passphrase unlocks a master key, and the master key decrypts the data. [More](#encryption-and-luks)

**Why isn't `/boot` encrypted?**
The kernel and the program that asks for the passphrase must be readable before the disk is unlocked. [More](#how-the-vm-boots)

**Why is there an `sda5` but no `sda3`?**
Numbers 1 to 4 are for primary and extended partitions. Logical partitions always start at 5. [More](#primary-extended-and-logical-partitions)

**What is the difference between symmetric and asymmetric encryption?**
Symmetric uses one shared key and is fast. Asymmetric uses a public and a private key and is slower. LUKS uses symmetric encryption, and SSH uses both. [More](#symmetric-and-asymmetric-encryption)

**Why did you partition manually?**
To give `/home`, `/var`, `/var/log`, `/tmp` and `/srv` their own volumes, so one of them filling up doesn't take down the whole system. [More](#what-it-looks-like-in-this-project)

### Security

**What is SSH, and why use it?**
A protocol for controlling a remote machine through an encrypted connection. [More](#step-6-ssh)

**Why forbid root over SSH?**
Everyone knows the name `root`, one good guess would give full control, and logs couldn't show who was behind it. [More](#step-6-ssh)

**What is UFW, and why use a firewall?**
A simple front end for the kernel's packet filtering. A firewall blocks access to everything you didn't choose to open. [More](#step-7-firewall-ufw)

**What is sudo for?**
Running single commands as root with your own password, with every command recorded. [More](#step-5-sudo)

**Why require a TTY for sudo?**
So it only works from a real terminal session, and not from a script or a hacked service running in the background.

**Why restrict sudo's paths?**
So a fake command placed in another directory can't be run as root by mistake.

**What are the pros and cons of this password policy?**
It makes passwords harder to guess, and limits how long a stolen one is useful. But strict rules and frequent changes annoy people, who then choose predictable passwords or write them down. A longer password is often better than a complicated one. [More](#step-9-password-policy)

**What is PAM?**
A shared system of modules that programs use for authentication, so the rules are set in one place. [More](#part-b-complexity)

### Monitoring

**What is cron?**
A service that runs commands on a schedule written in a crontab. [More](#step-11-cron)

**What does `wall` do?**
It writes a message on the terminals of everyone who is logged in.

**How do you stop the script without modifying it?**
Stop or disable cron, or comment out the job in root's crontab. [More](#stopping-it-without-touching-the-script)

---

# Part 5: Reference

## Users and groups

Linux identifies users by a number, the **UID**. `root` always has UID 0, and that number, not the name, is what gives it full power. Low UIDs belong to system services, and normal users start at 1000 on Debian.

A **group** lets several users share access to something. Each user has one **primary** group, which owns the files they create, and any number of **supplementary** groups for extra access. `sudo` and `user42` are supplementary groups.

### `/etc/passwd`: the accounts

```
your_login:x:1000:1000:Full Name:/home/your_login:/bin/bash
    │      │  │    │       │            │             └── login shell
    │      │  │    │       │            └── home directory
    │      │  │    │       └── comment
    │      │  │    └── primary group ID (GID)
    │      │  └── user ID (UID)
    │      └── the password is stored in /etc/shadow
    └── username
```

Everyone can read this file, so it doesn't contain passwords.

### `/etc/shadow`: the password hashes

Only root can read it. The fields, separated by `:`, are:

| Field | Meaning |
|-------|---------|
| 1 | Username |
| 2 | Password hash. `$y$` at the start means yescrypt (Debian's default), `$6$` means SHA-512 |
| 3 | Date of the last change, in days since 1 January 1970 |
| 4 | Minimum days between changes: `2` here |
| 5 | Maximum days: `30` here |
| 6 | Warning days: `7` here |
| 7, 8 | Inactivity period and account expiry date |

Fields 4 to 6 are exactly what `chage` changes.

### `/etc/group`: the groups

```
user42:x:1001:your_login
```

Name, password placeholder, GID, then the members separated by commas.

### Managing them

```bash
# Users
sudo adduser NAME                 # create, step by step
sudo passwd NAME                  # change the password
sudo usermod -s /bin/bash NAME    # change the shell
sudo userdel -r NAME              # delete, with the home directory

# Groups
sudo groupadd GROUP               # create
sudo usermod -aG GROUP NAME       # add a user (don't forget -a)
sudo gpasswd -d NAME GROUP        # remove a user from the group
sudo groupdel GROUP               # delete

# Look
id NAME                           # UID, GID and groups
getent group GROUP                # members of a group
```

## Important files

| File | What it's for |
|------|---------------|
| `/etc/passwd`, `/etc/shadow`, `/etc/group` | Accounts, password hashes, groups |
| `/etc/login.defs` | Default expiry rules for new users |
| `/etc/pam.d/common-password` | Password complexity rules |
| `/etc/sudoers` | Main sudo configuration (only through `visudo`) |
| `/etc/sudoers.d/sudoconfig` | This project's sudo rules |
| `/var/log/sudo/` | Records of sudo sessions |
| `/etc/ssh/sshd_config` | SSH server settings |
| `/etc/ssh/ssh_host_*` | The server's host keys |
| `~/.ssh/authorized_keys` | Public keys allowed to log in to an account |
| `~/.ssh/known_hosts` | Servers your client has already seen |
| `/etc/ufw/` | Firewall rules |
| `/etc/apparmor.d/` | AppArmor profiles |
| `/etc/hostname`, `/etc/hosts` | Machine name and local name resolution |
| `/etc/fstab`, `/etc/crypttab` | What to mount and what to decrypt at boot |
| `/usr/local/bin/monitoring.sh` | The monitoring script |

## Command cheat sheet

```bash
# System
uname -a                             # kernel and architecture
hostnamectl                          # hostname and OS
lscpu                                # processor
free -h                              # memory
df -h                                # disk space
lsblk                                # disks, partitions, LVM

# Services
sudo systemctl status NAME           # is it running?
sudo systemctl restart NAME          # stop and start it now
sudo systemctl enable NAME           # start it at boot
sudo systemctl disable NAME          # don't start it at boot

# Network
ip a                                 # addresses
sudo ss -tulnp                       # listening ports and their programs
ss -t state established              # open TCP connections

# Security
sudo ufw status numbered             # firewall rules
sudo aa-status                       # AppArmor
sudo chage -l NAME                   # password expiry
sudo sudoreplay -d /var/log/sudo -l  # recorded sudo sessions

# Logs
sudo journalctl -b                   # everything since the last boot
sudo journalctl -u ssh               # one service
sudo journalctl _COMM=sudo           # sudo commands
sudo journalctl -k                   # kernel, including AppArmor denials
```

`start` and `stop` act **now**. `enable` and `disable` decide what happens **at boot**. Add `--now` to do both.

## Troubleshooting

### SSH won't connect

Work from the inside out:

```bash
sudo sshd -t                         # 1. is the configuration valid?
sudo systemctl status ssh            # 2. is the service running?
sudo ss -tlnp | grep 4242            # 3. is it listening on 4242?
sudo ufw status                      # 4. does the firewall allow it?
```

If all four are fine, check the [port forwarding](#port-forwarding) in VirtualBox. From your computer, `ssh -v your_login@localhost -p 4242` shows where the connection stops.

### "REMOTE HOST IDENTIFICATION HAS CHANGED"

This is normal if you reinstalled the VM: it has new host keys. Remove the old one from your computer:

```bash
ssh-keygen -R "[localhost]:4242"
```

### "Permission denied (publickey)"

SSH ignores keys if the files are too open. On the server:

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/authorized_keys
```

### Locked out by the firewall

Log in from the VirtualBox window instead of SSH, then run `sudo ufw allow 4242`.

### "User is not in the sudoers file"

Become root with `su -`, run `usermod -aG sudo your_login`, then log out and back in.

### "command not found" for `ufw`, `usermod` or `visudo`

These are in `/usr/sbin`, which isn't in a normal user's PATH on Debian. Use `sudo`, or become root with `su -`. The dash matters: plain `su` keeps your old PATH.

### sudo is broken after an edit

Become root with `su -` and run `visudo -f /etc/sudoers.d/sudoconfig` to fix the file. This works because root has its own password.

### "sudo: unable to resolve host"

The name in `/etc/hosts` doesn't match the hostname. See [Step 4](#step-4-hostname).

### Weak passwords are accepted

```bash
dpkg -l libpam-pwquality                          # is it installed?
grep pam_pwquality /etc/pam.d/common-password     # is the line right?
```

If it only happens with root, or when using `sudo passwd`, `enforce_for_root` is missing.

### "You must wait longer to change your password"

That's the 2-day minimum doing its job. Use `sudo passwd your_login`.

### The script works by hand but not with cron

Check that the job is in **root's** crontab (`sudo crontab -l`), that it uses the full path, and that the script sets `PATH`. Then look at `sudo journalctl -u cron`.

### The signature doesn't match

The VM was started after the hash was calculated. Restore your clean copy, or calculate a new hash and push it. See [Keep it valid](#keep-it-valid).

## Resources

These are the articles I studied from.

**Virtualization**
- [IBM: What is virtualization?](https://www.ibm.com/think/topics/virtualization): history, benefits, components, and how it compares with containers
- [IBM: What are hypervisors?](https://www.ibm.com/think/topics/hypervisors): Type 1, Type 2, and the main products
- [VMware: Bare-metal hypervisor](https://www.vmware.com/topics/bare-metal-hypervisor): Type 1 in more depth
- [Red Hat: What is KVM?](https://www.redhat.com/en/topics/virtualization/what-is-KVM): how Linux becomes a hypervisor

**Packages**
- [Packagecloud: apt vs aptitude](https://blog.packagecloud.io/know-the-difference-between-apt-and-aptitude/)

**Storage and encryption**
- [EaseUS: Logical vs primary partition](https://www.easeus.com/partition-master/logical-vs-primary.html): also MBR and GPT
- [Linux Handbook: LVM guide](https://linuxhandbook.com/lvm-guide/): hands-on, with every command
- [Wikipedia: Logical Volume Manager](https://en.wikipedia.org/wiki/Logical_Volume_Manager_(Linux)): features and how it works inside
- [Medium: Symmetric and asymmetric encryption](https://deeprnd.medium.com/symmetric-and-asymmetric-encryption-9429458974d9)

**SSH**
- [DigitalOcean: SSH encryption and connection process](https://www.digitalocean.com/community/tutorials/understanding-the-ssh-encryption-and-connection-process): what happens during a connection
- [SSH Academy: sshd](https://www.ssh.com/academy/ssh/sshd): the server process, its options and debugging

**Firewall**
- [DigitalOcean: UFW essentials](https://www.digitalocean.com/community/tutorials/ufw-essentials-common-firewall-rules-and-commands)
- [DigitalOcean: iptables essentials](https://www.digitalocean.com/community/tutorials/iptables-essentials-common-firewall-rules-and-commands): what UFW does for you

**Passwords**
- [OSTechNix: Password policies in Linux](https://ostechnix.com/how-to-set-password-policies-in-linux/)

**Official documentation**
- [Debian installation guide](https://www.debian.org/releases/stable/amd64/)
- [Debian manual pages](https://manpages.debian.org/): or just type `man` and a command, like `man sudoers`, `man chage` or `man pam_pwquality`
