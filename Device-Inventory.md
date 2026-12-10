Device inventory
Device	Platform / software	Loopback0	Role
vios1	IOSv 15.4	172.16.1.1	Core (P)
ivos2	IOSv 15.4	172.16.2.1	Core (P)
ivos3	IOSv 15.4	172.16.3.1	Core (P)
ivos4	IOSv 15.4	172.16.4.1	Core, attaches AAA
ivos5	IOSv 15.4	172.16.5.1	Core (P)
vios6	IOSv 15.4	172.16.6.1	Core, attaches BBB
PE-AAA / PE-BBB	CSR1000V, IOS XE 17.3	172.1.1.1 / 172.2.1.1	Provider edge
CE-AAA-1 / CE-BBB-1	CSR1000V, IOS XE 17.3	172.1.2.1 / 172.2.2.1	Customer edge, route reflector
SPINE-AAA-1 / SPINE-BBB-1	NX-OS 10.5(2)	172.1.3.1 / 172.2.3.1	Spine, route reflector
LEAF-AAA-1 / LEAF-BBB-1	NX-OS 10.5(1)	172.1.4.1 / 172.2.4.1	Leaf, VTEP, gateway
<img width="468" height="246" alt="image" src="https://github.com/user-attachments/assets/09a19a97-575c-407f-816d-b6d50cdae97a" />
