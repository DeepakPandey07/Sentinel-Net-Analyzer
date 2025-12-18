# Sentinel-Net-Analyzer 
Real-time network protocol analysis and traffic monitoring for security auditing.

## Project Overview
This tool is designed to intercept and analyze live network traffic. It provides deep visibility into IP communications, helping to identify unauthorized protocols and suspicious data transfers.

## Features
- *Real-Time Packet Sniffing:* Captures live traffic using the Scapy library.
- *Protocol Identification:* Analyzes IP, TCP, and UDP packet headers.
- *Traffic Logging:* Extracts and displays source/destination IP addresses for auditing.

## Technologies Used
- *Python 3.x*
- *Scapy:* For packet manipulation and sniffing
- *Linux/Windows:* Cross-platform network monitoring

## Installation
```bash
# Install Scapy
pip install -r requirements.txt

# Run the analyzer (Requires Administrator/Root privileges)
sudo python sniffer.py
```
