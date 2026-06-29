# Cyber Security Internship - Task 1

## Task
Scan Your Local Network for Open Ports

## Objective
To identify active devices and open TCP ports on the local network using Nmap.

## Tool Used
- Nmap 7.99
- macOS Terminal

## Command Used
```bash
sudo nmap -sS 192.168.1.0/24 -oN scan_result.txt
```

## Results
- Successfully scanned the local network.
- Detected 3 active hosts.
- Identified open ports and network services.

## Outcome
Learned how to perform a TCP SYN scan using Nmap and understand open ports.