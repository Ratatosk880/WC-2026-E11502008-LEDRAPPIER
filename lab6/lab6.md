# Lab 6: NTN Initial Access and RRC Connection Setup (Student Guide)

## 1. Lab Objectives

In this lab, you will use the OAI RFsimulator to create a transparent LEO satellite channel and observe how a UE performs synchronization, reads system information, completes Random Access, and establishes an RRC connection in an NTN environment with long propagation delay and Doppler shift.

This lab ends when `RRCSetupComplete` and `RRC_CONNECTED` are observed. Later procedures such as NAS Registration, PDU Session establishment, and user-plane traffic are outside the scope of this lab.

The main procedure is:

```text
Load the LEO satellite channel model
→ Cell search / initial synchronization
→ MIB / SIB1 / SIB19
→ Msg1 PRACH
→ Msg2 RAR
→ Msg3 RRCSetupRequest
→ Msg4 RRCSetup
→ RRCSetupComplete
→ RRC_CONNECTED
```

## 2. Files Produced in This Lab

You will start the gNB, T-tracer recorder, and NR UE and produce the following files from the same experiment run:

| File | Purpose |
|---|---|
| `Lab6-NTN-ue.log` | Observe initial synchronization, SIB19, satellite delay, Doppler, Random Access, and the RRC state. |
| `Lab6-NTN-gnb.log` | Cross-check the gNB, LEO channel model, and RFsimulator state when necessary. |
| `Lab6-NTN-macnr.pcap` | Use Wireshark to inspect MIB, SIB1, SIB19, RAR, and RRC messages. |

Complete the data collection and confirm that RRC Setup succeeded before analyzing your log and PCAP files.

## 3. Prerequisites

Before starting the lab, confirm that:

1. The OAI gNB and NR UE have been built.
2. All commands below are executed from the `openairinterface5g` root directory.

This lab does not analyze Core procedures. The Core is started only to allow the normal SA UE procedure to run reliably.
## 4. Start the NTN System and Collect Data

### 4.1 Create the output directory

```bash
cd openairinterface5g
mkdir -p lab6-artifacts
```

Use three terminals and start the components in this order:

```text
Terminal A: gNB
Terminal B: T-tracer recorder
Terminal C: NR UE
```

### 4.2 Terminal A: Start the NTN gNB

From the `openairinterface5g` root directory, run:

```bash
sudo -E env RFSIMULATOR=server stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-softmodem \
  -O ci-scripts/conf_files/gnb.sa.band254.u0.25prb.rfsim.ntn-leo.conf \
  --rfsim \
  --gNBs.[0].plmn_list.[0].mcc 208 \
  --gNBs.[0].plmn_list.[0].mnc 95 \
  --gNBs.[0].tracking_area_code 40960 \
  --gNBs.[0].amf_ip_address.[0].ipv4 192.168.70.133 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.[0].NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  --T_stdout 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-gnb.log
```

When the following message appears, leave this terminal running and continue to the next step:

```text
T tracer: waiting for connection on 0.0.0.0:2021
```

### 4.3 Terminal B: Start the T-tracer recorder

Open another terminal, enter the `openairinterface5g` root directory, and run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/record \
  -d common/utils/T/T_messages.txt \
  -o lab6-artifacts/Lab6-NTN.raw \
  -on WIRESHARK
```

After the recorder connects, the gNB will continue starting. Wait until Terminal A displays:

```text
Running as server waiting opposite rfsimulators to connect
```

### 4.4 Terminal C: Start the NTN NR UE

In a third terminal, enter the `openairinterface5g` root directory and run:

```bash
sudo -E stdbuf -oL -eL \
  ./cmake_targets/ran_build/build/nr-uesoftmodem \
  -O targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --band 254 \
  -C 2488400000 \
  --CO -873500000 \
  -r 25 \
  --numerology 0 \
  --ssb 60 \
  --rfsim \
  --rfsimulator.[0].serveraddr 127.0.0.1 \
  --rfsimulator.[0].prop_delay 20 \
  --rfsimulator.[0].options chanmod \
  --time-sync-I 0.1 \
  --ntn-initial-time-drift -46 \
  --initial-fo 57340 \
  --cont-fo-comp 2 \
  2>&1 | tee lab6-artifacts/Lab6-NTN-ue.log
