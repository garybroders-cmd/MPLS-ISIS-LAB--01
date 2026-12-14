1. Overview</br>
Two data-centre sites, AAA and BBB, run VXLAN with a BGP EVPN control plane. They are joined across a six-router IS-IS/LDP core. Each site has a spine layer (EVPN route reflector and OSPF underlay), a CE (IPv4 BGP route reflector) and a PE. AAA has two spines and a vPC leaf pair; BBB has one spine and one leaf. Everything in BGP is AS 65000.
Route path: leaf loopback → OSPF → spine → iBGP → CE → iBGP → PE → redistributed into IS-IS → remote PE → iBGP → CE → spine. Leaves reach remote sites using the OSPF default route from their spines. Leaves also peer EVPN directly with the leaves at the other site.

Check NVE Peers</br>

LEAF-BBB-1# sho nve peers</br>
Interface Peer-IP                                 State LearnType Uptime   Router-Mac</br>
--------- --------------------------------------  ----- --------- -------- -----------------</br>
nve1      172.1.4.1                               Up    CP        01:12:09 5016.0000.1b08</br>
nve1      172.1.4.2                               Up    CP        00:56:16 5014.0000.1b08</br>
nve1      172.1.4.100                             Up    CP        01:12:09 0200.ac01.0464</br>


