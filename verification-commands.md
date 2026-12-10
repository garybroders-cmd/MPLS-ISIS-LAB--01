. Verification commands. Verification commands</br>

Check	Commands</br>
Core	show isis neighbors; show mpls ldp neighbor; show mpls forwarding-table</br>
PE and CE	show ip bgp summary; show ip route</br>
Spine and leaf	show ip ospf neighbors; show bgp l2vpn evpn summary; show nve peers; show nve vni; show ip route vrf PROD</br>
MTU	ping 172.2.4.1 source 172.1.4.1 packet-size 1550 df-bit (from LEAF-AAA-1; confirm size semantics on your release)</br>

<img width="482" height="176" alt="image" src="https://github.com/user-attachments/assets/48e7c115-1ec5-4f04-8518-0a8806eb95b9" />