```

Do not omit `prop_delay` or `chanmod`. The UE must load the LEO channel model that matches the gNB so that it can decode the PBCH under the simulated delay and Doppler conditions.

### 4.5 Confirm the RRC Setup result

Run the following command in a fourth terminal, or after stopping the UE:

```bash
grep -nE \
'SAT_LEO|propagation delay|Doppler|Initial sync successful|SIB1 decoded|SIB19|4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

At minimum, you must find the following evidence:

```text
Initial sync successful
Found SIB19
4-Step RA procedure succeeded
Received NR_RRCSetup
State = NR_RRC_CONNECTED
Generating RRCSetupComplete
```

### 4.6 Stop the components

When data collection is complete, press `Ctrl+C` in each terminal in this order:

1. NR UE
2. T-tracer recorder
3. gNB

### 4.7 Convert the T-tracer raw file to PCAP

From the `openairinterface5g` root directory, run:

```bash
./cmake_targets/ran_build/build/common/utils/T/tracer/macpdu2wireshark \
  -d common/utils/T/T_messages.txt \
  -i lab6-artifacts/Lab6-NTN.raw \
  -no-bind \
  -to-file lab6-artifacts/Lab6-NTN-macnr.pcap
```

Check the generated files:

```bash
ls -lh lab6-artifacts/Lab6-NTN*
```

At minimum, the following files should exist:

```text
Lab6-NTN-gnb.log
Lab6-NTN-ue.log
Lab6-NTN.raw
Lab6-NTN-macnr.pcap
```

## 5. Submission Format

Use the log and PCAP files generated by your own experiment for every step. Each screenshot must show enough context to identify the relevant log line, Wireshark frame, or expanded field. Add a brief explanation below each screenshot. You do not need to draw boxes or arrows on the screenshots.

## 6. Task 1: LEO Channel and Initial Synchronization — 15 points

This task uses the UE log to confirm that the UE loaded the LEO satellite channel model and completed initial synchronization in the presence of delay and Doppler shift. These are internal RFsimulator and UE PHY states and cannot be proven using only the MAC-NR PCAP.

### Step 1: Find the LEO channel and synchronization evidence

From the `openairinterface5g` root directory, run:

```bash
grep -nE \
'SAT_LEO_TRANS|propagation delay|Downlink delay|Initial sync successful' \
lab6-artifacts/Lab6-NTN-ue.log | head -n 10
```

Your screenshot must include:

- `SAT_LEO_TRANS`
- Satellite orbit height
- `propagation delay`
- The first `Downlink delay` and `Doppler shift SAT->UE`
- `Initial sync successful` and the PCI

Record the values from your log:

```text
Satellite orbit height = 600.000000 km
Configured propagation delay = 20.000000 ms
Observed downlink delay = 18.885125 ms
Observed DL Doppler shift = 57.341459 kHz
PCI = 0
```

Submit the screenshot and briefly answer:

![task1](screenshots/task1.png)

**1. What do `propagation delay` and the first `Downlink delay` represent? Why might their values not be exactly the same?**
`propagation delay` (`20.000000 ms`) represents the static baseline propagation delay configured via the RFsimulator CLI (`--rfsimulator.prop_delay 20`), whereas `Downlink delay` (`18.885125 ms`) represents the instantaneous dynamic one-way delay computed by the `SAT_LEO_TRANS` channel model based on the simulated orbital geometry and satellite movement at that exact simulation instant.

**2. Which line proves that the UE successfully found and synchronized with the cell?**
Line `99` (`[PHY] Initial sync successful, PCI: 0`) proves that the UE successfully detected the cell's synchronization signals (PSS/SSS) and achieved downlink time and frequency synchronization with PCI `0`.

Scoring: complete log screenshot, 3 points; five correct values, 5 points; two reasonable explanations, 7 points.

## 7. Task 2: NR and NTN System Information — 20 points

### Step 1: Find MIB and SIB1 — 8 points

Open your `Lab6-NTN-macnr.pcap` in Wireshark and enter this display filter:

