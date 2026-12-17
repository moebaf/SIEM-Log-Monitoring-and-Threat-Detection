# SIEM Log Monitoring and Threat Detection

## Project Summary

I built a home security monitoring lab using Wazuh SIEM and Suricata IDS.

I used an old HP ProBook laptop running Debian 13 as my dedicated home server. I deployed Wazuh to monitor endpoints and collect security events, then installed Suricata to monitor network traffic and identify suspicious activity.

I also integrated Suricata with Wazuh so I could view network security events from one central dashboard.

After setting up the monitoring environment, I used Kali Linux to simulate different attacks against my home server and investigated the activity using Wazuh and Suricata.

## Tasks Completed

- Set up a dedicated Debian 13 home server.
- Deployed Wazuh using Docker.
- Generated certificates and configured Wazuh services.
- Connected my Windows computer to Wazuh using an agent.
- Installed and configured Suricata IDS.
- Integrated Suricata logs with Wazuh.
- Verified that security events were appearing in Wazuh.
- Simulated an Nmap port scan against my home server.
- Simulated failed SSH login attempts.
- Deployed OWASP Juice Shop for web attack testing.
- Performed a controlled SQL injection test.
- Investigated the results using Wazuh and Suricata.

## Home Lab Setup and Tools Used

### Lab Setup

I used three computers connected to my home network:

| Device | Purpose | IP Address |
|---|---|---|
| HP ProBook (JUMANA) | Debian server running Wazuh and Suricata | `192.168.100.27` |
| Windows 11 laptop | Accessing the Wazuh dashboard and monitoring events | `192.168.100.16` |
| Kali Linux | Simulating attacks against the home server | `192.168.100.5` |

### Tools Used

| Tool | Purpose |
|---|---|
| Debian 13 | Home server operating system |
| Wazuh 4.14.10 | SIEM and endpoint security monitoring |
| Suricata 7.0.10 | Network intrusion detection |
| Docker | Deploying and managing Wazuh and Juice Shop |
| Windows 11 | Endpoint monitoring |
| Kali Linux | Attack simulation |
| Nmap | Network scanning and port discovery |
| OWASP Juice Shop | Web application security testing |
| GitHub | Project documentation |

---

# Practical Activities

# Phase 1: SIEM Setup and Configuration

## Game Plan

The first phase focused on building the monitoring environment. I prepared my home server, deployed Wazuh, connected my Windows computer, and installed Suricata.

The final step was integrating Suricata with Wazuh so that network security events could be viewed from the Wazuh dashboard.

### Step 1: Prepare the Home Server

I used an old HP ProBook laptop as a dedicated home server.

Activities performed:

- Installed Debian 13.
- Prepared the server for security monitoring.
- Connected the server to my home network.

<img width="550" alt="Home Server Setup" src="https://github.com/user-attachments/assets/aef0af48-6453-4179-91fa-703b4e3dee04" />

### Step 2: Download Wazuh Docker

I downloaded the Wazuh Docker repository to deploy the SIEM components on my Debian server.

<img width="550" alt="Downloading Wazuh Docker" src="https://github.com/user-attachments/assets/7ee2d90e-c913-4d72-b440-232b9ecbde53" />

### Step 3: Generate Wazuh Certificates

I generated the required security certificates to allow secure communication between the Wazuh components.

<img width="550" alt="Generating Wazuh Certificates" src="https://github.com/user-attachments/assets/2c4a0c47-6993-452e-83d7-384fcb633d74" />

<img width="550" alt="Certificate Generation" src="https://github.com/user-attachments/assets/61e67ff3-504a-4600-beed-abec84b2ce31" />

### Step 4: Configure Credentials and Validate Deployment

I configured the Wazuh credentials and checked the Docker configuration before starting the services.

<img width="550" alt="Wazuh Credentials and Configuration" src="https://github.com/user-attachments/assets/d32efa15-5139-4575-927d-1a3ce0fb00aa" />

### Step 5: Start Wazuh Services

I started the Wazuh services using Docker Compose and confirmed that the deployment was running.

<img width="550" alt="Wazuh Services Running" src="https://github.com/user-attachments/assets/c7cf1103-d96c-49e4-9a80-aff77703dab1" />

### Step 6: Access the Wazuh Dashboard

I accessed the Wazuh dashboard from my Windows computer through a web browser.

This allowed me to manage the SIEM and monitor security events from another device.

