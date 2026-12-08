# Ex. No: 6 Identifying MAC and IP Addresses Using Packet Tracer
________________________________________
# Objective
To use Cisco Packet Tracer simulation mode to capture and analyze MAC and IP address information for both local and remote network communication.
________________________________________
# Apparatus/Tools Required
•	Cisco Packet Tracer<br>
•	Pre-configured network topology (as provided in the activity file)<br>
•	PCs, switches, router, hub, and wireless access point (as per given setup)<br>
________________________________________
# Network Topology Diagram
# Description:
•	The topology contains a local network (172.16.31.0/24) connected to a remote network (10.10.10.0/24) via a router.<br>
•	Devices include PCs, switches, hub, and wireless AP.<br>
(Insert screenshot of your Packet Tracer setup here)<br>
________________________________________
# IP Addressing Table
(Example – actual values from simulation)<br>
Device	IPv4 Address	Subnet Mask	MAC Address<br>
PC-A	172.16.31.5	255.255.255.0	00D0:D311:C788<br>
PC-B	172.16.31.2	255.255.255.0	000C:85CC:1DA7<br>
Router (G0/0)	172.16.31.1	255.255.255.0	00D0:BA8E:741A<br>
PC-Remote	10.10.10.2	255.255.255.0	00D0:588C:2401<br>
________________________________________
# Procedure
# Part 1: Local Network Communication
1.	Click PC-A (172.16.31.5) and open the Command Prompt.<br>
2.	Enter ping 172.16.31.2.<br>
3.	Switch to Simulation Mode and repeat the ping.<br>
4.	When the PDU appears, click it and record: Destination MAC, Source MAC, Source IP, Destination IP, and the device name.<br>
5.	Use Capture/Forward to follow the PDU through the network until it reaches PC-B.<br>
6.	Record the information in a table.<br>
7.	Repeat the above process for:<br>
o	Ping from 172.16.31.3 to 172.16.31.2<br>
o	Ping from 172.16.31.5 to 172.16.31.4<br>
Part 2: Remote Network Communication<br>
1.	From PC-A (172.16.31.5), enter ping 10.10.10.2.<br>
2.	Switch to Simulation Mode and repeat the ping.<br>
3.	When the PDU appears, note the Destination MAC, Source MAC, Source IP, and Destination IP.<br>
4.	Follow the PDU step-by-step until it reaches the remote PC.<br>
5.	Observe how MAC addresses change at the router while IP addresses remain constant end-to-end.<br>
________________________________________
# Example Data Recording Table
At Device	Dest. MAC	Src MAC	Src IPv4	Dest IPv4<br>
172.16.31.5	000C:85CC:1DA7	00D0:D311:C788	172.16.31.5	172.16.31.2<br>
Switch1	000C:85CC:1DA7	00D0:D311:C788	N/A	N/A<br>
172.16.31.2	00D0:D311:C788	000C:85CC:1DA7	172.16.31.2	172.16.31.5<br>
________________________________________
# Output (Screenshots)
•	PDU details for local communication<br>
step 1

<img width="593" height="630" alt="Screenshot 2026-08-05 104119" src="https://github.com/user-attachments/assets/e2998238-b1cd-46c5-a88f-977e3076aaaf" />
<img width="1335" height="911" alt="Screenshot 2026-08-05 104242" src="https://github.com/user-attachments/assets/0091f2a9-8ee6-4b8b-a92f-e1ba994fad0c" />

step 2

<img width="1467" height="937" alt="Screenshot 2026-08-05 104413" src="https://github.com/user-attachments/assets/d07af256-6f8f-414a-9c6d-a47439c5ebf9" />
<img width="1545" height="971" alt="Screenshot 2026-08-05 104429" src="https://github.com/user-attachments/assets/b2fc12e6-f8c2-443a-b092-503c06ca2142" />

<img width="1732" height="1005" alt="Screenshot 2026-08-05 104550" src="https://github.com/user-attachments/assets/7b5bd6a5-a661-4a95-86e4-0b8c673af274" />
<img width="1597" height="962" alt="Screenshot 2026-08-05 104645" src="https://github.com/user-attachments/assets/7eac0f10-e4f8-4847-b195-7fd84bcdce41" />



•	PDU details for remote communication<br>

<img width="1917" height="1132" alt="Screenshot 2026-08-05 105329" src="https://github.com/user-attachments/assets/150e1764-be0b-4f69-a1a2-36fa417c2061" />
<img width="1660" height="1008" alt="Screenshot 2026-08-05 105553" src="https://github.com/user-attachments/assets/912d8543-5f58-4000-8b5e-c7abb439999e" />


•	Tables showing MAC/IP changes through each device<br>

<img width="1910" height="1195" alt="Screenshot 2026-08-05 110200" src="https://github.com/user-attachments/assets/49b2cc53-33dd-4f2c-906a-6c54b97aa83b" />


________________________________________
# Result
Successfully captured and analyzed MAC and IP addresses for both local and remote communications. Verified that MAC addresses change at each hop while IP addresses remain constant from source to destination.