```wireshark
nr-rrc.mib_element || nr-rrc.systemInformationBlockType1_element
```

Select one MIB packet and one SIB1 packet. Expand the following fields:

```text
MIB:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-BCH-Message
→ mib

SIB1:
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformationBlockType1
```

Submit one screenshot for MIB and one for SIB1, then record:

```text
MIB frame number = 11
MIB transport channel = BCH (0)
SIB1 frame number = 12
SIB1 transport channel = DL-SCH (4)
SIB1 trackingAreaCode = 40960 (0x00a000)
```

![task21](screenshots/task21.png)  

![task22](screenshots/task22.png)  

Briefly answer below the screenshots:

**1. Why do MIB and SIB1 appear repeatedly in the PCAP instead of only once?**
MIB and SIB1 are periodically broadcast system-information messages transmitted continuously by the gNB so that any UE powering on, entering the cell, or losing synchronization can acquire essential physical-layer and cell-access parameters at any time.

**2. Even in an NTN experiment, why must the UE obtain MIB and SIB1 before continuing the access procedure?**
The MIB provides the core physical-layer timing and CORESET#0 parameters required to locate and decode SIB1, while SIB1 provides cell access rules, PLMN/TAC identity, common PRACH resources, and the scheduling information (`si-SchedulingInfo`) needed to locate and decode SIB19 for NTN compensation.

Scoring: two correctly expanded screenshots, 3 points; five correct fields, 2 points; two reasonable explanations, 3 points.

### Step 2: Find SIB19 — 12 points

First enter the following Wireshark display filter:

```wireshark
nr-rrc
```

Press `Cmd + F` on macOS or `Ctrl + F` on Windows/Linux. Select `Packet details` and `String`, then search for:

```text
sib19
```

Expand the following path:

```text
MAC-NR BCCH PDU
→ NR Radio Resource Control (RRC) protocol
→ BCCH-DL-SCH-Message
→ systemInformation
→ sib-TypeAndInfo
→ sib19-v1700
→ ntn-Config-r17
```

Your screenshot must show the SIB19 hierarchy and the main fields under `ntn-Config-r17`. Record:

```text
SIB19 frame number = 18
Transport channel = DL-SCH (4)
ntn-UlSyncValidityDuration-r17 = s5 (0)
cellSpecificKoffset-r17 = 40
ta-Common-r17 = 4627000
ta-CommonDrift-r17 = -230000
ephemerisInfo-r17 type = positionVelocity-r17 (0)
```

Next, confirm from the UE log that the UE received SIB19 and calculated NTN compensation:

```bash
grep -n -m1 'Found SIB19' \
  lab6-artifacts/Lab6-NTN-ue.log

grep -n -m1 'timing_advance_ntn:' \
  lab6-artifacts/Lab6-NTN-ue.log | fold -w 110
```

Submit one Wireshark screenshot and one UE log screenshot, then briefly answer:

![task23](screenshots/task23.png)  

![task24](screenshots/task24.png)  

**1. Compared with MIB and SIB1, what additional type of information does SIB19 provide?**
SIB19 provides Non-Terrestrial Network (NTN)-specific assistance information (`ntn-Config-r17`), including satellite ephemeris data (orbital position and velocity vectors), common timing advance (`ta-Common-r17`) and drift rate (`ta-CommonDrift-r17`), UL synchronization validity duration, and the cell-specific scheduling offset (`cellSpecificKoffset-r17`).

**2. Why does an NTN UE need timing/drift and satellite position/velocity information?**
Because a LEO satellite moves at high orbital velocity and creates a large, rapidly changing round-trip propagation delay (tens of milliseconds) and severe Doppler shift, the UE needs ephemeris and common TA/drift parameters to autonomously pre-compensate its uplink timing advance and carrier frequency before transmitting PRACH and UL-SCH.

