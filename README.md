# Capture & Analyze Network Traffic using Wireshark

## 📌 Objective
Demonstrate live packet capture and protocol analysis using Wireshark on Windows, showcasing how to identify basic protocols, traffic types, and packet details.

## 🛠️ Setup
- Installed **Wireshark** on Windows.
- Installed **Npcap** (required for live packet capture).
- Selected the active **Wi-Fi interface** for capturing traffic.

## 🎯 Steps Performed
1. **Download & Install Wireshark**  
   ![Wireshark Download](1.Wireshark_Download.png)  
   ![Wireshark Installation](2.Wireshark_Installation.png)

2. **Select Network Interface**  
   Captured traffic on the Wi-Fi adapter.  
   ![Network Selection](3.Network_Selection.png)

3. **Generate Traffic**  
   - Browsed GitHub and other websites (HTTPS traffic).  
   - Ran manual requests to create DNS and TCP flows.  
   ![Traffic Generation](4.Traffic_Generation.png)

4. **Capture Packets**  
   Ran capture for ~1 minute and saved results as `.pcap`.  
   ![Packet Capture](5.Packet_Capture.png)

5. **Stop Capture & Save File**  
   ![Stop Capture](6.Stop_Capture.png)

6. **Apply Filters**  
   Used Wireshark display filters to isolate traffic types:  
   - `tcp` → TCP traffic  
   - `dns` → DNS queries/responses  
   - `http` → HTTP traffic  
   ![Apply Filters](7.Apply_Filters.png)

7. **Analyze Traffic**  
   - **Destination IPs & Ports:** Identified endpoints and services.  
   - **Protocols:** Observed IPv4 and IPv6 packets.  
   - **Packet Size:** Checked frame lengths.  
   - **Source/Destination Names:** Resolved hostnames.  
   - **Ports & Services:** Mapped ports to services (e.g., 443 → HTTPS).  
   - **DNS Responses:** Showed domain name resolution (queries to GitHub and other sites).  
   - **TTL (Time To Live):** Observed packet lifetime values.  
   ![Analyze Traffic](8.Analyze_Traffic.png)

## 🔍 Key Findings
- **HTTPS traffic** captured while browsing GitHub and other websites.  
- **DNS queries/responses** revealed domain resolution steps (e.g., mapping `github.com` to IP addresses).  
- **TCP connections** established with port 443 for secure communication.  
- **Packet details** included source/destination IPs, ports, protocol type (IPv4/IPv6), and TTL values.  
- Differentiated **normal traffic** (web browsing) from potentially **suspicious packets** by analyzing unusual destinations or uncommon ports.

## 📊 Conclusion
Wireshark provides deep visibility into network activity. By applying filters and analyzing captured packets, it’s possible to:
- Identify protocols in use (DNS, TCP, HTTP, HTTPS).  
- Understand how traffic flows between source and destination.  
- Gain insights into packet structure and metadata (TTL, size, IP version).  

This project demonstrates practical skills in packet capture and analysis, useful for both learning and professional cybersecurity work.

---
