# 🛡️ Operating System Security 

## 👋 Room Overview

In this **Operating System Security** room, I explored how operating systems protect the devices and information we use every day.

I learned about the CIA triad, common security vulnerabilities, weak passwords, file permissions, malware, and the importance of securing user accounts.

I also gained hands-on experience using Linux commands and SSH to investigate user accounts in a simulated cybersecurity assessment.

> 🎯 **My Goal:** Build strong cybersecurity foundations as I work towards becoming a SOC Analyst.

---

## 🎯 Learning Objectives

✅ Understand what an Operating System is.

✅ Learn how operating systems interact with hardware.

✅ Understand the CIA Triad.

✅ Identify common operating system security vulnerabilities.

✅ Understand authentication and weak passwords.

✅ Learn about file permissions and least privilege.

✅ Understand the dangers of malware and ransomware.

✅ Practice using Linux commands.

✅ Learn how SSH authentication works.

✅ Understand the importance of protecting privileged accounts.

---

# 🖥️ 1. Understanding Operating Systems

An Operating System (OS) is software that manages computer hardware and allows applications to function.

### Examples of Operating Systems

- 🪟 Microsoft Windows
- 🐧 Linux
- 🍎 macOS
- 📱 Android
- 📱 iOS
- 💻 Chrome OS
- IBM AIX
- Oracle Solaris

### What I Learned

An operating system acts as a bridge between hardware and applications.

**Computer Hardware Includes:**

- CPU (Central Processing Unit)
- RAM (Random Access Memory)
- HDD and SSD storage
- Motherboard
- Keyboard
- Mouse
- Monitor

### 💡 Key Takeaway

Without an operating system, users would not be able to interact with computer hardware through everyday applications in the usual way.

---

# 🔐 2. The CIA Triad

One of the most important cybersecurity concepts I learned was the CIA Triad.

CIA stands for:

- Confidentiality
- Integrity
- Availability

These principles form the foundation of information security.

## 🔒 Confidentiality

Confidentiality ensures that sensitive information is only accessible to authorized individuals.

### Examples

- Protecting banking information
- Securing employee records
- Protecting passwords
- Restricting access to confidential documents

### 💡 SOC Analyst Connection

SOC analysts investigate unauthorized access attempts that could compromise confidential information.

---

## ✅ Integrity

Integrity ensures that information remains accurate and cannot be modified without authorization.

### Examples

- Preventing unauthorized changes to financial records
- Protecting customer information
- Monitoring suspicious file modifications

### 💡 SOC Analyst Connection

SOC analysts investigate suspicious changes to important files and systems.

---

## 🟢 Availability

Availability ensures that systems and information remain accessible when needed.

### Examples

- Maintaining server uptime
- Preventing service disruptions
- Protecting systems against ransomware
- Ensuring business applications remain operational

### 💡 SOC Analyst Connection

SOC analysts investigate security incidents that could interrupt critical services.

---

# 🔑 3. Authentication and Weak Passwords

Authentication is the process of verifying a user's identity before granting access to a system.

I learned about three main authentication factors.

### 1️⃣ Something You Know

Examples:

- Password
- PIN

### 2️⃣ Something You Have

Examples:

- Security token
- Authentication device
- Hardware security key

### 3️⃣ Something You Are

Examples:

- Fingerprint
- Facial recognition

---

## 🚩 Weak Passwords

During this room, I learned that weak passwords are a major security concern.

Some examples of commonly used weak passwords include:

- 123456
- password
- qwerty
- abc123
- dragon

Attackers may attempt to guess these passwords to gain unauthorized access.

### Why Weak Passwords Are Dangerous

- They are predictable.
- They may appear in common password lists.
- They can expose sensitive information.
- Reusing passwords increases risks across accounts.

### 🛡️ Password Security Best Practices

✅ Use long and unique passwords.

✅ Avoid predictable keyboard patterns.

✅ Never reuse passwords across accounts.

✅ Enable Multi-Factor Authentication (MFA).

✅ Use a reputable password manager.

✅ Never leave passwords on sticky notes.

---

# 📁 4. Weak File Permissions

I learned that file permissions determine who can access, modify, or manage files.

Incorrect permissions can expose confidential information.

### Examples of Security Risks

- Unauthorized employees accessing sensitive documents.
- Users modifying files without permission.
- Confidential information becoming publicly accessible.

## 🔐 Principle of Least Privilege

The principle of least privilege means users should only receive the permissions necessary to perform their jobs.

### Example

A customer service employee should not automatically have access to sensitive system administrator files.

### 💡 SOC Analyst Connection

SOC analysts can investigate suspicious file access and determine whether users have appropriate permissions.

---

# 🦠 5. Malicious Programs

Malicious software, commonly known as malware, is designed to perform harmful actions.

I learned about different types of malicious programs and their impact on system security.

## 🐴 Trojan Horse

A Trojan is malicious software disguised as a legitimate application.

It may allow attackers to:

- Gain unauthorized access.
- Access sensitive information.
- Modify files.
- Perform malicious activities.

---

## 🔒 Ransomware

Ransomware is malicious software that can encrypt files and prevent users from accessing them.

Attackers may demand payment in exchange for restoring access.

### Cybersecurity Impact

Ransomware can affect:

- Confidentiality
- Integrity
- Availability