**3. Does Wireshark's `cellSpecificKoffset-r17` correspond to `k_offset` in the UE log? What does this comparison prove?**
Yes, `cellSpecificKoffset-r17` (`40`) in Wireshark corresponds directly to the NTN scheduling offset `k_offset` used by the UE MAC scheduler (alongside `ta-Common-r17` = `4627000` and `ta-CommonDrift-r17` = `-230000`). This confirms that the UE successfully decoded SIB19 (`[NR_RRC] Found SIB19`, line `109`) and applied the gNB's broadcast NTN offset parameters to shift its uplink scheduling windows to accommodate the satellite round-trip delay.

Scoring: SIB19 Wireshark screenshot, 2 points; UE log screenshot, 2 points; seven correct fields, 4 points; three reasonable explanations, 4 points.

## 8. Task 3: Random Access — 20 points

### Step 1: Find Msg1 PRACH — 10 points

First, locate PRACH transmissions in the UE log:

```bash
grep -nE 'PRACH' \
  lab6-artifacts/Lab6-NTN-ue.log
```

The UE may transmit PRACH more than once if the first access attempt is not completed. Record the `frame.slot` and `preambleIndex` of each actual transmission in the log, then identify the final transmission that matches the gNB tracer and RAR:

```text
Number of PRACH transmissions in UE log = 548
Successful-chain PRACH frame.slot = 293.4 (UE log line 2817)
Successful-chain preambleIndex = 48
```

In Wireshark, clear the display filter. Press `Cmd + F` or `Ctrl + F`, select `Packet details` and `String`, and search for:

```text
RACH Preamble chosen
```

Record:

```text
PRACH tracer frame number = 10803
RAPID = 48
RACH Attempt Number = 0
```

Submit one UE log screenshot and one Wireshark screenshot, then briefly answer:

![task31](screenshots/task31.png)  

![task32](screenshots/task32.png)  


**1. Which `preambleIndex` in the UE log matches the `RAPID` in the gNB tracer? What does this comparison indicate?**
`preambleIndex = 48` (transmitted at `frame.slot = 293.4` on line `2817` of `Lab6-NTN-ue.log`) matches `RAPID = 48` in Wireshark frame `10803`. This indicates that the gNB successfully received and detected the specific PRACH preamble sent by the UE in that Random Access Occasion.

**2. If the UE log contains multiple PRACH transmissions but the gNB tracer shows only one RAPID, can you conclude that the other PRACH transmissions were never sent? Why or why not?**
No. The UE log records PHY-layer transmissions actually sent by the UE (`548` attempts across the run), whereas the gNB T-tracer (`RACH Preamble chosen`) only logs preambles successfully detected above the gNB's correlation threshold; earlier transmissions can be missed at the gNB due to residual time/frequency (Doppler) offset before full synchronization convergence or channel impairments.

Scoring: two screenshots, 4 points; six correct fields, 3 points; two reasonable explanations, 3 points.

### Step 2: Find Msg2 RAR — 10 points

In Wireshark, press `Cmd + F` or `Ctrl + F`. Select `Packet details` and `String`, then search for:

```text
MAC-NR RAR
```

If it is not found, search for `RAPID` and select the packet decoded as `MAC-NR RAR`. Expand the RAR and record:

```text
RAR frame number = 10805
RA-RNTI = 61 (0x003d)
RAPID = 48
Timing Advance = 13
Temporary C-RNTI = 23120 (0x5a50)
```

Submit one screenshot with the RAR fields expanded, then briefly answer:

![task33](screenshots/task33.png)  


**1. Does the RAR `RAPID` match the `preambleIndex` from the successful chain in Step 1? What does this indicate?**
Yes, both equal `48`. This confirms that the Random Access Response in frame `10805` is addressed specifically to the UE's preamble transmission from `frame.slot = 293.4` and provides its initial uplink timing adjustment and scheduling grant.

**2. What is the purpose of the `Temporary C-RNTI` assigned by the gNB in the RAR? In which later RRC message should the same RNTI appear again?**
The `Temporary C-RNTI` (`23120` / `0x5a50`) identifies the UE on the shared radio channel for subsequent Random Access messages and is promoted to the UE's permanent C-RNTI once contention resolution succeeds. The same RNTI appears again in the MAC context of **Msg3 (`RRCSetupRequest`)**, **Msg4 (`RRCSetup`)**, and **`RRCSetupComplete`**.

