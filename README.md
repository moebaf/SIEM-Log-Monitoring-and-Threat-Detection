# SIEM-Log-Monitoring-and-Threat-Detection


## Objective

Set up and configure a functional Wazuh SIEM on my Debian home server to monitor my home network for suspicious activities and potential security threats.

Configure the Debian server to provide network monitoring and potentially act as a gateway for network traffic. Connect other devices to Wazuh for endpoint monitoring, file integrity monitoring and security event collection.

Access the Wazuh dashboard from my main computer and configure alerts to notify me whenever suspicious activity is detected.


## Tools Used
- Tool 1
- Tool 2

## Activities Performed
Phase 1: Prepare the home server
The project used your old HP ProBook as a dedicated home server.
<img width="936" height="763" alt="Screenshot 2026-11-17 182844" src="https://github.com/user-attachments/assets/aef0af48-6453-4179-91fa-703b4e3dee04" />

Download Wazuh Docker
<img width="931" height="950" alt="Screenshot 2026-11-17 184902" src="https://github.com/user-attachments/assets/7ee2d90e-c913-4d72-b440-232b9ecbde53" />

Generate Wazuh certificates
<img width="907" height="169" alt="Screenshot 2026-11-17 190244" src="https://github.com/user-attachments/assets/2c4a0c47-6993-452e-83d7-384fcb633d74" />

<img width="924" height="758" alt="Screenshot 2026-11-17 190400" src="https://github.com/user-attachments/assets/61e67ff3-504a-4600-beed-abec84b2ce31" />

Configure credentials and validate the deployment
<img width="886" height="825" alt="Screenshot 2026-11-17 192907" src="https://github.com/user-attachments/assets/d32efa15-5139-4575-927d-1a3ce0fb00aa" />

Start the Wazuh services
<img width="914" height="819" alt="Screenshot 2026-11-17 194645" src="https://github.com/user-attachments/assets/c7cf1103-d96c-49e4-9a80-aff77703dab1" />

Access the Wazuh dashboard
<img width="1918" height="571" alt="Screenshot 2026-11-17 201315" src="https://github.com/user-attachments/assets/8667be62-a098-447f-96fb-94bb8a071b5b" />

Install the Windows Wazuh agent
<img width="703" height="382" alt="Screenshot 2026-11-18 181323" src="https://github.com/user-attachments/assets/c5e3efa8-4509-4a46-b01c-7426022a1705" />

Windows event collection
<img width="1912" height="908" alt="Screenshot 2026-11-18 181736" src="https://github.com/user-attachments/assets/b061dff5-2c5c-48e6-ba5b-2fbfea123726" />



phase 2 send retrive the network logs using a pythin script

1. Confirmed router connectivity
- Verified that JUMANA could access the router at 192.168.100.1 over HTTPS.
2. Accessed the router interface
- Opened the router administration page through a web browser.
3. Inspected the router login page
- Examined its JavaScript files to understand the login and security-token process.
- Identified the login endpoint and token-generation mechanism.
4. Located the User Log page
- Navigated to Maintenance → User Log.
- Identified the page address as /index.asp.
5. Inspected browser network requests
- Opened Developer Tools and monitored requests while refreshing the User Log page.
6. Identified the log download endpoint
- Found /html/ssmp/userlog/logviewdown.cgi.
- Confirmed that it uses a POST request and returns HTTP 200.
7. Identified the required request parameters
- FileType
- RequestFile
- logtype
- x.X_HW_Token
8. Identified authentication requirements
- Found that the request uses router session cookies and a temporary security token.
- Identified the request content type as application/x-www-form-urlencoded.
9. Confirmed the downloaded log format
- Identified the downloaded file as hwontlog.txt.
- Confirmed that it is plain text encoded in UTF-8.
10. Inspected actual router log entries
- Confirmed that the file contains administrator logins, logouts, diagnostic activity and system events.


successfully reached the router's authentication endpoint and received a 67-byte response
<img width="343" height="86" alt="image" src="https://github.com/user-attachments/assets/cbff31bc-2dfa-4cfb-8469-7a0d0b72ac75" />

Perfect. We've confirmed that /asp/GetRandCount.asp returns a 64-character hexadecimal security token, preceded by a UTF-8 BOM.
<img width="430" height="251" alt="image" src="https://github.com/user-attachments/assets/7a077a32-884e-44e8-aa88-2015dd755a17" />

The router returned HTTP 200, and JUMANA received a session cookie.
<img width="398" height="98" alt="image" src="https://github.com/user-attachments/assets/bb656a6e-6511-4054-8f3c-a660564dfada" />



- Task 2
- Task 3

## Findings
Summarise what you discovered.


## Lessons Learned
Briefly explain the skills and knowledge gained.
