# Day 1: Lab Setup & First Commands

**Date:** January 1, 2023
**Time Spent:** ~4 hours  
**Difficulty:** Beginner

---

## What I Did Today

### Environment Setup
- ✅ Installed VirtualBox
- ✅ Set up Kali Linux VM
- ✅ Created GitHub account and first repository

### Skills Learned

**Linux Terminal Basics:**
- Navigation commands: `pwd`, `cd`, `ls`
- File operations: `touch`, `echo`, `cat`
- Directory management: `mkdir`

**Network Scanning:**
- Used Nmap to scan a target
- Identified open ports and services
- Understood port numbers and their purposes

---

## Key Commands I Learned
```bash
# Navigation
pwd                    # Print working directory
ls -la                 # List all files with details
cd folder-name         # Change directory

# File Operations
touch filename         # Create empty file
echo "text" > file     # Write to file
cat filename           # Display file contents

# Network Scanning
nmap scanme.nmap.org   # Basic port scan
nmap -sV scanme.nmap.org # Scan with service version detection
nmap localhost         # Scan my own machine
```

---

## What is a Port?

**Simple Explanation:**
A port is like an apartment number in a building. Your computer's IP address is the building address, and ports (0-65535) are individual apartments where different services live.

**Common Ports:**
- Port 22: SSH (secure remote access)
- Port 80: HTTP (websites)
- Port 443: HTTPS (secure websites)
- Port 3389: RDP (Windows remote desktop)

**Why This Matters:**
- Hackers scan ports to find vulnerabilities
- Defenders close unnecessary ports to reduce attack surface
- Open ports = potential entry points

---

## Real-World Application

**For Attackers (Ethical Hackers/Pentesters):**
- Scan networks to find open ports
- Identify vulnerable services
- Find entry points for authorized testing

**For Defenders (SOC Analysts/Security Engineers):**
- Monitor what ports are open
- Close unnecessary ports
- Detect unauthorized scans
- Set up firewalls to block attacks

---

## My First Nmap Scan Results

**Target:** scanme.nmap.org (legal practice target)

**What I Found:**
- Port 22 (SSH) - Open
- Port 80 (HTTP) - Open

**What This Means:**
This server allows remote SSH connections and hosts a website. If I were a pentester, I'd investigate these services for vulnerabilities.

---

## Challenges Faced

**Challenge 1: Understanding the terminal**
- At first, typing commands instead of clicking felt weird
- Solution: Practiced each command multiple times until it felt natural

**Challenge 2: VirtualBox installation - Importing the Kali VM**
- Downloaded Kali but didn't know how to "add" it to VirtualBox
- At first tried "New" instead of "Import"
- Solution: Needed to extract the .7z file first, THEN use "Import" option
- Learned: Pre-built VMs use .vbox files and need importing, not creating from scratch

**Challenge 3: Remembering commands**
- Solution: Created a cheat sheet, will review daily

---

## What I Learned (Key Takeaways)

1. **Linux is powerful:** Everything can be done through commands
2. **Nmap is essential:** Every pentester uses this tool
3. **Documentation matters:** Writing this helps me remember and shows my work
4. **Ports are critical:** Understanding them is fundamental to security

---

## Next Steps

**Tomorrow (Day 2) I will:**
- Learn more Linux commands
- Start TryHackMe beginner room
- Understand networking basics (IP addresses, TCP/IP)
- Practice more with Nmap

**This Week Goals:**
- Complete Linux Fundamentals on TryHackMe
- Build command line confidence
- Scan 5+ different targets (legally!)
- Document everything on GitHub

---

## Resources Used

- [VirtualBox Download](https://www.virtualbox.org/)
- [Kali Linux Official Site](https://www.kali.org/)
- [Nmap Documentation](https://nmap.org/)
- [Scanme.nmap.org](http://scanme.nmap.org/) - Legal scanning target

---

## Screenshots

<img width="1912" height="606" alt="Screenshot 2026-01-22 173924" src="https://github.com/user-attachments/assets/0327ba63-9aa3-4251-885a-31b6b0dd54ca" /> <img width="975" height="725" alt="Screenshot 2026-01-22 164539" src="https://github.com/user-attachments/assets/8a803786-e726-4b7c-b90c-b295d32de94b" />

---

## Progress Tracker

- **Days Learning:** 1
- **Streak:** 🔥 Day 1
- **Tools Mastered:** VirtualBox, Kali Linux, Nmap (basic)
- **Commands Learned:** 10+
- **GitHub Commits:** 2

---

**Status:** ✅ Day 1 Complete - Feeling accomplished!