Scoring: RAR screenshot, 3 points; five correct fields, 4 points; two reasonable explanations, 3 points.

## 9. Task 4: RRC Connection Setup — 20 points

### Step 1: Find Msg3 RRCSetupRequest — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupRequest_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ UL-CCCH-Message
→ rrcSetupRequest
```

Submit one screenshot with `RRCSetupRequest` expanded and record:

```text
RRCSetupRequest frame number = 10811
Context RNTI = 23120 (0x5a50)
ue-Identity type = randomValue (1)
establishmentCause = mo-Signalling (3)
```

Briefly answer below the screenshot:

![task41](screenshots/task41.png)  

**1. Does the `Context RNTI` match the RAR `Temporary C-RNTI` from Task 3, Step 2? What does this comparison indicate?**
Yes, both equal `23120` (`0x5a50`). This confirms that the UE successfully received Msg2 (RAR) in frame `10805` and transmitted Msg3 (`RRCSetupRequest`) on the UL-SCH using the uplink grant and Temporary C-RNTI allocated by the gNB.

**2. Can the RRC connection be considered complete when only `RRCSetupRequest` has been observed? Why or why not?**
No. `RRCSetupRequest` (Msg3) is only an initial uplink request transmitted over the common control channel (CCCH); the RRC connection is not established until contention resolution succeeds, the gNB responds with `RRCSetup` (Msg4) to configure SRB1, and the UE confirms with `RRCSetupComplete`.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 2: Find Msg4 RRCSetup — 6 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetup_element
```

Select the result and expand:

```text
MAC-NR DL-SCH
→ Context
→ NR Radio Resource Control (RRC) protocol
→ DL-CCCH-Message
→ rrcSetup
→ radioBearerConfig
```

Your screenshot must show `Contention Resolution`, `Context RNTI`, `rrc-TransactionIdentifier`, and `srb-ToAddModList`. Record:

```text
RRCSetup frame number = 10812
Context RNTI = 23120 (0x5a50)
rrc-TransactionIdentifier = 1
Contention Resolution present = Yes
SRB identity = 1
```

Briefly answer below the screenshot:

![task42](screenshots/task42.png)  

**1. Is this message sent from the UE to the gNB or from the gNB to the UE? What role does it play in the four-step Random Access/RRC Setup procedure?**
It is sent from the **gNB to the UE** (`Direction: Downlink (1)` on `DL-CCCH-Message`). It acts as **Msg4** in the four-step Random Access procedure, resolving contention and delivering the dedicated radio resource configuration required to establish the RRC connection.

**2. `Contention Resolution` and `RRCSetup` appear in the same downlink message, which also contains SRB1 and `masterCellGroup`. What is the gNB completing or configuring here?**
At the MAC layer, the gNB completes **Contention Resolution** by echoing the UE's contention resolution identity so the UE confirms it won the RACH procedure and promotes its Temporary C-RNTI (`23120` / `0x5a50`) to its C-RNTI. At the RRC layer, the gNB configures **SRB1** (`srb-Identity: 1`) for dedicated RRC/NAS signaling and provides the initial physical/MAC cell-group parameters via **`masterCellGroup`** so the UE can transition to `RRC_CONNECTED`.

Scoring: screenshot, 2 points; five correct fields, 1 point; two reasonable explanations, 3 points.

### Step 3: Find RRCSetupComplete — 5 points

Enter this Wireshark display filter:

```wireshark
nr-rrc.rrcSetupComplete_element
```

Select the result and expand:

```text
MAC-NR UL-SCH
→ Context
→ RLC-NR
→ PDCP-NR
→ NR Radio Resource Control (RRC) protocol
→ UL-DCCH-Message
→ rrcSetupComplete
```

Your screenshot must show `UL-SCH`, `Context RNTI`, the PDCP uplink/SRB1 context, `rrcSetupComplete`, and the transaction ID. Record:

```text
RRCSetupComplete frame number = ______
Context RNTI = ______
rrc-TransactionIdentifier = ______
selectedPLMN-Identity = ______
```

Wireshark did not showed the RRCSetupComplete, so I used the UE log evidence : 