### 💡 SOC Analyst Connection

Security analysts investigate malware alerts, suspicious system behaviour, and potential ransomware incidents.

---

# 🧪 6. Practical Linux Security Lab

## 🖥️ Lab Scenario

During this room, I participated in a simulated security assessment.

The scenario involved investigating a Linux system after discovering weak account credentials.

I used the TryHackMe AttackBox to interact with the target Linux machine.

This practical exercise helped me understand how weak passwords can expose systems to unauthorized access.

---

# 🛠️ 7. Linux Commands I Learned

## 🌐 SSH (Secure Shell)

SSH is a protocol used to securely connect to remote systems.

### Command Syntax

```bash
ssh username@IP_ADDRESS
```

### Example

```bash
ssh sammie@10.49.166.192
```

This command connects to the remote Linux machine using the specified username.

### What I Learned

- SSH provides encrypted remote access.
- Users must authenticate before accessing the system.
- The terminal does not display password characters.
- SSH may ask users to verify the server's host key.

---

## 👤 WHOAMI

The `whoami` command displays the currently logged-in user.

### Command

```bash
whoami
```

### Example Output

```text
sammie
```

### Why It Matters

This helps analysts identify which account is being used during an investigation.

---

## 📂 LS

The `ls` command displays files and directories.

### Command

```bash
ls
```

### Example Output

```text
country.txt
draft.md
icon.png
password.txt
profile.jpg
```

### Why It Matters

It allows analysts to explore directories and identify potentially important files.

---

## 📖 CAT

The `cat` command displays the contents of text files.

### Command

```bash
cat filename.txt
```

### Example

```bash
cat draft.md
```

### Why It Matters

Analysts can inspect configuration files, notes, and other text-based information.

---

## 🕵️ HISTORY

The `history` command displays previously executed shell commands.

### Command

```bash
history
```

### Why It Matters

Command history may help investigators identify:

- Previous user activity
- Commands executed
- Suspicious activity
- Potential security mistakes

### 🔐 Security Lesson

Sensitive information should never be entered directly as shell commands because it may be recorded in command history.

---

## 👥 Viewing User Home Directories

### Command

```bash
ls /home
```

This command lists directories located inside the Linux home directory.

### Why It Matters

Home directory names can help analysts discover which user accounts may exist on a system.

However, checking account databases is necessary to confirm actual user accounts.

---

## 🔄 Switching Users

Linux provides the `su` command to switch between user accounts.

### Example

```bash
su - johnny
```

The system will request authentication.

### What I Learned

- Different users have different permissions.
- Switching accounts requires appropriate authentication.
- Strong passwords help protect user accounts.

---

# 👑 8. Understanding Privileged Accounts

I learned that privileged accounts have elevated permissions.

### Linux

The main superuser account is called:

`root`

### Windows

Administrative accounts are used to perform privileged system tasks.

### Why Privileged Accounts Matter

These accounts may be able to:

- Install software
- Change system configurations
- Manage user accounts
- Access protected files
- Modify security settings

### 💡 Security Lesson

Privileged accounts should be carefully protected because unauthorized access could compromise an entire system.

---

# 🔎 9. Security Vulnerabilities Explored

During the room, I explored several common operating system security risks.

### 🔴 Weak Authentication

Predictable passwords may allow unauthorized access.

### 🔴 Poor Password Management

Writing down or exposing passwords creates unnecessary security risks.

### 🔴 Weak File Permissions

Incorrect access permissions may expose private information.

### 🔴 Malicious Software

Malware may compromise systems, steal information, or disrupt operations.

### 🔴 Credential Exposure

Sensitive credentials stored insecurely may be discovered by unauthorized individuals.

---


# 🚀 11. Skills Developed

| Skill | Knowledge Gained |
|-------|------------------|
| Operating Systems | Understanding OS functionality |
| CIA Triad | Protecting information |
| Authentication | Understanding identity verification |
| Password Security | Recognizing weak passwords |
| Linux CLI | Executing basic Linux commands |
| SSH | Understanding remote authentication |
| File Permissions | Understanding access restrictions |
| Least Privilege | Applying appropriate access controls |
| Malware Awareness | Understanding malicious software |
| Security Investigation | Recognizing security weaknesses |
| User Accounts | Understanding account privileges |
| Command History | Reviewing previous shell activity |

---

# 🧠 12. Key Takeaways

Here are my biggest lessons from this room:

🔐 Strong authentication is essential for protecting systems.

🛡️ The CIA Triad forms the foundation of information security.

👤 Users should only have access to resources necessary for their work.

🐧 Linux commands are useful for investigating system activity.

🚩 Weak passwords can expose accounts to unauthorized access.

📂 Poor file permissions can compromise sensitive information.

🦠 Malware can affect system confidentiality, integrity, and availability.

👑 Privileged accounts require additional protection.

---

# 💭 13. My Personal Reflection

Completing the Operating System Security room helped me understand that cybersecurity is not only about detecting hackers or using advanced security tools.

Sometimes, simple security weaknesses such as weak passwords, incorrect file permissions, or poor credential management can create serious vulnerabilities.

One of my favourite parts of this room was getting practical experience using Linux commands and SSH.

I enjoyed seeing how commands like `whoami`, `ls`, `cat`, and `history` can help investigators understand system activity.


---
