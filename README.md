# Packet Analysis with Wireshark

## Overview
Captured and analyzed network traffic using Wireshark to demonstrate network forensic skills, focusing on identifying unencrypted data vulnerabilities.

**Skills Demonstrated**: Network analysis, packet inspection, ethical hacking basics.

## Technologies
- Wireshark (version [insert version, e.g., 4.4.x])
- Operating System: [Your OS, e.g., Windows 11]

## Implementation
1. Installed Wireshark and Npcap on [OS].
2. Captured traffic on [interface, e.g., Wi-Fi] for 1–2 minutes.
3. Applied filters: `http`, `tcp.port == 80`.
4. Analyzed HTTP packets for unencrypted data.
5. Exported capture as .pcapng and statistics.

## Demo
- Interface selection: ![Interface](screenshots/interface.png)
- HTTP filtered traffic: ![HTTP Filter](screenshots/http_filter.png)
- Packet details (unencrypted): ![Packet Details](screenshots/packet_details.png)
- Traffic summary: ![Summary](screenshots/traffic_summary.png)

## Setup Instructions
1. Download Wireshark from wireshark.org.
2. Install with Npcap (Windows) or libpcap (Linux).
3. Capture on local interface; filter for HTTP.
4. Export as .pcapng.

## Learnings
- Unencrypted HTTP packets expose data (e.g., URLs, form inputs).
- HTTPS (TLS) protects data, showing encryption’s importance.
- Ethical capturing is critical to avoid legal issues.

## Challenges & Solutions
- **No interfaces shown**: Reinstalled Npcap and ran as admin.
- **Too many packets**: Used `http` filter to focus on web traffic.

## GitHub Repository
[Insert repo URL, e.g., https://github.com/your-username/Wireshark-Packet-Analysis]

## Files
- `web_traffic.pcapng`: Sample capture (redacted).
- `screenshots/`: Visuals of analysis.

## Future Improvements
- Automate with Python (pyshark).
- Analyze more protocols (e.g., DNS).
