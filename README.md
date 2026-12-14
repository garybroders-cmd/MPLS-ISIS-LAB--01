1. Overview</br>
Two data-centre sites, AAA and BBB, run VXLAN with a BGP EVPN control plane. They are joined across a six-router IS-IS/LDP core. Each site has a spine layer (EVPN route reflector and OSPF underlay), a CE (IPv4 BGP route reflector) and a PE. AAA has two spines and a vPC leaf pair; BBB has one spine and one leaf. Everything in BGP is AS 65000.
Route path: leaf loopback → OSPF → spine → iBGP → CE → iBGP → PE → redistributed into IS-IS → remote PE → iBGP → CE → spine. Leaves reach remote sites using the OSPF default route from their spines. Leaves also peer EVPN directly with the leaves at the other site.

Check NVE Peers</br>

LEAF-BBB-1# sho nve peers</br>
<img width="1318" height="211" alt="image" src="https://github.com/user-attachments/assets/41ce760f-dcf0-453f-a0c2-e4654ab15ef4" />



