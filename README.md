# wireshark-network-Analysis

Practical project demonstrating how to detect and analyze suspicious network port scanning traffic using Wireshark.

## Network Port Scanning:

### Objective

Analyze a captured network traffic file (`wireshark.pcapng`) in Wireshark to identify suspicious port-scanning activity, determine the scan type, and list open ports discovered on the local network.

### What I did (steps)

1. Obtained a sample packet capture (`wireshark.pcapng`)

2. Opened the capture in Wireshark and checked **Statistics → Conversations → TCP** to spot unusual connection volume (`9,339` TCP conversations from `192.168.1.10`).

3. Filtered for initial `SYN` packets to confirm the scale of the port scan (`9,283` packets).

4. Filtered for `SYN, ACK` replies (`35` packets) to find which local devices and ports responded as open.

5. Inspected a single open port handshake (`192.168.1.9` on port `22`) to confirm the scan type (**TCP Connect Scan**).

6. Opened **Statistics → I/O Graphs** to identify the exact time window and packet spike of the scan.

7. Took screenshots of:

   * 4-packet TCP Connect Scan handshake → `screenshots/01_tcp_connect_scan.png`

   * Wireshark I/O Graph traffic spike → `screenshots/02_io_graph_spike.png`

### Tools & Filters Used

* **Tool:** Wireshark (Windows)

* **Main Display Filters run:**

  * Find all scan attempts (`SYN`):

    ```
    ip.src == 192.168.1.10 and tcp.flags.syn == 1 and tcp.flags.ack == 0
    
    
    
    ```

  * Find open port replies (`SYN, ACK`):

    ```
    ip.dst == 192.168.1.10 and tcp.flags.syn == 1 and tcp.flags.ack == 1
    
    
    
    ```

  * Inspect one open port conversation (SSH port 22):

    ```
    ip.addr == 192.168.1.9 and tcp.port == 22
    
    
    
    ```

### Findings (summary)

* **Scanner IP:** `192.168.1.10` sent `9,283` `SYN` packets across multiple local devices.

* **Scan Type:** **TCP Connect Scan** (`SYN` → `SYN, ACK` → `ACK` → `RST, ACK`). The scanner completed the 3-way handshake and immediately closed the connection in less than a millisecond (`0.000760s`) with no data sent.

* **Traffic Spike:** Normal traffic stayed under `300 packets/sec`, then spiked to over **`4,100 packets/sec`** around `314s` during a \~25-second scan burst (`~310s–335s`).

* **Open ports observed:**

  * `192.168.1.1` — `53/tcp` (DNS), `80/tcp` (HTTP), `443/tcp` (HTTPS)

  * `192.168.1.9` — `22/tcp` (SSH), `80/tcp` (HTTP)

  * `192.168.1.7` — `49152/tcp`, `62078/tcp`

### Suggestions / Next steps

* Close or restrict unused services on local devices.

* Use firewall rules to limit access to critical ports like SSH (`22`).

* Set up SIEM or IDS alerts for any single IP sending `SYN` packets to many different ports in a short time.

* Use strong authentication (SSH keys) and keep services patched.

### Files included in this repository

* `README.md` — this file

* `screenshots/01_tcp_connect_scan.png` — 4-packet TCP Connect Scan handshake on port 22

* `screenshots/02_io_graph_spike.png` — Wireshark I/O Graph showing the port scan traffic spike.(Note:wireshark.pcapng is not uploaded because it contains live ip addresses.)