- **RRCSetupComplete log line:** `line 2829` (`[NR_RRC] [UE 0][RAPROC] Logical Channel UL-DCCH (SRB1), Generating RRCSetupComplete (bytes32)`)
- **Context RNTI:** `23120` (`0x5a50`, assigned in the matching `RAPID 48` RAR under `RA-RNTI 003d` and used for `RA-Msg3` at `298.9` and `NR_RRCSetup` at `299.7`)
- **rrc-TransactionIdentifier:** `1` (matched to `NR_RRCSetup` received on `DL-CCCH (SRB0)` at line `2825`)
- **selectedPLMN-Identity:** `1` (first entry in SIB1 `plmn-IdentityInfoList`, MCC `208` / MNC `95`)
- **Dedicated NAS payload:** `Initial NAS Message: Registration Request` (generated at line `2828` and encapsulated inside the 32-byte `RRCSetupComplete` PDU on `UL-DCCH (SRB1)`)

Briefly answer below the screenshot:

![task43](screenshots/task43.png)  

**1. Do this packet's RNTI and transaction ID match the earlier RAR and RRCSetup? What does this prove?**
Yes. The UE log confirms that the same connection context (`RA-RNTI 003d` / `RAPID 48` → `C-RNTI 0x5a50` / `23120`) carries `RA-Msg3` (`298.9`), completes contention resolution (`299.7`, line `2824`), adds `srb 1` (`[RLC] Added srb 1 to UE 0`, line `2826`), and immediately generates `RRCSetupComplete` on `UL-DCCH (SRB1)` (`line 2829`) in response to `NR_RRCSetup` (`rrc-TransactionIdentifier = 1`). This proves that `RRCSetupComplete` belongs to the exact same Random Access and RRC Setup transaction and confirms that SRB1 is active for dedicated signaling.

**2. Which procedure is completed by `RRCSetupComplete`? Even if it carries a `dedicatedNAS-Message`, can you conclude that 5GC Registration is complete?**
`RRCSetupComplete` completes the **RRC Connection Establishment** procedure over the radio interface. Even though the UE log shows `[NAS] Generate Initial NAS Message: Registration Request` encapsulated inside `RRCSetupComplete`, you cannot conclude that 5GC Registration is complete because this message only initiates the NAS registration procedure toward the AMF; NAS authentication, security mode control, and `Registration Accept` from the 5G Core have not yet taken place.

Scoring: screenshot, 2 points; four correct fields, 1 point; two reasonable explanations, 2 points.

### Step 4: Confirm the RRC state — 4 points

Run:

```bash
grep -nE \
'4-Step RA procedure succeeded|Received NR_RRCSetup|State = NR_RRC_CONNECTED|Generating RRCSetupComplete' \
lab6-artifacts/Lab6-NTN-ue.log
```

Submit one UE log screenshot containing all four lines and record their line numbers:

```text
4-Step RA procedure succeeded = line 2824
Received NR_RRCSetup = line 2825
State = NR_RRC_CONNECTED = line 2827
Generating RRCSetupComplete = line 2829
```

Briefly answer below the screenshot:

![task44](screenshots/task44.png)  

**1. Why is `4-Step RA procedure succeeded` alone insufficient to prove that RRC Connection Setup is complete?**
`4-Step RA procedure succeeded` is a MAC-layer confirmation that contention resolution passed and a valid C-RNTI was assigned, but it does not confirm that the RRC layer has processed the `RRCSetup` message, configured SRB1, transitioned the UE state machine to `NR_RRC_CONNECTED`, or generated `RRCSetupComplete`.

**2. What does `State = NR_RRC_CONNECTED` prove? Does it also prove that 5GC Registration and PDU Session establishment are complete?**
`State = NR_RRC_CONNECTED` proves that the radio-link RRC connection and SRB1 signaling radio bearer are established between the UE and the gNB. It does not prove that 5GC Registration or PDU Session establishment are complete, as those are higher-layer NAS/AMF/SMF core network procedures carried over SRB1/SRB2 after RRC setup.

Scoring: screenshot, 1 point; four correct line numbers, 1 point; two reasonable explanations, 2 points.

## 10. Task 5: The Complete NTN Procedure, Compared With Terrestrial NR — 25 points