<img width="550" alt="Wazuh Dashboard" src="https://github.com/user-attachments/assets/8667be62-a098-447f-96fb-94bb8a071b5b" />

### Step 7: Install and Connect the Windows Agent

I installed the Wazuh agent on my Windows computer and connected it to the Wazuh manager.

This allowed Wazuh to collect security information from the Windows endpoint.

<img width="550" alt="Windows Agent Installation" src="https://github.com/user-attachments/assets/c5e3efa8-4509-4a46-b01c-7426022a1705" />

### Step 8: Verify Windows Event Collection

I confirmed that the Windows endpoint was communicating with Wazuh and that security events were being collected.

<img width="550" alt="Windows Event Collection" src="https://github.com/user-attachments/assets/b061dff5-2c5c-48e6-ba5b-2fbfea123726" />

### Step 9: Install Suricata

I installed Suricata on Debian 13 to provide network intrusion detection.

<img width="550" alt="Suricata Installation" src="https://github.com/user-attachments/assets/4a4af3a8-3740-414b-8548-7fbee8289841" />

I fixed the initial configuration issues and successfully started the Suricata service.

<img width="550" alt="Suricata Service Started" src="https://github.com/user-attachments/assets/c198e762-e953-4abb-8279-ef2d8dbcd831" />

I also verified the Suricata installation and configuration.

<img width="550" alt="Suricata Configuration" src="https://github.com/user-attachments/assets/7eaaecec-3d65-4c1e-9cc6-b08951305764" />

### Step 10: Configure Suricata Network Monitoring

I configured Suricata to monitor the `wlo1` network interface on my Debian server.

Activities performed:

- Configured the correct network interface.
- Updated Suricata detection rules.
- Started and verified the Suricata service.
- Enabled EVE JSON logging.
- Confirmed that network events were being recorded in `eve.json`.

<img width="550" alt="Suricata Network Interface" src="https://github.com/user-attachments/assets/8ecc48e1-d15a-4444-9ce2-49b22b1c38ac" />

### Step 11: Integrate Suricata with Wazuh

I integrated Suricata with the Wazuh manager so that network security events could be collected and analysed from the central dashboard.

Activities performed:

- Mounted `/var/log/suricata/eve.json` into the Wazuh Manager container.
- Configured Wazuh to collect Suricata JSON events.
- Increased the JSON decoder field limit to handle Suricata events.
- Restarted the Wazuh Manager.
- Confirmed that Wazuh was analysing the Suricata log file.
- Verified that Suricata alerts were appearing in Wazuh `alerts.json`.

**Note:** Suricata monitors traffic visible to the Debian server. It does not capture all traffic across the home network.

### Step 12: Verify Suricata Alerts in Wazuh

I checked the Wazuh dashboard to confirm that Suricata events were being collected and processed.

The integration used the following configuration:

| Setting | Result |
|---|---|
| Wazuh rule ID | 86601 |
| Decoder | JSON |
| Alert groups | `ids`, `suricata` |
| Log source | `/var/log/suricata/eve.json` |

<img width="550" alt="Suricata Alert in Wazuh" src="https://github.com/user-attachments/assets/5b7d0734-63a8-4bbc-ab39-4b986ce69145" />

I also checked Threat Hunting and confirmed that Suricata events were appearing in Wazuh.

The dashboard displayed 704 events within the selected last 24 hours time range.

<img width="550" alt="Suricata Events in Wazuh Threat Hunting" src="https://github.com/user-attachments/assets/ef92c566-0024-4f6a-ba90-1e67d912105e" />

### Phase 1 Result

The Wazuh and Suricata monitoring environment was successfully deployed and integrated.

I could access the Wazuh dashboard from my Windows computer, collect Windows endpoint events, and view Suricata network security events through Wazuh.

---

# Phase 2: Attack Simulation and Threat Detection

## Game Plan

In this phase, I used Kali Linux to simulate controlled attacks against my home lab.

For each activity, I generated the traffic, monitored the results using Suricata and Wazuh, and investigated the events to understand what was detected.

The activities were performed individually, with recommendations documented after each investigation.

## Activity 1: Port Scanning

### Game Plan

I used Nmap on Kali Linux to scan my home server and identify accessible ports.

I then checked Wazuh to investigate the network events generated during the scan and understand what Suricata observed.

### Step 1: Check Connectivity to the Home Server

Before scanning, I used ping from Kali Linux to confirm that my home server was reachable.

