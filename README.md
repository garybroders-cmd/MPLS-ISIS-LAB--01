1. Overview</br>
Two data-centre sites, AAA and BBB, run VXLAN with a BGP EVPN control plane. They are joined across a six-router IS-IS/LDP core. Each site has a spine layer (EVPN route reflector and OSPF underlay), a CE (IPv4 BGP route reflector) and a PE. AAA has two spines and a vPC leaf pair; BBB has one spine and one leaf. Everything in BGP is AS 65000.
Route path: leaf loopback → OSPF → spine → iBGP → CE → iBGP → PE → redistributed into IS-IS → remote PE → iBGP → CE → spine. Leaves reach remote sites using the OSPF default route from their spines. Leaves also peer EVPN directly with the leaves at the other site.

Check NVE Peers</br>

LEAF-BBB-1# sho nve peers</br>
<img width="1318" height="211" alt="image" src="https://github.com/user-attachments/assets/41ce760f-dcf0-453f-a0c2-e4654ab15ef4" /></br>

<img width="1435" height="173" alt="image" src="https://github.com/user-attachments/assets/fd46aa80-3ed0-4045-a67b-6ec07a1332e8" /></br>

<img width="1431" height="179" alt="image" src="https://github.com/user-attachments/assets/2e8b3902-fc5e-4ad5-a6ff-c4fc4acc20e8" /></br>

sho vni

<img width="1435" height="725" alt="image" src="https://github.com/user-attachments/assets/e1f334dc-b355-4b16-bf8d-92281f918649" /></br>



Checks
show ip ospf neighbors

<img width="1318" height="164" alt="image" src="https://github.com/user-attachments/assets/6f2d4011-a167-4efd-9058-b43d0e695d86" /></br>

show bgp l2vpn evpn summary

<img width="1317" height="450" alt="image" src="https://github.com/user-attachments/assets/ac7066bd-04c9-414c-b817-88a8f2a77628" /></br>

show vpc 

<img width="1323" height="684" alt="image" src="https://github.com/user-attachments/assets/fa47adaa-0bb6-4ee6-983a-086a7860e15c" /></br>

show vpc consistency-parameters global

<img width="1437" height="762" alt="image" src="https://github.com/user-attachments/assets/1ba1248b-0b4f-44fd-ae70-278e78925868" /></br>