Tasks 1 to 4 asked you to locate individual pieces of evidence. This task asks you to assemble them into one picture, and then to decide what NTN actually changed.

### Step 1: Draw the NTN initial access MSC — 10 points

Using the evidence collected in Tasks 1 to 4, draw a Message Sequence Chart between `UE` and `gNB`. Use the same two-lifeline format you used in Lab 5. Include the following events in the correct order and with the correct arrow direction:

1. LEO channel, propagation delay, and Doppler shift
2. Cell Search / Initial Synchronization
3. MIB, SIB1, and SIB19
4. Msg1 PRACH
5. Msg2 RAR
6. Msg3 RRCSetupRequest
7. Msg4 RRCSetup / Contention Resolution
8. RRCSetupComplete
9. `NR_RRC_CONNECTED`

Label every message with the evidence you recorded for it: a UE log line number or a Wireshark frame number. You may draw by hand or use Mermaid, draw.io, or another tool.

```mermaid
sequenceDiagram
    participant UE as UE (PCI: 0)
    participant gNB as gNB
    Note over UE,gNB: 1. LEO Channel (600 km), Prop Delay (20 ms / 18.885 ms), Doppler (57.34 kHz) [UE log lines 68, 78, 86]
    Note over UE: 2. Cell Search / Initial Synchronization [UE log line 99]
    gNB-->>UE: 3. MIB [PCAP Frame 11] / SIB1 [PCAP Frame 12, UE log line 104] / SIB19 [PCAP Frame 18, UE log line 109]
    UE->>gNB: 4. Msg1: PRACH Preamble (preambleIndex=48, Frame.Slot 293.4) [UE log line 2817, PCAP Frame 10803]
    gNB-->>UE: 5. Msg2: RAR (RA-RNTI=61, RAPID=48, TA=13, Temp C-RNTI=0x5a50 / 23120) [PCAP Frame 10805]
    UE->>gNB: 6. Msg3: RRCSetupRequest (CCCH, RNTI=0x5a50 / 23120) [PCAP Frame 10811]
    gNB-->>UE: 7. Msg4: RRCSetup + Contention Resolution (CCCH, TransID=1) [PCAP Frame 10812, UE log line 2825]
    UE->>gNB: 8. RRCSetupComplete (DCCH / SRB1, TransID=1) [UE log line 2829]
    Note over UE: 9. State = NR_RRC_CONNECTED [UE log line 2827]
```

Scoring: correct order, 4 points; correct arrow directions and UE/gNB roles, 3 points; evidence labelled on every message, 3 points.

### Step 2: Compare against the terrestrial procedure — 10 points

The chart below is the terrestrial initial access procedure you analyzed in Lab 5, on the band 78 rfsim setup used there. Use it as the reference for this step, together with your own Lab 5 work.

```mermaid
sequenceDiagram
    participant UE
    participant gNB
    Note over UE: Cell Search / Initial Synchronization
    gNB-->>UE: MIB / SIB1 broadcast
    UE->>gNB: Msg1 PRACH
    gNB-->>UE: Msg2 RAR (Temporary C-RNTI, Timing Advance)
    UE->>gNB: Msg3 RRCSetupRequest
    gNB-->>UE: Msg4 RRCSetup + Contention Resolution
    UE->>gNB: RRCSetupComplete
    Note over UE: State = RRC_CONNECTED
```

Place your Lab 6 chart next to this one and complete the table below. For every row, state what each lab shows, mark whether the two are the same or different, and name the evidence in your own Lab 6 data that supports your answer.

