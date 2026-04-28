
The primary thermal design strategy for DOPAMINS is passive insulation supplemented
by electronics self-heating, with an active heater retained as a contingency. Based
on guidance from BEXUS technical staff at the 2026 training week, well-insulated
experiment enclosures on BEXUS flights maintain internal temperatures well above
operational limits without active heating, due to the near-vacuum environment at 
float altitude ( 30 km) eliminating convective heat loss.

Passive Insulation
The internal surfaces of the outer Al 5052 panels are lined with 25 mm XPS foam
(thermal conductivity λ = 0.033 W/(m·K)). The total enclosure surface area for the
300 × 300 × 190 mm box is 0.408 m2
. The steady-state conductive heat loss through
the foam is:


<img width="382" height="62" alt="qloss" src="https://github.com/user-attachments/assets/b1de9e9e-0792-420c-a8df-aca9efb754b5" />



Electronics Self-Heating
Based on the power budget in Table 4.7, the average internal power dissipation from
all active electronics (FPGA, ADCs, amplifiers) is [to be updated with measured FPGA
draw, currently estimated at 37.4 W average, excluding the contingency heater contribution from Table 4.7]. At thermal equilibrium, the estimated internal temperature
at float altitude (ambient ≈ −60 ◦C) is:

<img width="387" height="48" alt="tinternal" src="https://github.com/user-attachments/assets/872110ae-b698-4e5f-8e96-eec3a4a5e848" />




This is well within the operational temperature range of all components per requirement
P-9. A summary of the thermal equilibrium for different dissipation scenarios is given
in the table:



<img width="520" height="120" alt="table" src="https://github.com/user-attachments/assets/cc2972b8-ae52-46f5-b785-c3a9fbe7bc8d" />





**The plot:**
<img width="1081" height="525" alt="newplot (5)" src="https://github.com/user-attachments/assets/3ed11548-12e7-478b-94e3-db74f566078c" />

