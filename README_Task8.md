# Task 8: Capture Network Traffic with Wireshark

## Objective
Capture and analyze network traffic using Wireshark on Kali Linux, filter HTTP traffic, and analyze the captured packets to understand network communication.

---

## Tools Used
- **Wireshark** — Network Protocol Analyzer
- **Apache 2.4.67** — Web Server (Traffic Source)
- **curl** — HTTP Traffic Generator
- **Kali Linux 2025.3** — Operating System
- **Oracle VirtualBox** — Virtual Machine Platform

---

## What is Wireshark?
Wireshark is the world's most popular network protocol analyzer. It lets you capture and interactively browse the traffic running on a computer network. It is used by:
- Network administrators to troubleshoot network issues
- Security professionals to analyze suspicious traffic
- Developers to debug network applications
- Students to learn about network protocols

---

## Setup & Installation

### Step 1: Start Required Services
```bash
sudo systemctl start apache2
sudo systemctl start mariadb
```

### Step 2: Open Wireshark
```bash
sudo wireshark &
```

### Step 3: Select Interface
- Selected **lo** (Loopback) interface
- Double clicked to start capturing

### Step 4: Generate HTTP Traffic
```bash
curl http://localhost
curl http://localhost/DVWA/login.php
curl http://localhost/DVWA/
```

### Step 5: Apply HTTP Filter
```
http
```

### Step 6: Save Capture
```
File → Save As → wireshark_capture.pcap → /home/kali/
```

---

## Captured Packets Analysis

### Total Packets Captured: 56
### HTTP Packets Found: 6

| Packet No. | Time | Source | Destination | Protocol | Length | Info |
|-----------|------|--------|-------------|----------|--------|------|
| 4 | 0.000113915 | ::1 | ::1 | HTTP | 159 | GET / HTTP/1.1 |
| 6 | 0.002024752 | ::1 | ::1 | HTTP | 11044 | HTTP/1.1 200 OK (text/html) |
| 14 | 32.119790867 | ::1 | ::1 | HTTP | 173 | GET /DVWA/login.php HTTP/1.1 |
| 38 | 32.155681749 | ::1 | ::1 | HTTP | 2041 | HTTP/1.1 200 OK (text/html) |
| 50 | 49.956389400 | ::1 | ::1 | HTTP | 164 | GET /DVWA/ HTTP/1.1 |
| 52 | 49.967499912 | ::1 | ::1 | HTTP | 708 | HTTP/1.1 302 Found |

---

## Detailed Packet Analysis

### Packet 4 — HTTP GET Request (Root Page)
```
Frame 4: 159 bytes on wire (1272 bits)
Ethernet II, Src: 00:00:00:00:00:00
Internet Protocol Version 6, Src: ::1, Dst: ::1
Transmission Control Protocol, Src Port: 60028, Dst Port: 80
Hypertext Transfer Protocol:
    GET / HTTP/1.1
    Host: localhost
    User-Agent: curl/7.88.1
    Accept: */*
```

