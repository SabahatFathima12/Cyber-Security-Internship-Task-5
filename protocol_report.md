# Network Traffic Analysis Report

## Objective

Capture and analyze network traffic using Wireshark and identify common network protocols.

## Tool Used

* Wireshark
* Ubuntu Linux

## Capture Information

* Interface: wlp0s20f3
* Duration: Approximately 1 minute
* Traffic Generated:

  * Web browsing
  * DNS lookups
  * ICMP ping requests

## Protocols Identified

### 1. DNS (Domain Name System)

Purpose:
Converts domain names into IP addresses.

Example:
Query for google.com

### 2. TCP (Transmission Control Protocol)

Purpose:
Provides reliable communication between systems.

Observed:
Web traffic and connection establishment.

### 3. TLS (Transport Layer Security)

Purpose:
Encrypts web traffic.

Observed:
Secure HTTPS communication with websites.

## Findings

* DNS packets were observed during website access.
* TCP packets established reliable network connections.
* TLS packets encrypted communication between the browser and web servers.

## Conclusion

Successfully captured live network traffic using Wireshark and identified multiple protocols including DNS, TCP, and TLS. This exercise improved understanding of packet analysis and network communication.
