---
title: "HTB: Example Machine"
date: 2026-05-07
draft: false
platform: "HackTheBox"
difficulty: "medium"
tags: ["linux", "web", "privesc"]
---

## recon

Initial nmap scan reveals ports 22 and 80 open. Web server is running nginx.

```bash
nmap -sC -sV -oA nmap/initial 10.10.11.100
```

## foothold

Discovered a LFI vulnerability in the `?page=` parameter...
