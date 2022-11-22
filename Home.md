Welcome to the CCNA wiki!

Elements of good network design:

1. Cost
2. Speed  
3. Availability - Measure of how available your network is 
                - Measure of network uptime
4  Reliability  - The quality of performing consistently well
5  Scalability  - Capability to adapt to network growth 
6. Security 
     Software - Configure firewall to avoid network intruders
     Hardware - Network devices security
7. Topology     - Interconnection of network devices via network diagram 

REDUNCANCY - Having at least two of everything

   % availability = time operating - time offline / time operating

  HIERARCHICAL NETWORK DESIGN
 MAIN AND BACKUP - CORE - BACKUP CORE switch - distribution switch -distribution switch backup - access switch - access switch backup - end devices

4 Steps to have High Availability network 
   - Hierarchical network design
   - Devices redundancy
   - Link hardening / Bundling Technology
   - FIRST HUB REDUNDACY PROTOCOL 

  2 Side 
   - LAN -Local Area Network - Interconnection of network devices provided by company.
       - Lan Ingredient
         - Switches
         - End devices - PC, Servers, Network Printers
       - Lan Speed
         - Ethernet - 10mpbs
         - Fast Ethernet - 100mpbs
         - Gigabit Ethernet - 1000mpbs

FULL DUPLEX
> 2-WAY COMMUNICATION

AUTO-NEGOTIATION
- WHEN FAST SPEED DEVICE CONNECTED TO SLOW DEVICE IT SWITCHES TO SLOW SPEED

BUNDLING TECHNOLOGY
- LAN - Etherchannel - configure Two or more physical links to act as one logical link at the same time without the need of equipment upgrade
                     - gives redundancy to ensure the systems up and running and to avoid downtime when network failure occurs
- WAN - Multilink - configure  two or more bandwidth speed to get the required bandwidth speed 
                  - gives redundancy to ensure the systems up and running and to avoid downtime when network failure occurs
TRANSMIT = UPLOAD = UPLOAD
RECEIVE = DOWNLOAD = DOWNLINK

   - WAN -Wide Area Network - Interconnection of network devices provided by network/service provider
       - Wan Ingredient
         - Routers
         - Wan Connections 
            -LIST LINE
            -VSAT
         - WIDE SPEEDS
           - T1 -- 1.544 MBPS
           - E1 -- 2.048 MBPS
           - T3/DS3 -- 44.736 MPBS
           - OC1 -- 51.84 MBPS
           - OC2 -- 102 MPBS
           - OC3/STM-1 -- 155.52 MPBS
           - OC12/ -- 622.08 MPBS
CIR -COMMITED INFO RATE

 3 Speed Terminologies
   - Bandwidth - Theoretical Maximum Speed
   - Throughput - Actual Speed = Affected by total numbers of user.
   - Latency - Network delay measure in millisecond
             - Total roundtrip time

3 Types of Traffic:
-Data - 
-Voice
-Video