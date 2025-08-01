# Packet-Tracer---Create-a-Simple-Network
# Packet Tracer - Create a Simple Network

## Objective
Build a simple wired and wireless network in Cisco Packet Tracer, configure end devices for connectivity, and verify network access. In this lab, I built a simple home network in Cisco Packet Tracer using both wired and wireless connections. I connected a PC and laptop to a wireless router, linked the router to a cable modem, and set up internet access. I configured the PC to use DHCP and confirmed it could reach the Cisco server. I also installed a wireless card in the laptop, connected it to the network, and tested access through a web browser.

## Tools Used
- Cisco Packet Tracer (latest version)

## Summary of Tasks
1. **Build the Simple Network**
   - Deployed the following devices into the workspace:
     - **PC** (End Devices > End Devices > PC)
     - **Laptop** (End Devices > End Devices > Laptop)
     - **Cable Modem** (Network Devices > WAN Emulation > Cable Modem)
   - Renamed devices according to the Addressing Table.

2. **Connect the Devices**
   - **PC → Wireless Router**: Copper Straight-Through cable (PC FastEthernet0 → Wireless Router GigabitEthernet1)
   - **Wireless Router → Cable Modem**: Copper Cross-Over cable (Wireless Router Internet Port → Cable Modem Port 1)
   - **Cable Modem → Internet Cloud**: Coaxial cable (Cable Modem Port 0 → Cloud Coaxial 7)

3. **Configure the PC**
   - Verified DHCP was enabled.
   - Confirmed an IPv4 address in the `192.168.0.x` range was assigned.
   - Used `ipconfig /all` to verify configuration.
   - Successfully pinged `cisco.pka` server.

4. **Configure the Laptop for Wireless**
   - Powered off the laptop.
   - Removed the Ethernet copper module.
   - Installed a **Wireless WPC300N** module.
   - Powered on the laptop and connected to the **HomeNetwork** SSID.
   - Verified connectivity by opening a web browser and navigating to `cisco.pka`.

## Outcome
- Successfully built a mixed wired and wireless network in Cisco Packet Tracer.
- Configured end devices for DHCP-based IP assignment.
- Verified connectivity to internal and external network resources.
- Demonstrated both wired and wireless client configuration.

## Skills Demonstrated
- Network topology creation with mixed wired/wireless devices
- DHCP configuration verification
- Wired and wireless connectivity setup in Packet Tracer
- Device hardware module installation and replacement
- Basic connectivity troubleshooting using `ping` and `ipconfig`
- Web-based network connectivity verification

## Notes
The **PC** and **Laptop** received their IP addresses via DHCP from the wireless router, enabling both devices to connect to the network and reach the Cisco server.