| Item | Lab 5 (terrestrial) | Lab 6 (NTN LEO) | Same or different | Your Lab 6 evidence |
|---|---|---|---|---|
| **Message sequence and message names** | MIB/SIB1 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup → RRCSetupComplete | MIB/SIB1/SIB19 → Msg1 PRACH → Msg2 RAR → Msg3 RRCSetupRequest → Msg4 RRCSetup → RRCSetupComplete (adds SIB19 broadcast before RACH) | **Different** (SIB19 added; core 4-step RA/RRC handshake is the same) | PCAP Frames `11` (MIB), `12` (SIB1), `18` (SIB19), `10803` (Msg1), `10805` (Msg2), `10811` (Msg3), `10812` (Msg4); UE log line `2829` (`RRCSetupComplete`) |
| **System information the UE must read** | MIB and SIB1 only | MIB, SIB1, and SIB19 (`ntn-Config-r17`) | **Different** | PCAP Frames `11` (MIB), `12` (SIB1), `18` (SIB19); UE log lines `104` (`SIB1 decoded`) and `109` (`Found SIB19`) |
| **Timing relationship between Msg2 and Msg3** | Standard terrestrial $k_2$ + $\Delta$ slot offset (no cell-specific NTN scheduling offset) | Shifted by the NTN cell-specific scheduling offset (`cellSpecificKoffset-r17 = 40` slots) to absorb the LEO satellite RTT | **Different** | PCAP Frame `18` (`cellSpecificKoffset-r17: 40`), Frame `10805` (RAR at `53.2726 s`), Frame `10811` (Msg3 at `53.3023 s`, ~30 ms later) |
| **Number of Msg1 transmissions** | Single or few PRACH attempts before RAR | Multiple PRACH transmissions (`548` PHY attempts across the run) before successful RA completion | **Different** | `Lab6-NTN-ue.log` (`548` `[PHY] PRACH` lines, e.g., lines `115` to `2817`) |
| **Source of the timing advance** | Closed-loop TA command sent by the gNB in Msg2 RAR | Two-part TA: UE open-loop pre-compensation from SIB19 (`ta-Common-r17` + `ta-CommonDrift-r17` + ephemeris) plus residual closed-loop TA (`TA=13`) in Msg2 RAR | **Different** | PCAP Frame `18` (`ta-Common-r17: 4627000`, `ta-CommonDrift-r17: -230000`, `positionVelocity-r17`) and Frame `10805` (`TA=13`) |
| **Final RRC state** | `NR_RRC_CONNECTED` | `NR_RRC_CONNECTED` | **Same** | `Lab6-NTN-ue.log` line `2827` (`State = NR_RRC_CONNECTED`) |  

Scoring: six rows completed and correct, 6 points; evidence named for every row, 4 points.

### Step 3: Separate protocol differences from parameter differences — 5 points

Answer briefly below your table:

**1. Which rows of your table are differences in the RRC/MAC procedure itself, and which are only differences in parameters, timing, or the radio channel? Justify each answer in one sentence.**
- **Protocol/procedure differences (Message sequence and message names, System information the UE must read, Source of the timing advance):** NTN introduces a new broadcast RRC message (`SIB19`) and splits Timing Advance into autonomous UE open-loop pre-compensation using satellite ephemeris/common-TA plus residual gNB closed-loop TA, rather than relying solely on gNB RAR TA.
- **Parameter, timing, or channel differences (Timing relationship between Msg2 and Msg3, Number of Msg1 transmissions):** The core 4-step RACH and RRC state machine remain unchanged, while `cellSpecificKoffset-r17` simply offsets scheduling windows to absorb the ~40 ms LEO round-trip delay and repeated Msg1 transmissions result from high propagation delay and Doppler shift (`57.34 kHz`).

**2. Both labs end at `RRC_CONNECTED`. Does the state mean the same thing in both? State what it proves and what it does not prove in each case.**
Yes, `RRC_CONNECTED` has the exact same meaning in both terrestrial NR and NTN: it proves that the UE has completed Random Access, established an active RRC context with a valid C-RNTI, and configured SRB1 for dedicated signaling over the radio interface, while it does **not** prove that higher-layer 5GC NAS Registration, authentication, or PDU Session establishment have completed.

Scoring: correct separation with justification, 3 points; correct explanation of `RRC_CONNECTED`, 2 points.

## 11. Total

| Task | Points |
|---|---:|
| Task 1: LEO channel and initial synchronization | 15 |
| Task 2: NR and NTN system information | 20 |
| Task 3: Random Access | 20 |
| Task 4: RRC Connection Setup | 20 |
| Task 5: Complete procedure and comparison with terrestrial NR | 25 |
| **Total** | **100** |
