# XPING
![xping preview](Xping.jpg)

<p align="center">
  <strong>Cyberpunk Neon Ping Monitor – Overpower Edition</strong><br>
  <em>"Stay connected. Stay powerful." – Mr.X</em>
</p>

## Introduction
XPING is a cyberpunk-themed ping monitoring tool with a live graph, comprehensive statistics, and **5 ping modes** (ICMP, TCP, HTTP, HTTPS, DNS). It offers **10 color themes**, configurable graph settings, ping limits, and export options (TXT/CSV/JSON/HTML). Designed for **Termux (Android)** and Unix-like systems, XPING runs without root for all modes except ICMP (which requires the `ping` command). With an animated loading screen, full-width separators, and a centered banner, XPING brings a futuristic feel to network monitoring.

## Installation
```bash
$ pkg update -y && pkg upgrade -y
$ pkg install git python iputils-ping -y
$ git clone https://github.com/Whomrx666/Xping.git
$ cd Xping
$ python3 install.py
```

## Run manually
```bash
$ python3 xping.py
```

## Features
- **5 Ping Modes** – ICMP, TCP, HTTP, HTTPS, DNS.
- **10 Color Themes** – Cyberpunk, Matrix, Ocean, Sunset, Mono, Neon, Pastel, Fire, Ice, Retro.
- **Live Graph** – Bar chart with latency colors (green <50ms, yellow <100ms, magenta <200ms, red ≥200ms or loss).
- **Comprehensive Statistics** – Last/min/max/average latency, jitter, packet loss, pings count.
- **Configurable** – Interval, timeout, graph height/width, scale (linear/log), ping limit, loss threshold.
- **Export Reports** – TXT, CSV, JSON, and attractive HTML matching the active theme.
- **Animated Loading Screen** – Neon initialization animation before the main menu.
- **Graceful Exit** – Press Ctrl+C anytime to stop and return to menu or exit with a cool message.
- **CLI Mode** – Run directly from terminal with arguments.
- **Termux Optimized** – No root required for TCP/HTTP/HTTPS/DNS modes.
- **Cyberpunk UI** – Centered banner, full-width separators, and neon colors.

## Menu Options
| #  | Option | Description |
|----|--------|-------------|
| 1  | Start Ping Monitor | Begin monitoring (target confirmation) |
| 2  | Set Target Host | Change IP/domain, port, path |
| 3  | Set Interval | Adjust time between pings |
| 4  | Set Timeout & Retries | Adjust timeout and retry count |
| 5  | Show/Export Statistics | View last run and export |
| 6  | Set Graph Settings | Height, width, scale (linear/log) |
| 7  | Set Ping Limit | Stop after N pings or loss threshold |
| 8  | Set Ping Mode | ICMP, TCP, HTTP, HTTPS, DNS |
| 9  | Set Color Theme | Choose from 10 themes |
| 10 | Reset Settings | Restore defaults |
| 11 | Help | Show usage guide |
| 12 | Exit | Quit XPING |

## Command-Line Usage
```bash
# Basic ICMP ping to google.com
python3 xping.py google.com

# TCP ping with custom interval and height
python3 xping.py example.com --mode tcp --port 80 -i 0.5 -H 12

# HTTP ping with count limit
python3 xping.py example.com --mode http -c 20

# HTTPS ping with no color
python3 xping.py example.com --mode https --no-color
```

## Instructions
1. **Install** the tool using the commands above.
2. **Run** `python3 xping.py` to enter the interactive menu.
3. **Set target** – Use option 2 to set the target host/IP, port, and path.
4. **Choose ping mode** – Use option 8 to select ICMP, TCP, HTTP, HTTPS, or DNS.
5. **Adjust settings** – Use options 3, 4, 6, and 7 to configure interval, timeout, graph, and limits.
6. **Select theme** – Use option 9 to apply a color theme.
7. **Start monitoring** – Use option 1 to begin the live ping monitor.
8. **Export results** – Use option 5 after a session to export TXT/CSV/JSON/HTML.
9. **Exit** – Use option 12 or press Ctrl+C anytime.

## Observation
This tool is intended for **educational and network monitoring purposes only**. Use it on systems you own or have permission to test. The author is not responsible for any misuse or damage caused by this tool.

### Original Author
<a href="https://github.com/Whomrx666"><img src="https://img.shields.io/badge/Original-Author-brightgreen.svg" alt=""/></a>

### <<< If you copy, then give me the credits >>>

## CONNECT WITH ME :

[![Website](https://img.shields.io/badge/WEBSITE-VISIT-red?style=for-the-badge&logo=google-chrome)](https://whomrx.pages.dev)<br>
[![Blog](https://img.shields.io/badge/BLOG-VISIT-red?style=for-the-badge&logo=blogger)](https://whomrxhackers.blogspot.com)<br>
[![Twitter](https://img.shields.io/badge/TWITTER-FOLLOW-red?style=for-the-badge&logo=x)](https://twitter.com/whomrx666)<br>
[![WhatsApp](https://img.shields.io/badge/WHATSAPP-CHATME-red?style=for-the-badge&logo=whatsapp)](https://wa.me/6285926601133?text=Halo%2C%20Mr.X)<br>
[![Facebook](https://img.shields.io/badge/FACEBOOK-LIKE-red?style=for-the-badge&logo=facebook)](https://www.facebook.com/whomrx.666)<br>
[![Telegram](https://img.shields.io/badge/TELEGRAM-CONNECT-red?style=for-the-badge&logo=telegram)](https://t.me/Whomr_X)<br>
[![Gmail](https://img.shields.io/badge/GMAIL-CONTACT-red?style=for-the-badge&logo=gmail)](mailto:whomrx666@gmail.com)<br>
[![TikTok](https://img.shields.io/badge/TIKTOK-FOLLOW-red?style=for-the-badge&logo=tiktok)](https://www.tiktok.com/@whomr.x)

**If you want to donate, click on the button**<br>
<a href="https://saweria.co/whomrx"><img title="Donate" src="https://img.shields.io/badge/Donate-XPING-yellow?style=for-the-badge&logo=github"></a>

---

<p align="left">
  <img src="https://img.shields.io/badge/Thank_you_for_visiting!-808080?style=for-the-badge&logo=github" alt="Thanks badge"/>
</p>