**What this means:**
- Client sent a **GET** request to the root page (/)
- Used **HTTP/1.1** protocol
- Request came from **localhost (::1)**
- Tool used was **curl version 7.88.1**
- Client accepts any content type (*/*.*)

---

### Packet 6 — HTTP 200 OK Response
```
HTTP/1.1 200 OK
Content-Type: text/html
Length: 11044 bytes
```

**What this means:**
- Server responded with **200 OK** (success)
- Returned **HTML content** (Apache default page)
- Response size was **11,044 bytes**

---

### Packet 14 — HTTP GET Request (DVWA Login)
```
GET /DVWA/login.php HTTP/1.1
Host: localhost
User-Agent: curl/7.88.1
Accept: */*
```

**What this means:**
- Client requested the **DVWA login page**
- This is a specific page request (not root)
- Same curl tool making the request

---

### Packet 38 — HTTP 200 OK Response (DVWA Login Page)
```
HTTP/1.1 200 OK
Content-Type: text/html
Length: 2041 bytes
```

**What this means:**
- DVWA login page returned successfully
- Smaller response (2041 bytes) — just the login form
- Content type is HTML

---

### Packet 50 — HTTP GET Request (DVWA Directory)
```
GET /DVWA/ HTTP/1.1
Host: localhost
User-Agent: curl/7.88.1
```

**What this means:**
- Client requested the **DVWA directory**
- Without specifying a specific file

---

### Packet 52 — HTTP 302 Found (Redirect)
```
HTTP/1.1 302 Found
Location: http://localhost/DVWA/login.php
```

**What this means:**
- Server sent a **redirect response**
- 302 means temporary redirect
- DVWA redirected to login page (user not authenticated)
- This is normal security behavior

---

## HTTP Status Codes Observed

| Code | Meaning | Count |
|------|---------|-------|
| 200 OK | Request successful | 2 |
| 302 Found | Temporary redirect | 1 |

---

## HTTP Methods Observed

| Method | Description | Count |
|--------|-------------|-------|
| GET | Request a resource | 3 |

---

## Protocol Layers Observed

### Layer 1 — Physical/Data Link
```
Ethernet II
Source MAC: 00:00:00:00:00:00 (loopback)
Destination MAC: 00:00:00:00:00:00 (loopback)
```

### Layer 2 — Network Layer
```
Internet Protocol Version 6 (IPv6)
Source IP: ::1 (IPv6 loopback)
Destination IP: ::1 (IPv6 loopback)
```

### Layer 3 — Transport Layer
```
Transmission Control Protocol (TCP)
Source Port: 60028 (dynamic)
Destination Port: 80 (HTTP)
```

### Layer 4 — Application Layer
```
Hypertext Transfer Protocol (HTTP)
Method: GET
Version: HTTP/1.1
Host: localhost
```

---

## Security Observations

### 1. Unencrypted HTTP Traffic
All captured traffic used **HTTP (port 80)** — unencrypted!
```
Risk: Anyone on the network can read all data
Fix: Use HTTPS (port 443) with SSL/TLS encryption
```

### 2. Traffic Visible in Plain Text
HTTP headers, URLs, and content are fully visible:
```
GET /DVWA/login.php HTTP/1.1
Host: localhost
User-Agent: curl/7.88.1
```
This demonstrates why HTTPS is essential for sensitive data.

### 3. Redirect to Login (302)
DVWA properly redirects unauthenticated users:
```
HTTP/1.1 302 Found → /DVWA/login.php
Good security practice ✅
```

---

## Wireshark Filters Used

| Filter | Purpose |
|--------|---------|
| `http` | Show only HTTP traffic |
| `http.request` | Show only HTTP requests |
| `http.response` | Show only HTTP responses |
| `ip.addr == 127.0.0.1` | Filter by IP address |
| `tcp.port == 80` | Filter by port number |
| `http.request.method == "GET"` | Show only GET requests |

---

## Key Findings

1. **HTTP traffic is unencrypted** — All requests and responses visible in plain text
2. **IPv6 loopback used** — Traffic uses ::1 (IPv6) not 127.0.0.1 (IPv4)
3. **3 HTTP GET requests captured** — Root, DVWA login, DVWA directory
4. **302 redirect observed** — DVWA security redirecting to login
5. **curl User-Agent visible** — Tool identification exposed in headers
6. **56 total packets** — Most are TCP handshakes, ACKs, and data packets

---

## Screenshots
- `screenshot1.jpg` — Wireshark HTTP filter showing all captured HTTP packets
- `screenshot2.jpg` — HTTP packet details showing GET request headers
- `screenshot3.jpg` — Save capture file dialog

---

## Files in This Repository

| File | Description |
|------|-------------|
| `wireshark_capture.pcap` | Raw packet capture file |
| `README.md` | Full analysis of captured packets |
| `screenshot1.jpg` | HTTP packets list view |
| `screenshot2.jpg` | HTTP packet details expanded |
| `screenshot3.jpg` | Save dialog confirmation |

---

## Conclusion
This Wireshark capture successfully demonstrated network traffic analysis on a local Apache web server. The capture revealed 6 HTTP packets showing GET requests and server responses. The most important security finding is that **HTTP traffic is completely unencrypted** — usernames, passwords, and all data transmitted over HTTP can be intercepted and read by anyone on the network. This highlights the critical importance of using **HTTPS** for all web communications.

> ⚠️ This capture was performed on a local loopback interface (localhost) in a controlled environment for educational purposes only.
