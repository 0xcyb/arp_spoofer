# ARP Spoofer

A simple Python-based ARP Spoofing tool built with Scapy for educational and ethical hacking purposes.

## Features

- ARP spoofing between victim and gateway
- Automatic MAC address discovery
- ARP table restoration on exit
- Simple command-line interface

## Requirements

- Python 3
- Scapy

Install Scapy:

```bash
pip install scapy
```

## Usage

Run the script with:

```bash
sudo python3 spoofer.py -t <Target_IP> -r <Router_IP>
```

### Example

```bash
sudo python3 spoofer.py -t 192.168.1.5 -r 192.168.1.1
```

## Arguments

| Argument | Description |
|----------|-------------|
| `-t` | Victim/Target IP address |
| `-r` | Gateway/Router IP address |

## How It Works

1. Gets MAC addresses of target and router
2. Sends fake ARP replies to both devices
3. Redirects traffic through the attacker machine
4. Restores original ARP tables when stopped

## Disclaimer

This project is created for educational purposes and authorized security testing only.  
Do not use it on networks or devices without permission.

## Author

Ali Watfa
