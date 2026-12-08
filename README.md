<img width="398" height="308" alt="image" src="https://github.com/user-attachments/assets/cf029b47-e227-420b-b716-64c48cc657d0" />## EXPERIMENT NO. 1 – VERIFICATION OF KIRCHHOFF'S LAWS

| **Name:** |  | **Reg. No.:** |  |
|---|---|---|---|
| **Date:** | | **Batch / Section:** | |

---

## AIM

a. To verify Kirchhoff's Voltage Law (KVL) for the given circuit.

b. To verify Kirchhoff's Current Law (KCL) for the given circuit.

## APPARATUS REQUIRED

| S. No. | Component | Range / Rating | Quantity |
|:---:|:---:|:---:|:---:|
| 1 | Resistor | 1 kΩ | 3 |
| 2 | DC Voltmeter | 0–30 V | 3 |
| 3 | DC Ammeter | 0–0.2 A | 3 |
| 4 | Breadboard | — | 1 |
| 5 | Regulated Power Supply (RPS) | 0–30 V | 1 |
| 6 | Connecting wires | As required | As required |
| 7 | Simulation software | Proteus Design Suite | 1 |

## THEORY

**Kirchhoff's Voltage Law (KVL):** The algebraic sum of all voltage rises and voltage drops around any closed loop in an electrical circuit is zero.

**Kirchhoff's Current Law (KCL):** The algebraic sum of currents at any node is zero. In other words, the total current entering a node is equal to the total current leaving the node.

## PROCEDURE

### A. Verification of KVL

1. Connect the circuit as shown in the KVL circuit diagram.
2. Ensure that the RPS output is set to zero volts before switching it on.
3. Check that all meters are correctly connected and set to their zero positions.
4. Switch on the RPS and gradually set the required input voltage within the specified range.
5. Measure and record the voltage across each resistor using the voltmeters.
6. Repeat the measurements for different input-voltage values and tabulate the readings.

### B. Verification of KCL

7. Connect the circuit as shown in the KCL circuit diagram.
8. Ensure that the RPS output is set to zero volts before switching it on.
9. Check that all meters are correctly connected and set to their zero positions.
10. Switch on the RPS and gradually set the required input voltage within the specified range.
11. Measure and record the current in each branch using the ammeters.
12. Repeat the measurements for different input-voltage values and tabulate the readings.

## CIRCUIT DIAGRAMS

### A. KVL circuit diagram

<img width="373" height="257" alt="image" src="https://github.com/user-attachments/assets/7e6a1399-772c-4eb1-8b05-c9afb2de17a9" />


**Figure 1:** KVL verification circuit

### B. KCL circuit diagram
<img width="315" height="238" alt="image" src="https://github.com/user-attachments/assets/b4a48817-8b4b-4aa3-af5d-f33bc475cb67" />


**Figure 2:** KCL verification circuit

## SIMULATION USING PROTEUS

Build the KVL and KCL circuits in Proteus using the same resistor values and supply voltage as the hardware circuit. Place DC voltmeters and DC ammeters from the Virtual Instruments mode, run the simulation, and paste a screenshot showing the meter readings for each circuit.

### A. KVL simulation

<img width="511" height="300" alt="image" src="https://github.com/user-attachments/assets/d4ee8b7b-8f20-4f19-b2ef-e5645499e9b4" />

**Figure 3:** Proteus simulation of KVL circuit

### B. KCL simulation
<img width="517" height="342" alt="image" src="https://github.com/user-attachments/assets/1cf6cf80-92a8-4e35-a09b-b140c0062c42" />


**Figure 4:** Proteus simulation of KCL circuit

## OBSERVATION AND TABULATION

### A. KVL – Voltage measurements

<img width="446" height="223" alt="image" src="https://github.com/user-attachments/assets/0b7921e0-349c-41d9-9483-5932415d7d94" />


### B. KCL – Current measurements

<img width="122" height="312" alt="image" src="https://github.com/user-attachments/assets/93c168cc-3dbc-46f8-b673-7f33cdd85dd7" />

## CALCULATIONS

### A. KVL

According to KVL, **Vs = VR1 + VR2 + VR3**.

Substitute the observed values and verify that the algebraic sum of the voltage drops is approximately equal to the supply voltage.
<img width="182" height="311" alt="image" src="https://github.com/user-attachments/assets/fe7a7222-332c-46dc-98a5-b5431cce72b6" />
<img width="398" height="308" alt="image" src="https://github.com/user-attachments/assets/8fef7770-8917-4a89-af6b-025ff1d44516" />



**Figure 5:** KVL calculation

### B. KCL

According to KCL, **It = I1 + I2 + I3**.

Substitute the observed values and verify that the total current entering the node is approximately equal to the sum of the branch currents.
<img width="176" height="312" alt="image" src="https://github.com/user-attachments/assets/6d443d7d-4431-49a8-887c-8689463eae0c" />
<img width="127" height="317" alt="image" src="https://github.com/user-attachments/assets/40ad8113-9129-426c-9873-67407485d4b6" />



**Figure 6:** KCL calculation

## RESULT

Thus, Kirchhoff's Voltage Law (KVL) and Kirchhoff's Current Law (KCL) were verified experimentally and through Proteus simulation for the given circuits.