<img width="550" alt="Kali Linux Ping to JUMANA" src="https://github.com/user-attachments/assets/b13a6a48-92f1-49b7-9b2e-3e46a77b31fc" />

### Step 2: Perform an Nmap Scan

I ran an Nmap scan against JUMANA to identify open TCP ports.

The scan identified the following open ports:

- 22
- 53
- 80
- 443
- 3000
- 3001
- 8000
- 8080
- 8443
- 9200

<img width="550" alt="Nmap Scan Results" src="https://github.com/user-attachments/assets/12c9a0c0-7f8d-4800-871c-e75a1a063afb" />

### Step 3: Investigate the Events in Wazuh

After running the scan, I opened Threat Hunting in Wazuh and selected a 24-hour time range.

I used the approximate time of the scan to locate the related events.

<img width="550" alt="Wazuh Events Related to Port Scanning" src="https://github.com/user-attachments/assets/2ca82363-e366-413c-8f31-6d26da2749c9" />

The events included the following Suricata alerts:

- `SURICATA HTTP Request line incomplete`
- `SURICATA HTTP unable to match response to request`
- `SURICATA Applayer Detect protocol only one direction`
- `SURICATA HTTP request field missing colon`
- `SURICATA Applayer Mismatch protocol both directions`

These alerts indicate that Suricata encountered traffic that did not match the expected application protocol. This was consistent with the unusual probes generated during the Nmap scan.

### Step 4: Inspect the Alert Details

I opened one of the events to investigate the details and identify the traffic involved.

<img width="550" alt="Wazuh Suricata Alert Details" src="https://github.com/user-attachments/assets/4ee067a2-251b-4fab-9458-3fe03ca74c2e" />

Wazuh received a Suricata alert associated with traffic from Kali Linux (`192.168.100.5`) to JUMANA (`192.168.100.27`).

The alert identified an incomplete HTTP request on TCP port 8080 during the Nmap scan.

### Investigation Findings

| Field | Result |
|---|---|
| Source IP | `192.168.100.5` |
| Target IP | `192.168.100.27` |
| Target | JUMANA |
| Activity | Nmap port scan |
| Open ports identified | 10 |
| Monitoring tool | Suricata |
| SIEM | Wazuh |

Suricata observed unusual application-layer traffic associated with the scan, and Wazuh collected the resulting Suricata alert.

These events were not a specific Nmap port-scanning detection signature, but they provided useful information for investigating the traffic.

### Recommendation

Based on the investigation, I recommend:

- Keep only necessary services and ports accessible.
- Restrict administrative services such as SSH to trusted devices.
- Monitor network activity for unexpected connections and repeated scanning attempts.
- Continue using Suricata and Wazuh to investigate suspicious traffic.
- Identify and verify the source IP of unexpected scans.
- Investigate the source device and its owner before taking any blocking action.

No services were blocked or disabled because the currently accessible ports are required for my home lab.

---

## Activity 2: SSH Brute-Force Attack

### Game Plan

I used Kali Linux to generate controlled failed SSH login attempts against JUMANA.

I then checked the authentication events collected by the Wazuh agent installed on my Debian server to see whether the repeated failures were detected.

### Step 1: Verify SSH Availability

I used Nmap from Kali Linux to check whether SSH was accessible on JUMANA.

The scan confirmed that TCP port 22 was open.

<img width="550" height="169" alt="Screenshot 2026-12-15 142223" src="https://github.com/user-attachments/assets/8a0008ab-b8da-428a-a554-7e5feca45553" />


### Step 2: Generate Failed SSH Login Attempts

I attempted to log in to JUMANA from Kali Linux using an incorrect password to generate failed authentication events.

<img width="550" alt="Failed SSH Login Attempt" src="https://github.com/user-attachments/assets/b6d426bd-b4f1-4798-9816-2eda7d9a18ed" />

### Step 3: Check the Events in Wazuh

I opened Wazuh and checked the events collected from my Debian server.

This allowed me to see whether the failed login attempts were being recorded.

<img width="550" alt="Wazuh SSH Authentication Alerts" src="https://github.com/user-attachments/assets/fd787e38-587b-4b38-82f7-bce9811349e0" />

### Step 4: Investigate the Alert Details

Wazuh successfully detected repeated failed SSH authentication attempts originating from Kali Linux.

The main alert contained the following information:

