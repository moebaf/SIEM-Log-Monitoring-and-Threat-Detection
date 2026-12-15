# SIEM Log Monitoring and Threat Detection

## Project Summary

This project focuses on building a home security monitoring lab using Wazuh SIEM and Suricata IDS.

I used an old HP ProBook laptop running Debian 13 as my dedicated home server. Wazuh was deployed to monitor endpoints and collect security events, while Suricata was installed to monitor network traffic and detect suspicious activity.

I also integrated Suricata with Wazuh so that network security events could be collected and viewed from a central dashboard.

The project will also involve simulating security threats, investigating alerts and testing the detection capabilities of both tools.

---

## 1. Objective

The objective is to build a functional security monitoring environment that can:

- Monitor connected devices and collect their security logs.
- Detect suspicious network activity and potential threats.
- Monitor Windows endpoint activity.
- Analyse network traffic using Suricata.
- Integrate Suricata with Wazuh for centralised security monitoring.
- Investigate security alerts and understand how threats are detected.

---

# 2. Project Activities

# Phase 1: SIEM Setup and Configuration

## Step 1: Prepare the Home Server

I used an old HP ProBook laptop as a dedicated home server.

Activities performed:

- Installed Debian 13.
- Prepared the server for security monitoring.
- Connected the server to my home network.

**Screenshot: Home Server Setup**

