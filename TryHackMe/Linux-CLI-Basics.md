# 🐧 Linux CLI Basics

## 📚 Overview

Completed the **Linux CLI Basics** room on TryHackMe, where I learned how to interact with Linux through the Command Line Interface (CLI).

Through a hands-on scenario as a new Cyber Operations Support Team intern, I practiced navigating the Linux filesystem, locating files, reading file contents, gathering system information, and using essential Linux commands that cybersecurity professionals rely on daily.

This room provided my first practical experience working inside a Linux environment entirely through the terminal.

---

## 🎯 Learning Objectives

✅ Understand what the Linux terminal is and why it is important

✅ Navigate the Linux filesystem using command-line tools

✅ Locate files using search commands

✅ Read and inspect files from the terminal

✅ Gather system information

✅ Understand Linux directory structures

✅ Build confidence using the Linux command line

---

# 💻 What Is The Linux Terminal?

The Linux Terminal is a text-based interface that allows users to communicate directly with the operating system.

Unlike graphical interfaces that rely on clicking buttons and menus, the terminal enables users to perform tasks using commands.

### Why Cybersecurity Professionals Use The Terminal

- Faster than graphical interfaces
- Greater control over systems
- Essential for server administration
- Many security tools operate exclusively through the CLI
- Useful for automation and scripting

### Key Takeaway

The terminal is one of the most important tools in cybersecurity and Linux administration.

---

# 📂 Linux File System Navigation

One of the first skills I learned was how to move around the Linux filesystem.

## Display Current Directory

```bash
pwd
```

### Example Output

```text
/home/ubuntu
```

The `pwd` command stands for:

**Print Working Directory**

It displays the current location within the filesystem.

---

## List Files and Directories

```bash
ls
```

Displays files and folders in the current directory.

### Detailed Listing

```bash
ls -l
```

Provides:

- File permissions
- Ownership
- File size
- Modification dates

### View Hidden Files

```bash
ls -al
```

I learned that hidden files in Linux begin with a period (`.`).

Examples:

```text
.bashrc
.profile
.Xauthority
```

---

## Change Directories

### Move Into A Folder

```bash
cd Documents
```

### Move Back One Directory

```bash
cd ..
```

This helps navigate through the filesystem hierarchy.

---

# 🔍 Finding Files

I learned how to search for files using the powerful `find` command.

### Example

```bash
find ~ -name mission_brief.txt
```

### Command Breakdown

- `find` = search utility
- `~` = home directory
- `-name` = search by filename

This command searches the entire home directory for a specific file.

### Practical Exercise

Located:

```text
mission_brief.txt
```

using the `find` command and navigated to its location.

---

# 📖 Reading Files

To display the contents of a file, I used:

```bash
cat filename.txt
```

### Example

```bash
cat mission_brief.txt
```

The `cat` command allows quick inspection of text files directly from the terminal.

### Practical Exercise

Used the command to read mission instructions and obtain challenge flags.

---

# 📝 Linux System Information

Cybersecurity professionals often need to understand the systems they are investigating.

I learned several commands used for gathering system information.

---

## Current User

```bash
whoami
```

### Example Output

```text
ubuntu
```

Displays the currently logged-in user.

---

## Operating System & Kernel Information

```bash
uname -a
```

Displays:

- Kernel name
- Hostname
- Kernel version
- System architecture
- Operating system details

### Example

```text
Linux tryhackme x86_64 GNU/Linux
```

---

## Storage Information

```bash
df -h
```

Displays disk usage in a human-readable format.

### Information Obtained

- Total disk space
- Used space
- Available space
- Disk usage percentage

This command is useful when investigating storage-related issues.

---

# ⚙️ Linux Configuration Files

Linux stores many important system files inside:

```text
/etc
```

I learned how to navigate to this directory:

```bash
cd /etc
```

and inspect files using:

```bash
cat os-release
```

---

## Viewing Linux Distribution Information

```bash
cat /etc/os-release
```

Provides detailed information about the distribution, including:

- Distribution name
- Version
- Codename
- Vendor information

### Example

```text
Ubuntu 24.04.1 LTS
```

---

# 🚩 Mini Challenge

As a final challenge, I independently completed a task that required:

1. Finding a file named `day1_report.txt`
2. Navigating to its directory
3. Reading the file using `cat`
4. Extracting information needed to answer questions

This exercise tested all the Linux navigation and file management skills learned throughout the room.

---

# 🧠 Linux Commands Learned

| Command | Purpose |
|----------|-----------|
| `pwd` | Show current directory |
| `ls` | List files and folders |
| `ls -l` | Detailed file listing |
| `ls -al` | Show hidden files |
| `cd` | Change directory |
| `cd ..` | Move back one directory |
| `find` | Search for files |
| `cat` | View file contents |
| `whoami` | Display current user |
| `uname -a` | Display system information |
| `df -h` | Show disk usage |
| `cat /etc/os-release` | View OS information |

---

# 🔐 Cybersecurity Relevance

Understanding Linux CLI is important because:

- Many servers run Linux
- Security tools frequently use command-line interfaces
- SOC analysts often investigate Linux systems
- Linux is commonly used during penetration testing
- Cloud environments frequently rely on Linux servers

Developing Linux skills is a critical step toward becoming an effective Cybersecurity Analyst.

---

# 🚀 Skills Gained

✅ Linux Fundamentals

✅ Command Line Navigation

✅ File System Exploration

✅ File Discovery Techniques

✅ Linux System Enumeration

✅ Basic Troubleshooting

✅ Operating System Investigation

✅ Information Gathering

✅ Terminal Usage

✅ Cybersecurity Foundations

---


**Room:** Linux CLI Basics

**Status:** ✅ Completed

---

# 💭 My Reflection

This room helped me become comfortable using the Linux terminal and understand why command-line skills are essential in cybersecurity. I learned how to navigate the filesystem, locate important files, gather system information, and work efficiently without relying on a graphical interface.

As an aspiring SOC Analyst, Linux knowledge will help me investigate systems, analyze logs, understand server environments, and work confidently with many security tools that operate through the command line.