| Field | Result |
|---|---|
| Source IP | `192.168.100.5` |
| Target | JUMANA |
| Target username | `mxmd` |
| Detection rule | 2502 |
| Alert level | 10 |
| MITRE ATT&CK | T1110 – Brute Force |
| Log source | journald |

Wazuh identified the repeated authentication failures and generated a high-severity alert.

<img width="550" alt="SSH Brute Force Alert Details" src="https://github.com/user-attachments/assets/ef0d53fd-5ed4-41d6-801b-92a2ac4e8dcc" />

### Recommendation

Based on the investigation, I recommend:

- Restrict SSH access to trusted devices.
- Use SSH key authentication where possible.
- Monitor repeated failed login attempts.
- Investigate unfamiliar source IP addresses before taking action.
- Consider firewall restrictions to reduce unauthorised SSH access.

No configuration changes were applied during this activity. The failed authentication attempts were successfully detected and investigated using Wazuh.

---

## Activity 3: Web Attack Simulation – SQL Injection

### Game Plan

I deployed OWASP Juice Shop in a separate Docker container on JUMANA to provide a controlled web application testing environment.

I accessed the application from Kali Linux and performed a SQL injection test against its login page. After the test, I checked Suricata and Wazuh to investigate the resulting network activity.

### Step 1: Deploy OWASP Juice Shop

I deployed Juice Shop in a separate Docker container on my Debian server.

<img width="550" alt="Deploying OWASP Juice Shop" src="https://github.com/user-attachments/assets/7254d5b9-4ddd-4480-b0d9-eb68c21b2ac5" />

I confirmed that the container was running and checked the address used to access the application.

<img width="550" alt="Juice Shop Running Container" src="https://github.com/user-attachments/assets/6e15ee0c-f0b0-4cd0-95e8-7e5518645455" />

### Step 2: Access the Application

I opened Juice Shop from my Windows computer to confirm that the application was accessible.

<img width="550" alt="Juice Shop in Browser" src="https://github.com/user-attachments/assets/46e3e0ca-5e8e-4bce-8fcf-0b5970585ad2" />

### Step 3: Check Connectivity from Kali Linux

Before performing the test, I checked that Kali Linux could reach the Juice Shop application.

<img width="550" alt="Kali Linux Connectivity Test" src="https://github.com/user-attachments/assets/8a65de22-858d-45ba-b596-23670afcef82" />

### Step 4: Open the Login Page

I opened the Juice Shop login page from my Kali Linux machine.

<img width="550" alt="Juice Shop Login Page" src="https://github.com/user-attachments/assets/3924e347-e76e-4f0f-8306-0b320a7a3fc4" />

### Step 5: Perform the SQL Injection Test

I used the SQL injection test string `' OR 1=1--` in the login field.

The test was successful and bypassed the login authentication, granting access to the administrator account.

<img width="550" alt="Successful SQL Injection Login Bypass" src="https://github.com/user-attachments/assets/229862b7-8ead-41ca-a880-1991256c34f0" />

### Step 6: Investigate the Network Events

After the test, I checked the events in Wazuh to investigate the activity.

<img width="550" alt="Wazuh Events After SQL Injection Test" src="https://github.com/user-attachments/assets/bcf2dd01-b00d-4bf6-ab4f-509df38df5b0" />

Suricata captured HTTP traffic between Kali Linux and the Juice Shop application. However, I did not find a specific SQL injection alert in Wazuh.

### Investigation Findings

| Field | Result |
|---|---|
| Attack | SQL Injection |
| Source IP | `192.168.100.5` |
| Target IP | `192.168.100.27` |
| Target port | `3002` |
| Application | OWASP Juice Shop |
| Result | Successful login bypass |
| Suricata | HTTP traffic captured |
| Wazuh | No specific SQL injection alert observed |

The Juice Shop application logs also confirmed that the Login Admin challenge was successfully solved.

### Recommendation

Based on the investigation, I recommend:

- Use parameterized SQL queries to prevent SQL injection.
- Validate and safely handle user input.
- Implement a Web Application Firewall (WAF) to help detect and block malicious requests.
- Improve monitoring rules to identify suspicious SQL injection patterns.
- Continue monitoring application and network logs using Wazuh and Suricata.

No defensive configuration changes were applied during this exercise.

---

# Project Status

**Status:** In Progress

The home lab monitoring environment is operational, and three controlled attack simulations have been completed and investigated.

Further work can focus on improving detection rules, expanding the monitoring environment, and documenting additional security investigations.