![Home Server Setup](https://github.com/user-attachments/assets/aef0af48-6453-4179-91fa-703b4e3dee04)

## Step 2: Download Wazuh Docker

Downloaded the Wazuh Docker repository to deploy the SIEM components.

**Screenshot: Downloading Wazuh Docker**

![Download Wazuh Docker](https://github.com/user-attachments/assets/7ee2d90e-c913-4d72-b440-232b9ecbde53)

## Step 3: Generate Wazuh Certificates

Generated the required security certificates for communication between the Wazuh components.

**Screenshot: Generating Certificates**

![Generate Certificates](https://github.com/user-attachments/assets/2c4a0c47-6993-452e-83d7-384fcb633d74)

![Certificate Generation](https://github.com/user-attachments/assets/61e67ff3-504a-4600-beed-abec84b2ce31)

## Step 4: Configure Credentials and Validate Deployment

Configured the Wazuh credentials and checked the Docker configuration before starting the services.

**Screenshot: Configuration and Validation**

![Configure Credentials](https://github.com/user-attachments/assets/d32efa15-5139-4575-927d-1a3ce0fb00aa)

## Step 5: Start Wazuh Services

Started the Wazuh services using Docker Compose and confirmed that the deployment was running.

**Screenshot: Wazuh Services Running**

![Start Wazuh Services](https://github.com/user-attachments/assets/c7cf1103-d96c-49e4-9a80-aff77703dab1)

## Step 6: Access the Wazuh Dashboard

Accessed the Wazuh dashboard from my Windows computer through a web browser.

This allowed me to manage the SIEM and monitor security events from another device.

**Screenshot: Wazuh Dashboard**

![Wazuh Dashboard](https://github.com/user-attachments/assets/8667be62-a098-447f-96fb-94bb8a071b5b)

## Step 7: Install and Connect the Windows Agent

Installed the Wazuh agent on my Windows computer and connected it to the Wazuh manager.

This allowed Wazuh to collect security information from the Windows endpoint.

**Screenshot: Windows Agent Installation**

![Windows Agent Installation](https://github.com/user-attachments/assets/c5e3efa8-4509-4a46-b01c-7426022a1705)

## Step 8: Verify Windows Event Collection

Confirmed that the Windows endpoint was communicating with Wazuh and that security events were being collected.

**Screenshot: Windows Event Collection**

![Windows Event Collection](https://github.com/user-attachments/assets/b061dff5-2c5c-48e6-ba5b-2fbfea123726)

## Step 9: Install Suricata

Installed Suricata on Debian 13 to provide network intrusion detection.

**Screenshot: Suricata Installation**

![Suricata Installation](https://github.com/user-attachments/assets/4a4af3a8-3740-414b-8548-7fbee8289841)

Fixed the initial configuration issues and successfully started the Suricata service.

**Screenshot: Suricata Service Started**

![Suricata Service Started](https://github.com/user-attachments/assets/c198e762-e953-4abb-8279-ef2d8dbcd831)

Verified the Suricata installation and configuration.

**Screenshot: Suricata Configuration**

![Suricata Configuration](https://github.com/user-attachments/assets/7eaaecec-3d65-4c1e-9cc6-b08951305764)

## Step 10: Configure Suricata Network Monitoring

Configured Suricata to monitor the `wlo1` network interface on the Debian server.
<img width="445" height="382" alt="image" src="https://github.com/user-attachments/assets/8ecc48e1-d15a-4444-9ce2-49b22b1c38ac" />

Activities performed:

- Configured the correct network interface.

- Updated Suricata detection rules.
- Started and verified the Suricata service.
- Enabled EVE JSON logging.
- Confirmed that network events were being recorded in `eve.json`.

## Step 11: Integrate Suricata with Wazuh

Integrated Suricata with the Wazuh manager to collect and analyse network security events from a central dashboard.

Activities performed:

- Mounted `/var/log/suricata/eve.json` into the Wazuh Manager container.

- Configured Wazuh to collect Suricata JSON events.
- Increased the JSON decoder field limit to handle Suricata events.
- Restarted the Wazuh Manager.
- Confirmed that Wazuh was successfully analysing the Suricata log file.
- Verified that Suricata alerts were appearing in Wazuh `alerts.json`.


**Note:** Suricata currently monitors traffic visible to the Debian server. It does not capture all traffic across the home network.

---
### Step 12: Verify Suricata Alerts in Wazuh

Verified that Wazuh successfully collected and processed Suricata JSON events.

- Wazuh rule ID: 86601
- Decoder: JSON
- Alert groups: ids, suricata
- Source: /var/log/suricata/eve.json

Confirmed that Suricata alerts were generated from network traffic.

<img width="958" height="475" alt="image" src="https://github.com/user-attachments/assets/5b7d0734-63a8-4bbc-ab39-4b986ce69145" />


#### Verification Results

Successfully integrated Suricata with Wazuh.

- Wazuh rule ID: 86601
- Decoder: JSON
- Alert group: ids, suricata
- Events displayed in Threat Hunting: 704
- Time range: Last 24 hours

Suricata alerts were successfully collected, processed
and displayed in the Wazuh dashboard.
<img width="959" height="478" alt="image" src="https://github.com/user-attachments/assets/ef92c566-0024-4f6a-ba90-1e67d912105e" />


# Phase 2: Attack Simulation and Threat Detection


This phase focuses on simulating common cyberattacks in a controlled home lab, detecting them using security monitoring tools, and investigating the resulting alerts.

Each attack will be performed and investigated individually. After identifying the activity, a suitable response or recommendation will be documented before moving on to the next attack.

### Planned Activities

1. **Port Scanning**
   - Simulate Nmap scans.
   - Detect and investigate scanning activity.
   - Identify the source IP and exposed ports.
   - Recommend or apply appropriate restrictions.

2. **SSH Brute-Force Attack**
   - Simulate controlled failed login attempts.
   - Detect and investigate authentication alerts.
   - Identify the source IP and targeted account.
   - Apply measures to prevent further attempts.

3. **Web Attack Simulation**
   - Simulate common web attacks in a controlled environment.
   - Detect and investigate suspicious requests.
   - Identify affected services and potential risks.
   - Recommend or apply appropriate protection.

4. **Suspicious Network Activity**
   - Generate controlled suspicious network traffic.
   - Detect and investigate Suricata alerts.
   - Identify the source, destination and nature of the activity.
   - Recommend or apply suitable blocking measures.




1. use my kali to scan my homeserver - this can be done by hackers to find open ports to attack so we will use my kali to run
nmap and we will be watching or wazuh from main laptop that uses Suricata from home server to catch the attack 

step one check if my kali can reach my homeserver thru ping
<img width="409" height="148" alt="image" src="https://github.com/user-attachments/assets/b13a6a48-92f1-49b7-9b2e-3e46a77b31fc" />

perfom the nmap scan 
<img width="405" height="257" alt="image" src="https://github.com/user-attachments/assets/12c9a0c0-7f8d-4800-871c-e75a1a063afb" />

next i checked my wazuh i went to events under threat hunting and set the timer to 24 hrs only and i checked for when the scan happed since i remember running the scan around(time) but in an actual scenario i would be investigating this as i go
then i found 
<img width="959" height="481" alt="image" src="https://github.com/user-attachments/assets/2ca82363-e366-413c-8f31-6d26da2749c9" />

The alerts include:
- SURICATA HTTP Request line incomplete
- SURICATA HTTP unable to match response to request
- SURICATA Applayer Detect protocol only one direction
- SURICATA HTTP request field missing colon
- SURICATA Applayer Mismatch protocol both directions
These indicate that Suricata encountered traffic that did not match the expected application protocol. This is consistent with the unusual probes generated during our Nmap scan.

then to further inspect you open the log its self and go thru the detials 
<img width="479" height="441" alt="image" src="https://github.com/user-attachments/assets/4ee067a2-251b-4fab-9458-3fe03ca74c2e" />

**Wazuh Detection Evidence**

Wazuh received a Suricata alert associated with traffic from Kali Linux (192.168.100.5) to JUMANA (192.168.100.27). The alert identified an incomplete HTTP request on TCP port 8080 during the Nmap scan.

### Recommendation

Although the scan did not identify a confirmed compromise, it demonstrated that several TCP ports are accessible on JUMANA.

- Keep only necessary services and ports accessible.
- Restrict administrative services such as SSH to trusted devices.
- Monitor network activity for unexpected connections and repeated scanning attempts.
- Continue using Suricata and Wazuh to detect and investigate suspicious traffic.
- Identify and verify the source IP address of unexpected scans to determine whether the activity comes from an authorised device or an unknown host.
- Investigate the source device and its owner before taking any blocking action.

No services were blocked or disabled because the currently accessible ports are required for the home lab.



## ssh brute force

#### Step 1: Verify SSH Availability

Used Nmap from Kali Linux to check whether SSH was accessible on JUMANA.

**Finding:** TCP port 22 was open, confirming that the SSH service was reachable.

**Evidence:** Nmap scan showing port 22 open.
<img width="411" height="169" alt="image" src="https://github.com/user-attachments/assets/0581d9f3-f174-442e-99be-c80c22532d87" />

next generate a false log in attaempt 

<img width="408" height="109" alt="image" src="https://github.com/user-attachments/assets/b6d426bd-b4f1-4798-9816-2eda7d9a18ed" />








### Tools and Technologies

- **Kali Linux:** Attack simulation.
- **Wazuh:** Security monitoring and alert investigation.
- **Suricata:** Network intrusion detection.
- **Debian:** Home lab server.

### Expected Outcomes

- Gain practical experience simulating common attacks.
- Detect and investigate suspicious security events.
- Identify relevant IP addresses, ports and affected services.
- Apply basic defensive measures.
- Document findings, responses and lessons learned.
This is the main practical phase of the project.

The objective is to simulate controlled security activities, observe how Wazuh and Suricata respond, and investigate the alerts generated.

Each test will include:

- **Objective:** What I want to test.
- **Activity:** What I did.
- **Detection:** What Wazuh or Suricata detected.
- **Findings:** What the results mean.
- **Evidence:** Screenshots of the activity and alerts.

## Test 1: To Be Added

## Test 2: To Be Added

## Test 3: To Be Added

---

# Phase 3: Findings, Lessons Learned and Conclusion

## Key Findings

To be completed after the attack simulation and detection tests.

## Challenges Encountered

To be completed as the project progresses.

## Lessons Learned

To be completed after the practical testing phase.

## Conclusion

To be completed after all project activities and tests have been completed.

---

# 3. Tools and Technologies

| Tool | Purpose |
|---|---|
| Debian 13 | Home server operating system |
| Wazuh 4.14.10 | SIEM and endpoint security monitoring |
| Suricata 7.0.10 | Network intrusion detection |
| Docker | Deployment and management of Wazuh |
| Windows 11 | Endpoint monitoring |
| Huawei HG8245X6-20 | Home network environment |
| GitHub | Project documentation and evidence |

---

## 4. Project Environment

| Component | Details |
|---|---|
| Server | HP ProBook 450 G2 |
| Hostname | JUMANA |
| Operating System | Debian 13 |
| SIEM | Wazuh 4.14.10 |
| IDS | Suricata 7.0.10 |
| Deployment | Docker |
| Endpoint | Windows 11 |
| Network Interface | `wlo1` |
| Network Environment | Home LAN |

**Project Status:** In Progress
