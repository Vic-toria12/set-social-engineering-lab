# SET Lab Command Reference

Use these commands only in the assigned, isolated Kali/DVWA course environment.

| Command | Purpose |
|---|---|
| `sudo -i` | Opens a root shell after authentication, when required by the lab. |
| `whoami` | Shows the current user. |
| `ip addr` | Displays network interfaces and assigned addresses. |
| `ip route` | Displays the routing table. |
| `ping -c 4 <lab-target>` | Checks basic reachability if ICMP is permitted. |
| `firefox http://DVWA.vm/` | Opens the course DVWA host if name resolution is configured. |
| `pwd` | Prints the current directory. |
| `ls -la` | Lists files, including hidden files. |
| `mkdir -p screenshots` | Creates the screenshot directory. |
| `git status` | Shows repository changes. |
| `git add .` | Stages files; review for secrets first. |
| `git commit -m "Document SET lab"` | Creates a local commit. |
| `git push -u origin main` | Pushes the main branch to the configured GitHub remote. |

This reference intentionally excludes commands for deploying credential harvesters, creating phishing lures, or collecting credentials.
