1. Overview</br>
Two sites (AAA and BBB) are joined across a six-router MPLS core. Each site is a chain of PE, CE, spine and leaf. The leaves use VXLAN with a BGP EVPN control plane to stretch VLAN 100 (192.168.100.0/24) between the sites.
The core runs IS-IS Level 2 with LDP. Site underlay routes pass leaf to spine by OSPF, spine to CE to PE by iBGP (AS 65000), and are then redistributed into the core IS-IS. There is no BGP between the PEs and no MPLS VPN or VRF separation in the core.
<img width="468" height="143" alt="image" src="https://github.com/user-attachments/assets/aeb40606-ca69-478f-a988-6051cea0624c" />

