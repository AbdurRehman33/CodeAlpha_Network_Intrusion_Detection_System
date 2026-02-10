# Network Intrusion Detection System (IDS)

## Tool Used
Snort++ (Snort 3)

## Operating System
Kali Linux

## Objective
To monitor live network traffic and detect suspicious activity using a network-based intrusion detection system.

## Configuration
Snort++ was installed and configured on Kali Linux using the default snort.lua configuration file. The IDS was set to monitor the active network interface (eth0).

## Testing Performed
- ICMP traffic generated using ping
- Network discovery scan performed using nmap

## Detection Results
Snort successfully monitored live network traffic and detected suspicious network behavior during testing.

## Logs and Alerts
Traffic and events were recorded in Snort log files located in /var/log/snort.

## Conclusion
The IDS effectively monitored network traffic and demonstrated the ability to detect suspicious and potentially malicious activity.
