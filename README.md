*This project has been created as part of the 42 curriculum by <your_login>.*

# Born2beroot

> Build your first secure Linux server from scratch.

Born2beroot is one of the foundational system administration projects in the 42 Common Core. Unlike programming projects, this project focuses on understanding how a Linux operating system works internally, how to securely configure a server, and how to administer it following industry best practices.

Instead of writing code, you will install, configure, harden, and maintain a complete Linux server running inside a virtual machine. Along the way, you'll learn concepts used daily by Linux administrators, DevOps engineers, cloud engineers, cybersecurity professionals, and backend engineers.

---

## Project Information

| Item | Value |
|------|------|
| Project | Born2beroot |
| Curriculum | 42 Common Core |
| Category | System Administration |
| Language | Bash / Linux |
| Operating System | Debian (Stable) |
| Virtualization | VirtualBox |
| Security | AppArmor, UFW, SSH, sudo |
| Services | OpenSSH |
| Monitoring | Bash + cron |
| Subject Version | 5.2 |

---

# Table of Contents

- [Project Overview](#project-overview)
- [Learning Objectives](#learning-objectives)
- [Project Requirements](#project-requirements)
- [Why Debian?](#why-debian)
- [Debian vs Rocky Linux](#debian-vs-rocky-linux)
- [Virtualization](#virtualization)
- [Hypervisors](#hypervisors)
- [VirtualBox vs UTM](#virtualbox-vs-utm)
- [KVM](#kvm)
- [Disk Partitioning](#disk-partitioning)
- [Logical Volume Manager (LVM)](#logical-volume-manager-lvm)
- [Partition Encryption](#partition-encryption)
- [SSH](#ssh)
- [SSH Authentication Process](#ssh-authentication-process)
- [Firewall (UFW)](#firewall-ufw)
- [AppArmor](#apparmor)
- [Users and Groups](#users-and-groups)
- [Password Policy](#password-policy)
- [sudo Configuration](#sudo-configuration)
- [Monitoring Script](#monitoring-script)
- [Cron Jobs](#cron-jobs)
- [Installation Guide](#installation-guide)
- [Verification Checklist](#verification-checklist)
- [Evaluation Questions](#evaluation-questions)
- [Useful Commands](#useful-commands)
- [Troubleshooting](#troubleshooting)
- [AI Usage](#ai-usage)
- [Resources](#resources)

---

# Project Overview

Born2beroot introduces the fundamental concepts of Linux system administration by requiring the creation of a secure virtual server from scratch.

The project emphasizes **security**, **system configuration**, **user management**, **networking**, and **automation**, rather than software development.

The virtual machine must comply with a strict set of security requirements defined in the project subject, including:

- Installing a minimal Debian or Rocky Linux system
- Creating encrypted partitions using Logical Volume Manager (LVM)
- Configuring SSH to listen on port **4242**
- Preventing direct root login through SSH
- Configuring a firewall
- Enforcing a strong password policy
- Configuring sudo according to strict security rules
- Creating users and groups
- Writing a monitoring script that periodically displays system information

Although the project appears simple, it introduces many of the technologies used in production Linux servers around the world.

---

# Learning Objectives

After completing this project, you should understand:

- Linux installation
- Virtualization
- Virtual machines
- Hypervisors
- Disk partitioning
- Logical Volume Manager (LVM)
- Linux filesystem hierarchy
- User and group management
- Password management
- PAM (Pluggable Authentication Modules)
- SSH
- Firewalls
- Network ports
- Secure remote administration
- sudo
- System services
- systemd
- Bash scripting
- Cron scheduling
- System monitoring
- Basic Linux security hardening

More importantly, this project teaches **how Linux systems are administered in real-world environments** rather than simply how to use Linux.

---

# Why does this project exist?

Most developers know how to write software.

Far fewer understand **where that software actually runs**.

Every web application, database, API, Docker container, Kubernetes cluster, or cloud deployment ultimately runs on an operating system.

Understanding how Linux works is therefore essential for:

- Software Engineers
- Backend Developers
- DevOps Engineers
- Cloud Engineers
- Site Reliability Engineers (SRE)
- Security Engineers
- System Administrators

Born2beroot provides the foundation upon which many later 42 projects—and many professional careers—are built.

Instead of treating Linux as a black box, this project encourages understanding what happens beneath the surface.

---

# Project Requirements

According to the official subject, the virtual machine must satisfy several mandatory requirements.

## Operating System

Choose one:

- Debian Stable (**recommended**)
- Rocky Linux

No graphical interface may be installed.

---

## Storage

The server must use:

- encrypted partitions
- Logical Volume Manager (LVM)

---

## SSH

The SSH server must:

- run on port **4242**
- refuse direct root login

---

## Firewall

Configure:

- UFW (Debian)

Only SSH on port **4242** should be accessible.

---

## Security

Implement:

- strong password policy
- sudo restrictions
- command logging
- password expiration
- password complexity rules

---

## Users

The system must contain:

- root
- your login user

Your user must belong to:

- sudo
- user42

---

## Monitoring

Create a Bash script named

```text
monitoring.sh
```

that periodically displays important system information using `wall`.

---

## README

The repository must also contain:

- README.md
- signature.txt

The README should explain:

- the project
- installation
- configuration
- operating system choice
- security choices
- comparisons requested by the subject
- useful resources

This document serves exactly that purpose.

---

# Virtualization

## What is Virtualization?

Imagine you own a very powerful computer.

Normally, that computer can run **only one operating system** at a time. If Windows is installed, then Windows controls all the hardware. If Debian is installed, then Debian controls all the hardware.

Virtualization changes this.

It allows a single physical computer to behave as if it were **many independent computers**, each running its own operating system.

Instead of buying multiple physical machines, we create **Virtual Machines (VMs)** that share the hardware of one computer.

Each virtual machine behaves like a completely separate computer, with its own:

- CPU
- RAM
- Hard disk
- Network card
- Operating System
- Users
- Files
- Services

Even though these components are virtual, the guest operating system cannot tell the difference.

---

## A Real-World Analogy

Imagine an apartment building.

```
                   Apartment Building
        ┌─────────────────────────────────┐
        │ Apartment 1 │ Apartment 2 │ Apartment 3 │
        └─────────────────────────────────┘
                  ▲          ▲          ▲
                  │          │          │
            Separate families living independently
```

Everyone shares the same building.

However,

- each apartment has its own furniture
- its own electricity usage
- its own rules
- its own residents

No apartment can directly access another.

Virtualization works the same way.

```
            Physical Computer

      CPU
      RAM
      SSD
      Network
            │
            ▼
     Hypervisor (VirtualBox)
            │
 ┌──────────┼──────────┐
 │          │          │
 ▼          ▼          ▼
Debian    Ubuntu    Windows
 VM         VM         VM
```

One physical computer.

Multiple isolated computers.

---

# Why was Virtualization Invented?

Before virtualization became popular, companies had to purchase one physical server for each application.

For example:

```
Database Server

Physical Machine #1

---------------------

Web Server

Physical Machine #2

---------------------

Mail Server

Physical Machine #3
```

Most of these machines were idle most of the time.

For example,

- CPU usage: 5%
- RAM usage: 20%

Yet each required:

- electricity
- cooling
- maintenance
- hardware upgrades
- rack space

This was extremely expensive.

Virtualization solved this problem by allowing many servers to share the same physical hardware.

Today, almost every data center, cloud provider, and enterprise infrastructure relies on virtualization.

---

# Advantages of Virtualization

Virtualization offers many benefits.

## Better Hardware Utilization

Instead of running one operating system per computer, multiple virtual machines share the available hardware.

This significantly improves CPU, memory, and storage utilization.

---

## Cost Reduction

Organizations save money by reducing the number of physical servers they need to purchase, power, cool, and maintain.

---

## Isolation

Every virtual machine is isolated.

If one VM crashes:

- the others continue running

If malware infects one VM:

- the others remain unaffected.

This isolation is one of virtualization's greatest strengths.

---

## Snapshots

A snapshot records the complete state of a virtual machine.

If something goes wrong, you can restore the VM to an earlier state within seconds.

> **Note:** The Born2beroot subject forbids having snapshots at the beginning of the evaluation, but they are extremely useful during development. Remove or delete them before your defense.

---

## Easy Testing

Need to experiment with a firewall?

Try a risky kernel configuration?

Install a new package?

You can safely do so inside a virtual machine without affecting your main operating system.

---

## Portability

A virtual machine is essentially a collection of files.

You can move it to another computer and continue using it exactly where you left off.

---

# Virtual Machine Components

A virtual machine emulates the essential hardware of a real computer.

Typical components include:

| Component | Description |
|-----------|-------------|
| Virtual CPU (vCPU) | Executes instructions using the host CPU |
| Virtual RAM | Memory allocated from the host |
| Virtual Disk | A file that behaves like a hard drive |
| Virtual Network Card | Provides network connectivity |
| BIOS/UEFI | Starts the virtual machine during boot |
| Virtual Display | Used for graphical output (if installed) |

Although these devices are virtual, the operating system interacts with them just like physical hardware.

---

# Host Operating System vs Guest Operating System

These terms are frequently used in virtualization.

## Host Operating System

The operating system installed directly on the physical computer.

Examples:

- Arch Linux
- Debian
- Windows
- macOS

The host owns the actual hardware.

---

## Guest Operating System

The operating system installed inside the virtual machine.

For this project, the guest operating system is:

- Debian Stable

The guest believes it owns the hardware, but all hardware access is managed by the hypervisor.

---

# How a Virtual Machine Boots

When you start a virtual machine, the process is very similar to booting a physical computer.

```
Power On VM
      │
      ▼
Virtual BIOS / UEFI
      │
      ▼
Bootloader (GRUB)
      │
      ▼
Linux Kernel
      │
      ▼
Systemd
      │
      ▼
Services Start

SSH

UFW

cron

AppArmor

...

      │
      ▼
Login Prompt
```

The boot process is almost identical to that of a real server.

---

# Virtual Disks

Unlike a physical computer, which uses an actual SSD or HDD, a virtual machine stores its disk inside a file.

For VirtualBox, this file usually has the extension:

```
.vdi
```

Other common formats include:

| Extension | Hypervisor |
|-----------|------------|
| .vdi | VirtualBox |
| .vmdk | VMware |
| .qcow2 | QEMU / UTM |
| .vhdx | Hyper-V |

To the guest operating system, this file appears to be a normal hard drive.

---

# Why Does 42 Use Virtualization?

The Born2beroot project focuses on learning Linux system administration, not on installing Linux directly on your personal computer.

Virtualization offers several advantages in this context:

- Protects your host operating system from accidental damage.
- Allows you to reinstall the server quickly if something goes wrong.
- Provides an environment similar to real production servers.
- Enables experimentation without risking your personal files.
- Makes evaluation consistent across all students.

By working inside a virtual machine, you gain practical experience administering a Linux server while keeping your primary system safe.

---

# Key Takeaways

- Virtualization allows multiple operating systems to run on a single physical computer.
- Each virtual machine behaves like an independent computer.
- A hypervisor manages access to the physical hardware.
- Virtual machines provide isolation, portability, and efficient resource utilization.
- Born2beroot uses virtualization to teach real-world Linux system administration in a safe, reproducible environment.

# Hypervisors

## What is a Hypervisor?

A **hypervisor**, also known as a **Virtual Machine Monitor (VMM)**, is the software layer responsible for creating, running, and managing virtual machines.

Think of it as the **manager** between the physical hardware and the virtual machines.

Without a hypervisor, virtualization would not be possible.

```
               Virtual Machine
          (Debian, Ubuntu, Windows)
                    │
                    ▼
              Hypervisor (VMM)
                    │
      ┌─────────────┼─────────────┐
      │             │             │
     CPU           RAM          Storage
                    │
                    ▼
             Physical Hardware
```

The hypervisor is responsible for:

- Creating virtual machines
- Allocating CPU cores
- Allocating RAM
- Managing virtual disks
- Managing networking
- Isolating virtual machines from one another
- Scheduling access to hardware resources

It ensures that every virtual machine behaves as though it owns the computer, even though multiple VMs are sharing the same hardware.

---

# Why Do We Need a Hypervisor?

Imagine installing Debian, Ubuntu, and Windows directly on the same hardware at the same time.

Each operating system would try to:

- Control the CPU
- Manage memory
- Access the disk
- Configure network devices

Chaos would result because operating systems are designed to have exclusive control over the hardware.

A hypervisor solves this problem by acting as an intermediary.

Instead of accessing the hardware directly, each guest operating system communicates with the hypervisor.

The hypervisor then safely coordinates access to the physical resources.

```
Without Hypervisor

Debian  ───────► Hardware
Ubuntu  ───────► Hardware
Windows ───────► Hardware

Conflict!

----------------------------------------

With Hypervisor

Debian
          │
Ubuntu    ├──► Hypervisor ───► Hardware
          │
Windows
```

---

# Types of Hypervisors

Hypervisors are generally divided into two categories:

- Type 1 (Bare-Metal)
- Type 2 (Hosted)

Understanding the difference is important because the Born2beroot subject asks you to know how virtualization works.

---

# Type 1 Hypervisor (Bare-Metal)

A **Type 1 Hypervisor** runs **directly on the physical hardware**.

There is **no traditional operating system** between the hardware and the hypervisor.

```
Applications

Virtual Machines

──────────────

Type 1 Hypervisor

──────────────

CPU
RAM
Disk
Network

──────────────

Physical Hardware
```

Since the hypervisor has direct access to the hardware, it provides:

- Better performance
- Lower latency
- Better scalability
- Improved security
- Enterprise-grade reliability

This is why most data centers and cloud providers use Type 1 hypervisors.

### Advantages

- Near-native performance
- Efficient resource management
- Excellent isolation
- High availability
- Designed for production environments

### Disadvantages

- More complex to configure
- Usually intended for servers rather than personal computers
- Requires dedicated hardware

### Examples

- VMware ESXi
- Microsoft Hyper-V Server
- Xen
- Citrix Hypervisor

---

# Type 2 Hypervisor (Hosted)

A **Type 2 Hypervisor** runs **on top of an existing operating system**.

```
Applications

Virtual Machine

──────────────

VirtualBox

──────────────

Host Operating System

Windows

Linux

macOS

──────────────

Physical Hardware
```

Instead of communicating directly with the hardware, the hypervisor asks the host operating system to perform hardware operations.

For example:

```
Debian VM

↓

VirtualBox

↓

Windows

↓

CPU
```

Because every request passes through the host operating system, there is a small performance overhead.

However, Type 2 hypervisors are much easier to install and are ideal for development, testing, and learning.

---

# Advantages of Type 2 Hypervisors

- Easy to install
- Beginner friendly
- Great for software development
- Perfect for testing
- Convenient snapshots
- No dedicated server required

This is exactly why 42 uses VirtualBox for Born2beroot.

---

# Disadvantages of Type 2 Hypervisors

Since requests pass through the host operating system:

- Slightly lower performance
- Higher resource usage
- Depends on the stability of the host OS
- Not ideal for very large production workloads

For a learning project like Born2beroot, these disadvantages are negligible.

---

# Type 1 vs Type 2

| Feature | Type 1 | Type 2 |
|----------|--------|--------|
| Runs on hardware | ✅ Yes | ❌ No |
| Requires host OS | ❌ No | ✅ Yes |
| Performance | Excellent | Very Good |
| Complexity | Higher | Lower |
| Common Usage | Data Centers | Personal Computers |
| Best For | Production | Development & Learning |

---

# Why is VirtualBox a Type 2 Hypervisor?

VirtualBox is installed as an application on your existing operating system.

For example:

```
Arch Linux

↓

VirtualBox

↓

Debian VM
```

or

```
Windows

↓

VirtualBox

↓

Debian VM
```

VirtualBox relies on the host operating system to interact with the hardware, making it a **Type 2 (Hosted) Hypervisor**.

This is why it is easy to install and commonly used in educational environments.

---

# What About KVM?

KVM (**Kernel-based Virtual Machine**) is an interesting case.

Technically, KVM is built directly into the Linux kernel.

When enabled, the Linux kernel itself becomes a hypervisor.

```
Virtual Machines

↓

KVM

↓

Linux Kernel

↓

Hardware
```

Although KVM runs within Linux, it operates at the kernel level and has direct access to hardware virtualization features provided by modern CPUs (Intel VT-x or AMD-V).

Because of this architecture, KVM delivers performance very close to traditional Type 1 hypervisors.

Many professionals describe KVM as **"Type 1-like"** because of its efficiency and widespread use in enterprise virtualization.

Large cloud providers and virtualization platforms such as OpenStack commonly rely on KVM.

---

# Which Hypervisors Are Used in Industry?

Different environments use different hypervisors depending on their needs.

| Hypervisor | Type | Common Usage |
|------------|------|--------------|
| VirtualBox | Type 2 | Learning, Development |
| VMware Workstation | Type 2 | Development |
| VMware ESXi | Type 1 | Enterprise Data Centers |
| Hyper-V | Type 1 | Windows Server Environments |
| Xen | Type 1 | Cloud Infrastructure |
| KVM | Kernel-Based | Linux Servers & Cloud Platforms |

---

# Which Hypervisor Does Born2beroot Use?

According to the project subject:

- **VirtualBox** is the recommended hypervisor on most platforms.
- **UTM** is recommended for Apple Silicon (M1/M2/M3) Macs because VirtualBox support has historically been limited on ARM-based macOS.

Regardless of which hypervisor is used, the objective of the project remains the same: install and securely configure a Linux server inside a virtual machine.

---

# Key Takeaways

- A hypervisor is the software that creates and manages virtual machines.
- Without a hypervisor, virtualization is not possible.
- Type 1 hypervisors run directly on hardware and are used in enterprise environments.
- Type 2 hypervisors run on top of a host operating system and are ideal for development and education.
- VirtualBox is a Type 2 hypervisor.
- KVM is integrated into the Linux kernel and provides near-native virtualization performance.
- Born2beroot uses VirtualBox (or UTM on Apple Silicon) to provide a safe, isolated environment for learning Linux system administration.

# Operating Systems

Before choosing between Debian and Rocky Linux, it's important to understand what an operating system actually is.

## What is an Operating System?

An **Operating System (OS)** is the software that manages a computer's hardware and provides services for applications.

It acts as the bridge between the user (or applications) and the physical hardware.

Without an operating system, software would need to communicate directly with the CPU, memory, storage, and other hardware devices.

An operating system is responsible for:

- Managing processes
- Managing memory
- Managing storage
- Managing users and permissions
- Managing networking
- Managing filesystems
- Providing security
- Scheduling CPU time
- Managing hardware drivers

```
             User

              │

Applications (Firefox, SSH, Bash)

              │

      Operating System

              │

CPU • RAM • Disk • Network • GPU
```

For the Born2beroot project, the operating system will be installed inside a virtual machine.

---

# What is Linux?

Linux is **not** an operating system by itself.

Linux is a **kernel**.

The **kernel** is the core component of an operating system.

It is responsible for:

- communicating with hardware
- managing memory
- scheduling processes
- handling filesystems
- providing system calls

A complete Linux operating system consists of:

```
Applications

↓

System Utilities

↓

GNU Tools

↓

Linux Kernel

↓

Hardware
```

Because the Linux kernel is open source, anyone can build an operating system around it.

These operating systems are called **Linux distributions**.

---

# What is a Linux Distribution?

A Linux distribution (or **distro**) is a complete operating system built around the Linux kernel.

A distribution usually includes:

- Linux kernel
- package manager
- installer
- GNU utilities
- shell
- security tools
- repositories
- documentation

Some popular Linux distributions include:

| Distribution | Primary Use |
|--------------|-------------|
| Debian | Stability |
| Ubuntu | Desktop & Server |
| Fedora | Latest Features |
| Rocky Linux | Enterprise |
| Arch Linux | Rolling Release |
| openSUSE | Enterprise & Desktop |
| Alpine Linux | Containers |
| Kali Linux | Security Testing |

Although they all use the Linux kernel, they differ in philosophy, release cycle, software versions, package managers, and target audience.

---

# Why Does the Subject Allow Debian or Rocky Linux?

The Born2beroot subject allows two operating systems:

- Debian
- Rocky Linux

These were chosen because they represent two of the most influential Linux families.

```
                 Linux

         ┌────────┴────────┐

     Debian Family     Red Hat Family

         │                  │

     Debian            RHEL

         │                  │

      Ubuntu         Rocky Linux

                      AlmaLinux

                      Fedora
```

Learning either one provides a strong foundation for Linux system administration.

---

# Debian

Debian is one of the oldest and most respected Linux distributions.

It was created in **1993** by **Ian Murdock**.

Unlike many commercial operating systems, Debian is developed by a worldwide community of volunteers.

Its primary goals are:

- stability
- reliability
- security
- free software

Debian values stability over having the newest software versions.

This is why many servers run Debian for years without major issues.

---

## Why Did I Choose Debian?

For this project, I chose Debian because:

- Extensive documentation
- Huge community support
- Stable package repositories
- Predictable behavior
- Excellent compatibility with VirtualBox
- Beginner-friendly package management
- Large number of tutorials and troubleshooting resources

Debian is an excellent choice for learning Linux administration because it prioritizes correctness and stability over bleeding-edge features.

---

# Rocky Linux

Rocky Linux is an enterprise Linux distribution released in **2021**.

It was created after Red Hat changed the direction of CentOS.

Rocky Linux aims to be **100% compatible with Red Hat Enterprise Linux (RHEL)**.

This makes it an excellent choice for enterprise servers.

Many companies that previously used CentOS migrated to Rocky Linux.

---

## Why Companies Use Rocky Linux

Rocky Linux is commonly used because it offers:

- Enterprise stability
- Long-term support
- Compatibility with RHEL
- Excellent security
- Professional server ecosystem

If you plan to work with enterprise Linux systems, knowledge of Rocky Linux is highly valuable.

---

# Debian vs Rocky Linux

| Feature | Debian | Rocky Linux |
|----------|---------|-------------|
| Family | Debian | Red Hat |
| Package Manager | APT | DNF |
| Package Format | .deb | .rpm |
| Primary Goal | Stability | Enterprise Stability |
| Community | Large | Growing |
| Enterprise Adoption | High | Very High |
| Beginner Friendly | Excellent | Good |
| Learning Resources | Extensive | Extensive |

Both are excellent operating systems.

Neither is objectively "better"; they simply target different ecosystems.

---

# Package Managers

A package manager installs, updates, removes, and manages software.

Instead of downloading programs manually from websites, Linux distributions install software from trusted repositories.

For example:

```
Install Git

↓

Package Manager

↓

Downloads package

↓

Verifies package

↓

Installs package

↓

Resolves dependencies
```

Each Linux family uses its own package manager.

| Distribution | Package Manager |
|--------------|-----------------|
| Debian | apt |
| Ubuntu | apt |
| Rocky Linux | dnf |
| Fedora | dnf |
| Arch Linux | pacman |

---

# apt vs aptitude

The Born2beroot evaluation frequently includes questions about the difference between **apt** and **aptitude**.

Although both install software on Debian-based systems, they are not identical.

## apt

`apt` is the modern command-line package manager used by Debian.

Examples:

```bash
sudo apt update

sudo apt upgrade

sudo apt install nginx
```

Advantages:

- Fast
- Simple
- Officially recommended
- Installed by default
- Used in most documentation

---

## aptitude

`aptitude` is an alternative package manager.

Originally, it provided more advanced dependency resolution than `apt`.

It also includes an interactive text-based interface.

Example:

```bash
sudo aptitude install nginx
```

Advantages:

- Better dependency conflict resolution
- Interactive interface
- Advanced package searching

Disadvantages:

- Not installed by default
- Less commonly used today

---

# Which One Should You Use?

For Born2beroot, **apt** is the preferred choice because:

- It is installed by default.
- It is the standard tool in Debian documentation.
- Most administrators use it for everyday package management.

`aptitude` remains a powerful tool, but its advanced features are needed less often because `apt` has improved significantly over the years.

---

# Why Does the Subject Ask About apt and aptitude?

The project is not testing whether you can memorize commands.

It is testing whether you understand that Linux provides multiple tools to accomplish the same task and that each tool has its own design goals.

Being able to explain *why* you chose `apt` demonstrates a deeper understanding than simply knowing the command syntax.

---

# Key Takeaways

- An operating system manages hardware and provides services for applications.
- Linux is a kernel, not a complete operating system.
- A Linux distribution combines the Linux kernel with tools, utilities, and a package manager.
- Debian emphasizes stability, simplicity, and community support.
- Rocky Linux emphasizes enterprise compatibility and long-term reliability.
- Debian uses the `apt` package manager, while Rocky Linux uses `dnf`.
- Although both `apt` and `aptitude` install software, `apt` is the standard choice for modern Debian systems and for this project.

# Virtualization Software

To complete the Born2beroot project, we first need software capable of creating and managing virtual machines.

This software is called a **hypervisor**.

The 42 subject recommends using:

- **VirtualBox** (most platforms)
- **UTM** (Apple Silicon Macs)

Although both can run Debian successfully, they are built on different technologies and target different use cases.

---

# What is VirtualBox?

VirtualBox is a free and open-source virtualization software developed by Oracle.

It is a **Type 2 (Hosted) Hypervisor**, meaning it runs as an application on top of an existing operating system.

For example:

```
+----------------------------------+
|           Debian VM              |
+----------------------------------+
|          VirtualBox              |
+----------------------------------+
|   Windows / Linux / macOS Host   |
+----------------------------------+
|         Physical Hardware         |
+----------------------------------+
```

Instead of interacting directly with the hardware, VirtualBox asks the host operating system to perform hardware operations on behalf of the guest.

This makes VirtualBox:

- Easy to install
- Beginner-friendly
- Cross-platform
- Perfect for development and education

It is one of the most popular virtualization tools used by students and software developers.

---

# Features of VirtualBox

VirtualBox provides many features that make virtualization practical.

## Multiple Operating Systems

Run several operating systems simultaneously.

Example:

```
Host (Arch Linux)

├── Debian VM
├── Ubuntu VM
├── Windows VM
└── Fedora VM
```

Each virtual machine is completely isolated.

---

## Virtual Hardware

VirtualBox emulates common hardware devices, including:

- CPU
- RAM
- Hard disks
- Optical drives
- Network adapters
- USB controllers
- Audio devices
- BIOS/UEFI

The guest operating system sees these as if they were real hardware.

---

## Snapshots

VirtualBox can save the complete state of a virtual machine.

This includes:

- Memory
- Disk
- Device state

You can later restore the VM to exactly the same state.

This is extremely useful while learning.

> **Note:** Remove snapshots before the final evaluation if required by your campus rules.

---

## Shared Clipboard

Allows copying and pasting text between the host and guest.

Useful during development, but not required for the project.

---

## Shared Folders

VirtualBox can expose a host directory inside the guest operating system.

This simplifies transferring files between the host and VM.

---

## Networking Modes

VirtualBox supports several networking configurations.

The most common are:

- NAT
- Bridged Adapter
- Host-Only Adapter
- Internal Network

For Born2beroot, **NAT** is usually sufficient.

---

# What is UTM?

UTM is a virtualization application designed primarily for macOS.

It is especially popular on Apple Silicon (M1, M2, M3, and newer) because it provides excellent support for ARM-based systems.

Unlike VirtualBox, UTM is built on top of **QEMU**, one of the most powerful open-source virtualization projects.

```
Debian VM

↓

UTM

↓

QEMU

↓

Apple macOS

↓

Apple Silicon Hardware
```

UTM can perform both:

- Virtualization
- Emulation

This distinction is important.

---

# Virtualization vs Emulation

Although these terms are often confused, they describe different technologies.

## Virtualization

The guest operating system uses the same CPU architecture as the host.

Example:

Host:

```
Intel x86_64
```

Guest:

```
Debian x86_64
```

Because both use the same architecture, instructions can execute almost directly on the CPU.

Performance is close to native.

---

## Emulation

The guest operating system uses a **different** CPU architecture.

Example:

Host:

```
Apple ARM
```

Guest:

```
Windows x86
```

The emulator must translate every instruction from one architecture to another.

This translation is computationally expensive, making emulation significantly slower than virtualization.

---

# VirtualBox vs UTM

| Feature | VirtualBox | UTM |
|----------|------------|-----|
| Platform | Windows, Linux, macOS | macOS |
| Hypervisor Type | Type 2 | QEMU-based |
| Apple Silicon Support | Limited | Excellent |
| x86 Virtualization | Excellent | Excellent |
| ARM Support | Limited | Excellent |
| Ease of Use | Excellent | Excellent |
| Intended Audience | General Purpose | Especially Mac Users |

Both applications are capable of completing Born2beroot successfully.

The choice depends mainly on the host operating system.

---

# What is KVM?

KVM stands for **Kernel-based Virtual Machine**.

Unlike VirtualBox, KVM is integrated directly into the Linux kernel.

When KVM is enabled, the Linux kernel itself becomes a hypervisor.

```
Virtual Machine

↓

KVM Module

↓

Linux Kernel

↓

Hardware
```

Because KVM operates inside the kernel, it has very low overhead and delivers near-native performance.

---

# Why is KVM So Popular?

Many enterprise virtualization platforms rely on KVM because it offers:

- High performance
- Excellent scalability
- Strong security
- Open-source licensing
- Integration with Linux

It powers many cloud infrastructures, including:

- OpenStack deployments
- Enterprise virtualization clusters
- Private cloud environments

---

# Hardware Virtualization (Intel VT-x & AMD-V)

Modern CPUs include hardware features specifically designed for virtualization.

Intel calls this technology:

- **Intel VT-x**

AMD calls it:

- **AMD-V**

Without these technologies, virtualization would be much slower because the hypervisor would need to emulate many privileged CPU instructions in software.

Hardware-assisted virtualization allows guest operating systems to execute most instructions directly on the processor while still remaining isolated.

This greatly improves performance.

---

# Why Does Born2beroot Use Virtual Machines?

Virtual machines provide an ideal learning environment because they allow students to:

- Install Linux safely
- Experiment without risking the host operating system
- Practice server administration
- Recover from mistakes quickly
- Simulate a real production server

In professional environments, the same concepts are used to host websites, databases, APIs, and cloud services.

Although Born2beroot runs inside a virtual machine, the Linux administration skills learned in this project directly apply to physical servers and cloud infrastructure.

---

# Key Takeaways

- A hypervisor creates and manages virtual machines.
- VirtualBox is a Type 2 hypervisor that runs on top of a host operating system.
- UTM is a QEMU-based virtualization application designed primarily for macOS, especially Apple Silicon.
- Virtualization executes guest code directly on compatible hardware, while emulation translates instructions between different CPU architectures.
- KVM is integrated into the Linux kernel and provides near-native virtualization performance.
- Intel VT-x and AMD-V are hardware virtualization technologies that significantly improve VM performance.

# Disk Partitioning

Before installing Debian, one of the first decisions you'll make is how the virtual disk should be organized.

Although the virtual machine sees a single hard disk, Linux rarely stores everything in one large partition. Instead, the disk is divided into multiple partitions, each serving a different purpose.

Understanding disk partitioning is essential because the Born2beroot subject requires the use of **Logical Volume Manager (LVM)** on top of disk partitions.

---

# What is a Disk?

A **disk** is a storage device used to permanently store data.

In a physical computer, this could be:

- Hard Disk Drive (HDD)
- Solid State Drive (SSD)
- NVMe SSD

Inside a virtual machine, however, the "disk" is actually a file created by the hypervisor.

For VirtualBox, this is usually a:

```
.vdi
```

file.

Although it's just a file on your host computer, Debian treats it exactly like a real hard drive.

```
Host Computer

VirtualBox

Debian.vdi

↓

Inside the VM

/dev/sda
```

Linux has no idea that the disk is virtual.

---

# Why Partition a Disk?

Imagine buying a huge warehouse.

You could throw everything into one giant room:

- clothes
- furniture
- food
- electronics

Finding anything would quickly become a nightmare.

Instead, warehouses create separate sections.

A disk partition works the same way.

Instead of one huge storage area, the disk is divided into multiple independent sections.

Each partition can have:

- its own filesystem
- its own purpose
- its own permissions
- its own mount point

This organization improves:

- security
- reliability
- maintenance
- recovery

---

# What is a Partition?

A **partition** is a logical division of a physical disk.

Although there is only one physical disk, the operating system treats each partition as if it were an independent disk.

Example:

```
Physical Disk

+--------------------------------------------------+

Partition 1

Partition 2

Partition 3

Partition 4

+--------------------------------------------------+
```

Linux sees these as separate block devices.

For example:

```
/dev/sda1

/dev/sda2

/dev/sda3
```

Each partition can be formatted independently.

---

# Why Not Put Everything in One Partition?

Technically, you can.

However, separating important directories provides several advantages.

Suppose your log files suddenly grow very large.

If everything is stored in the root filesystem:

```
/

100% Full
```

The entire operating system may stop functioning correctly.

Instead:

```
/

40%

---------------------

/var

100%
```

Only `/var` becomes full while the rest of the system continues to operate.

This is one reason servers commonly use multiple partitions.

---

# Partition Tables

Before partitions can exist, the disk needs a **partition table**.

A partition table describes:

- where each partition begins
- where each partition ends
- its size
- its type

The two most common partition table formats are:

- MBR
- GPT

---

# MBR (Master Boot Record)

MBR is the older partitioning scheme.

It has several limitations.

## Advantages

- Very widely supported
- Simple
- Compatible with older BIOS systems

## Limitations

- Maximum disk size of approximately 2 TB
- Maximum of four primary partitions
- Older design

Because of these limitations, MBR is gradually being replaced by GPT.

---

# GPT (GUID Partition Table)

GPT is the modern partition table used by most current systems.

Advantages include:

- Supports disks larger than 2 TB
- Supports many more partitions
- Better reliability
- Redundant partition tables
- Improved recovery

GPT is recommended for modern systems.

---

# Primary vs Logical Partitions

This topic frequently appears during the Born2beroot evaluation.

## Primary Partition

A primary partition is a partition that exists directly in the partition table.

Originally, MBR allowed only four primary partitions.

Example:

```
Disk

Primary

Primary

Primary

Primary
```

---

## The Problem

What if you needed five partitions?

MBR couldn't create another primary partition.

This limitation led to the introduction of **extended** and **logical** partitions.

---

## Extended Partition

An extended partition is a special partition that acts as a container.

Instead of storing files directly, it contains logical partitions.

```
Disk

Primary

Primary

Extended

│

├── Logical

├── Logical

└── Logical
```

---

## Logical Partition

A logical partition exists inside an extended partition.

Functionally, it behaves almost the same as a primary partition.

The main difference is historical—it was created to overcome the four-primary-partition limit of MBR.

---

# Primary vs Logical Comparison

| Feature | Primary | Logical |
|----------|----------|----------|
| Exists directly in partition table | ✅ | ❌ |
| Can boot an operating system | ✅ | Usually Yes (with modern bootloaders) |
| MBR Limit | Maximum 4 | Many |
| Location | Directly on disk | Inside extended partition |

With GPT, this distinction is largely obsolete because GPT allows many partitions without needing logical partitions.

---

# Filesystems

A partition by itself is just empty space.

Before Linux can store files on it, the partition must be formatted with a **filesystem**.

A filesystem defines:

- how files are stored
- how directories are organized
- how free space is tracked
- how permissions are managed

Without a filesystem, Linux cannot read or write data.

---

# Common Linux Filesystems

## ext4

The default filesystem for most Linux distributions.

Advantages:

- Stable
- Reliable
- Fast
- Journaling support
- Excellent tooling

Born2beroot commonly uses **ext4**.

---

## swap

Swap is **not** a traditional filesystem.

Instead, it is disk space used as virtual memory.

When RAM becomes full:

```
RAM

↓

Swap
```

This prevents applications from crashing immediately due to insufficient memory.

However, swap is much slower than physical RAM because it relies on disk storage.

---

# Mount Points

Linux does not assign drive letters like Windows.

Instead, every partition is attached to a directory called a **mount point**.

Example:

```
/

|

+-- home

|

+-- var

|

+-- boot
```

When `/home` is mounted, all user home directories are stored on that partition.

This allows different parts of the filesystem to reside on separate partitions while appearing as a single directory tree.

---

# Why Does Born2beroot Use Multiple Partitions?

The project encourages separating important directories to improve:

- security
- organization
- fault isolation
- maintenance

For example:

| Partition | Purpose |
|-----------|---------|
| `/` | Root filesystem containing the operating system |
| `/boot` | Bootloader and kernel files |
| `/home` | User home directories |
| `swap` | Virtual memory |
| `/var` | Logs, caches, and variable application data |

By isolating these directories, a problem affecting one partition is less likely to impact the rest of the system.

---

# Where Does LVM Fit?

So far we've discussed **traditional partitions**.

However, traditional partitions have a major drawback:

Their sizes are fixed.

Suppose `/home` is allocated 5 GB and later requires 20 GB.

With traditional partitioning, resizing can be difficult and sometimes risky.

This is precisely the problem that **Logical Volume Manager (LVM)** was designed to solve.

Instead of allocating fixed partitions, LVM introduces a flexible storage layer that allows partitions to grow, shrink, and be managed much more easily.

The next chapter explores LVM in detail.

---

# Key Takeaways

- A disk stores data permanently.
- A partition is a logical division of a disk.
- Partitions improve organization, reliability, and security.
- MBR is the traditional partition table; GPT is the modern replacement.
- Primary and logical partitions mainly exist due to MBR limitations.
- A filesystem organizes data inside a partition.
- Linux mounts partitions into a single directory tree rather than assigning drive letters.
- Born2beroot uses multiple partitions as the foundation for a secure and maintainable Linux server.
- LVM builds on top of partitions to provide flexible storage management.

# Logical Volume Manager (LVM)

## What is LVM?

**Logical Volume Manager (LVM)** is a storage management layer that sits between the physical disk partitions and the filesystem.

Instead of creating fixed partitions directly on the disk, LVM introduces an abstraction layer that allows storage to be managed much more flexibly.

Think of LVM as a storage manager.

Instead of saying:

> "This partition is permanently 10 GB."

You say:

> "Create a storage pool, then allocate space from that pool whenever it's needed."

This makes resizing, expanding, and reorganizing storage much easier.

---

# Why Was LVM Created?

Traditional partitioning has one major problem:

**Partitions have fixed sizes.**

Imagine you create these partitions:

```
/          10 GB
/home       5 GB
/var        5 GB
```

Several months later:

```
/home
100% Full

/var
10% Used

/
30% Used
```

Although plenty of free space exists on the disk, `/home` cannot use it because its partition size was fixed during installation.

Without LVM, resizing partitions can be:

- complicated
- risky
- time-consuming
- sometimes impossible while the system is running

LVM was designed to solve exactly this problem.

---

# The Traditional Approach

Without LVM:

```
Physical Disk

+-----------------------------------------+

Partition 1   Partition 2   Partition 3

10 GB         5 GB          5 GB

+-----------------------------------------+
```

Each partition has a fixed size.

Changing those sizes later is difficult.

---

# The LVM Approach

With LVM:

```
Physical Disk

↓

Physical Volume (PV)

↓

Volume Group (VG)

↓

Logical Volumes (LV)

↓

Filesystem

↓

Directories
```

Instead of creating fixed partitions, storage passes through several layers.

Each layer has a specific purpose.

---

# The Three Main Components

LVM is built around three concepts:

- Physical Volumes (PV)
- Volume Groups (VG)
- Logical Volumes (LV)

Understanding these three layers is the key to understanding LVM.

---

# Step 1 — Physical Volume (PV)

A **Physical Volume** is the lowest layer of LVM.

It represents a physical storage device that LVM can use.

This can be:

- an entire disk
- a partition
- another block device

Example:

```
/dev/sda2
```

After initialization:

```
/dev/sda2

↓

Physical Volume (PV)
```

The data itself has not changed.

LVM has simply marked this partition as available for use.

Think of a Physical Volume as a **building block** that contributes storage to LVM.

---

# Step 2 — Volume Group (VG)

A **Volume Group** is a storage pool created by combining one or more Physical Volumes.

```
Disk A

↓

PV

Disk B

↓

PV

Disk C

↓

PV

        │
        ▼

Volume Group

Total Capacity = Sum of All PVs
```

Instead of thinking about individual disks, you now think about one large storage pool.

For example:

```
PV1 = 20 GB

PV2 = 30 GB

PV3 = 50 GB

↓

VG = 100 GB
```

LVM no longer cares where the storage physically resides.

It only sees one large pool.

---

# Step 3 — Logical Volume (LV)

Logical Volumes are created from the free space inside a Volume Group.

```
Volume Group

100 GB

↓

Logical Volume

Root

30 GB

Home

20 GB

Var

15 GB

Swap

8 GB
```

To Linux, a Logical Volume looks exactly like a normal partition.

For example:

```
/dev/mapper/debian--vg-root

/dev/mapper/debian--vg-home
```

The operating system doesn't need to know that these are logical volumes rather than traditional partitions.

---

# Complete LVM Workflow

```
Physical Disk

↓

Partition

↓

Physical Volume

↓

Volume Group

↓

Logical Volume

↓

Filesystem (ext4)

↓

Mount Point

↓

/home

/var

/
```

Every layer has a specific responsibility.

---

# Real Example

Imagine your virtual disk is 30 GB.

Traditional partitioning:

```
30 GB

Root 20 GB

Home 10 GB
```

Later:

```
Root

95%

Home

5%
```

You wish you could borrow space from `/home`.

With traditional partitions, that's difficult.

---

With LVM:

```
Volume Group

30 GB

↓

Root

20 GB

↓

Home

10 GB
```

Need more space?

```
Volume Group

30 GB

↓

Root

25 GB

↓

Home

5 GB
```

Only a few LVM commands are needed.

No disk repartitioning.

No reinstalling Linux.

---

# Why Does Born2beroot Require LVM?

The project isn't testing whether you can resize partitions.

It's introducing you to a technology used on real Linux servers.

System administrators prefer LVM because it provides:

- flexibility
- scalability
- easier maintenance
- simpler backups
- easier disk upgrades

Many enterprise Linux servers use LVM for exactly these reasons.

---

# Advantages of LVM

## Easy Resizing

Logical volumes can often be expanded without reinstalling the operating system.

---

## Multiple Physical Disks

A Volume Group can combine several disks into one storage pool.

```
Disk 1

20 GB

+

Disk 2

40 GB

↓

VG

60 GB
```

---

## Better Storage Management

Instead of worrying about individual disks, administrators manage one storage pool.

---

## Easier Hardware Upgrades

Need a larger disk?

Add another Physical Volume to the Volume Group.

The operating system continues working normally.

---

## Snapshots

LVM supports snapshots.

A snapshot records the state of a logical volume at a specific moment.

This is useful for:

- backups
- testing
- recovery

---

# Disadvantages of LVM

Although LVM is extremely powerful, it isn't perfect.

Some disadvantages include:

- Slightly more complex than traditional partitions
- Additional management layer
- More concepts to learn
- Recovery can be more complicated if metadata becomes corrupted

For personal desktop computers, LVM may be unnecessary.

For servers, however, its benefits usually outweigh these disadvantages.

---

# LVM in Born2beroot

A typical Debian installation for Born2beroot may look like:

```
Virtual Disk

↓

Physical Volume

↓

Volume Group

debian-vg

↓

Logical Volumes

root

home

var

swap
```

Each Logical Volume is formatted with an appropriate filesystem and mounted at its designated mount point.

This layout provides both organization and flexibility.

---

# Traditional Partitions vs LVM

| Feature | Traditional Partitions | LVM |
|----------|------------------------|-----|
| Fixed Sizes | ✅ Yes | ❌ No |
| Easy Resizing | ❌ Difficult | ✅ Easy |
| Multiple Disks | ❌ Limited | ✅ Supported |
| Storage Pool | ❌ No | ✅ Yes |
| Snapshots | ❌ No | ✅ Yes |
| Enterprise Usage | Moderate | Very Common |

---

# Common LVM Commands

Although the Debian installer performs most LVM setup automatically, these commands are useful to know.

View Physical Volumes:

```bash
sudo pvs
```

View Volume Groups:

```bash
sudo vgs
```

View Logical Volumes:

```bash
sudo lvs
```

Display complete information:

```bash
sudo lvdisplay
sudo vgdisplay
sudo pvdisplay
```

These commands are frequently used during troubleshooting and system administration.

---

# 💡 Evaluation Tip

If your evaluator asks:

> **"What is LVM?"**

A strong answer is:

> LVM (Logical Volume Manager) is a storage management layer that sits between physical partitions and the filesystem. It groups one or more physical volumes into a storage pool called a Volume Group, from which flexible Logical Volumes can be created, resized, and managed more easily than traditional partitions.

Avoid answering only:

> "It's used to resize partitions."

That's true, but it doesn't explain what LVM actually is.

---

# 🔬 Behind the Scenes

When you create a Logical Volume, Linux does **not** create a new physical partition.

Instead, LVM stores metadata describing:

- which Physical Volumes exist
- how they form a Volume Group
- where each Logical Volume begins and ends

When the Linux kernel boots, the **device mapper** (`dm`) reads this metadata and exposes Logical Volumes as block devices under `/dev/mapper/`.

To the filesystem, these devices behave just like normal partitions—even though they're assembled dynamically from the underlying storage.

---

# Key Takeaways

- LVM adds a flexible storage management layer between partitions and filesystems.
- The three building blocks of LVM are **Physical Volumes (PV)**, **Volume Groups (VG)**, and **Logical Volumes (LV)**.
- A Volume Group acts as a storage pool from which Logical Volumes are created.
- Logical Volumes behave like traditional partitions but are much easier to resize and manage.
- LVM is widely used on enterprise Linux servers because it simplifies storage management and future expansion.

