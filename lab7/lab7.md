# Lab 7: O-RAN Near-RT RIC and xApp

## 1. Lab Objectives

In the earlier 5G labs you connected a UE, a gNB, and the 5G Core. This lab adds
the O-RAN control plane and then uses it to observe live radio measurements.

The procedure is:

```text
E2 Setup          gNB is discovered by the Near-RT RIC
→ E42 Setup       xApp connects to the RIC and discovers the gNB
→ KPM Subscription  xApp asks for periodic measurements
→ KPM Indication    measurement reports arrive at the xApp
→ Idle / DL / UL    measured values follow the traffic direction
```

This lab ends when you have compared KPM values across three traffic
conditions. It does **not** cover RAN control: no xApp in this lab changes the
scheduler or any resource allocation. Task 5 asks you to prove that from your
own evidence.

After this lab you should be able to:

1. Distinguish the E2 and E42 interfaces, and name which component sits at each end.
2. Prove from both sides that E2 Setup completed.
3. Trace one identity value from the gNB configuration to the RIC and to the xApp.
4. Distinguish an advertised capability, a received measurement, and a control action.

## 2. Files Produced in This Lab

All four logs come from the same session.

| File | Purpose |
|---|---|
| `lab7-artifacts/ric.log` | Near-RT RIC: E2 Setup reception, accepted RAN Functions. |
| `lab7-artifacts/gnb.log` | gNB: E2 Agent initialization, E2 Setup transmission and response. |
| `lab7-artifacts/xapp-hw.log` | Hello World xApp: E42 Setup and E2 node discovery. |
| `lab7-artifacts/xapp-kpm.log` | KPM xApp: subscription and measurement reports. |

## 3. Prerequisites

This lab follows the default procedures documented by OAI and FlexRIC, so each
tool runs from its own directory: the OAI gNB and UE from
`cmake_targets/ran_build/build`, and the FlexRIC RIC and xApps from
`openair2/E2AP/flexric`.

**Every code block starts with `cd ~/openairinterface5g` and walks to the
directory it needs.** Copy each block whole and it will work; do not paste
just one line of it.

Logs always go to `lab7-artifacts/` in the OAI root. Because both working
directories are three levels below the root, the log paths inside the blocks
are all `../../../lab7-artifacts/`.

### 3.1 Environment requirements

The commands in this lab are the standard ones from the OAI and FlexRIC
documentation, but they have specific environment requirements. They do not run
on any Linux distribution as-is.

| Item | Requirement | How to check |
|---|---|---|
| Distribution | On OAI's supported list (below) | `cat /etc/os-release` |
| gcc (for building FlexRIC) | **10, 12 or 13; must not be 11** | `gcc --version` |
| CMake | 3.16 or newer | `cmake --version` |
| sudo | Required (package install, FlexRIC install, running gNB/UE) | `sudo -v` |
| Docker and Docker Compose | Required (the Core, and Task 4's iperf3 endpoint) | `docker ps` |

### 3.2 environment setup

These steps are required once per machine. If someone has already prepared your
environment, confirm each one rather than running it blindly.

FlexRIC is a git submodule and is **not** present in a fresh clone:

```bash
cd ~/openairinterface5g
git submodule update --init --recursive
ls openair2/E2AP/flexric | head
```

The last command must list source files. An empty directory means the submodule
was not initialized and nothing later in this lab will build.

Build OAI with the E2 Agent enabled. `-I` installs system packages and is
only needed the first time; omit it on later rebuilds:

```bash
cd ~/openairinterface5g/cmake_targets
./build_oai -I -w SIMU --gNB --nrUE --build-e2
```

Confirm the E2 Agent was actually compiled in:

```bash
cd ~/openairinterface5g
grep '^E2_AGENT' cmake_targets/ran_build/build/CMakeCache.txt
```

You must see `E2_AGENT:STRING=ON`.

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake -S . -B build
cmake --build build -j"$(nproc)"
sudo cmake --install build
```

### 3.3 Confirm the gNB configuration

This lab uses:

```text
ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Confirm that it contains an `e2_agent` section. A stock OAI checkout does
**not** have one, so this block may need to be added:

```bash
cd ~/openairinterface5g
grep -n -A 4 'e2_agent' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

The expected content is:

```conf
e2_agent = {
  near_ric_ip_addr = "127.0.0.1";
  sm_dir = "/usr/local/lib/flexric/";
};
```

Do not use `gnb.sa.band78.106prb.rfsim.flexric.conf`. Its Core-network settings
and its RIC address do not match this teaching environment.

### 3.4 Confirm the UE identity matches the Core

Tasks 3 to 5 need a UE with a PDU session, so the UE credentials must match a
subscriber provisioned in your Core database. Check `ue.conf`:

```bash
cd ~/openairinterface5g
grep -n -A 5 'uicc0' targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf
```

The IMSI, key, and OPc must match the subscriber your Core was provisioned
with. If they do not, the UE will reach `RRC_CONNECTED` but will never obtain
`oaitun_ue1`, and no UE-level KPM report will contain useful values.

## 4. Start the System and Collect Data

### 4.1 Create the output directory

```bash
cd ~/openairinterface5g
mkdir -p lab7-artifacts
```

Writing logs here, rather than to `/tmp`, avoids a common mistake: both the
gNB and the UE run under `sudo`, so the log files they create are owned by
root. If you later write to the same path without `sudo` (for example,
re-running a command and forgetting to add it), the write will fail with a
permission error.

Start the components in this order. Each terminal stays running.

```text
Core (already running) → Terminal A: RIC → Terminal B: gNB
→ Terminal C: UE → Terminal D: xApps → Terminal E: iperf3
```

### 4.2 Terminal A: Near-RT RIC

From the `openair2/E2AP/flexric` directory:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
stdbuf -oL -eL ./build/examples/ric/nearRT-RIC \
  2>&1 | tee ../../../lab7-artifacts/ric.log
```

### 4.3 Terminal B: gNB with E2 Agent

Open a new terminal, go to `cmake_targets/ran_build/build`, then run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E env RFSIMULATOR=server stdbuf -oL -eL ./nr-softmodem \
  -O ../../../ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf \
  --rfsim \
  --gNBs.plmn_list.mcc 208 \
  --gNBs.plmn_list.mnc 95 \
  --gNBs.tracking_area_code 40960 \
  --gNBs.amf_ip_address.ipv4 192.168.70.132 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NG_AMF 192.168.70.129 \
  --gNBs.NETWORK_INTERFACES.GNB_IPV4_ADDRESS_FOR_NGU 192.168.70.129 \
  2>&1 | tee ../../../lab7-artifacts/gnb.log
```

The PLMN, TAC and AMF address in the configuration file are OAI's own CI values
and do not match this course's core, so they are overridden on the command line.
Match these to your own core rather than copying them:

| Parameter | Value in the file | This course's core |
|---|---|---|
| MCC / MNC | 208 / 99 | 208 / 95 |
| TAC | 1 | 40960 |
| AMF address | 192.168.71.132 | 192.168.70.132 |
| gNB's own address | 192.168.71.140 | 192.168.70.129 |

Do not override `gNB_ID = 0xe00`; Task 1 uses it.

> The numbers in the "This course's core" column above are only valid for this
> particular course's Core. If you are running this lab against your own Core,
> or the Core has been rebuilt since the last session, re-check the AMF
> address and the gNB's own address yourself (usually found in the Core's
> configuration, or with `docker inspect`). Do not copy the numbers in this
> guide.

Wait until the gNB reports that the E2 Setup Response was received before
continuing.

> If you restart the RIC at any point, restart the gNB afterwards. The gNB
> sends its E2 Setup Request only at startup, so a new RIC process will not
> know about an already-running gNB.

### 4.4 Terminal C: NR UE

The gNB computes the UE's center frequency from its configuration file at
startup and prints it to its own log. **Check this line first — do not copy
any number that has appeared anywhere in this guide.** The value comes from
the configuration file's `absoluteFrequencySSB`, and it will be different if
you use a different configuration file or a different PRB/band setting:

```bash
cd ~/openairinterface5g
grep 'Command line parameters for OAI UE' lab7-artifacts/gnb.log
```

You should see a line like this:

```text
[GNB_APP] Command line parameters for OAI UE: -C 3319680000 -r 106 --numerology 1 --band 78 --ssb 516
```

Copy the number after `-C` and use it in place of `<FROM_GNB_LOG>` below, then
open a new terminal, go to `cmake_targets/ran_build/build`, and run:

```bash
cd ~/openairinterface5g/cmake_targets/ran_build/build
sudo -E RFSIMULATOR=127.0.0.1 stdbuf -oL -eL ./nr-uesoftmodem \
  -O ../../../targets/PROJECTS/GENERIC-NR-5GC/CONF/ue.conf \
  --rfsim -r 106 --numerology 1 --band 78 -C <FROM_GNB_LOG> \
  2>&1 | tee ../../../lab7-artifacts/ue.log
```

### 4.5 Confirm the UE has a PDU session

In Terminal E:

```bash
ip -br addr show oaitun_ue1
```

Record the UE IP address. Without this interface, Task 4 cannot be completed.

## 5. Submission Format

For every item, submit the screenshot **and** a short explanation.

## 6. Task 1: E2 Setup and gNB Identity — 25 points

### Step 1: Read the configured identity — 8 points

```bash
cd ~/openairinterface5g
grep -nE 'gNB_ID|mcc =|mnc =|near_ric_ip_addr|sm_dir' ci-scripts/conf_files/gnb.sa.band78.106prb.rfsim.conf
```

Complete the table:

```text
gNB_ID (hexadecimal) = 0xe00
MCC = 208 (file) / 001 (CLI)    MNC = 99 (file) / 01 (CLI)
Near-RT RIC IP = 127.0.0.1
SM library path = /usr/local/lib/flexric/
```

The gNB ID is hexadecimal, but the RIC and xApp print it in decimal. Convert it
and include the command and its output in your report:

```bash
printf '%d\n' 0xe00
3584
```

```text
gNB_ID in decimal = 3584
```

Briefly answer: how do a hexadecimal gNB ID and a decimal RIC Node ID identify
the same gNB?

Both values represent the exact same underlying integer identifier ($14 \times 16^2 = 3584$) for the gNB's Global E2 Node ID: the OAI configuration file expresses `gNB_ID` in hexadecimal (`0xe00`), whereas the E2 Agent and FlexRIC Near-RT RIC format and log that same integer in base-10 (`nb_id = 3584` / `Node ID 3584`).

Scoring: completed table, 3 points; conversion command and output, 2 points;
explanation, 3 points.

### Step 2: gNB-side evidence — 8 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2 NODE|E2 AGENT|E2.?SETUP' lab7-artifacts/gnb.log
```

Find and record:

```text
E2 Agent initialization: RIC address and port = 127.0.0.1, PORT = 36421
Line showing E2 SETUP-REQUEST tx = line 136
Line showing E2 SETUP RESPONSE rx = line 137
```

Submit one screenshot showing both the `tx` and the `rx` line. Briefly answer:
from the gNB's point of view, what do `tx` and `rx` mean here?

![task12](screenshots/task12.png)

From the gNB's point of view, `tx` (`line 136`) means the gNB's E2 Agent transmitted an outgoing `E2 SETUP-REQUEST` message to the Near-RT RIC to register itself and advertise its supported RAN Functions, while `rx` (`line 137`) means the gNB received the incoming `E2 SETUP RESPONSE` from the RIC confirming that the E2 interface association is established.

Scoring: screenshot, 3 points; three fields, 2 points; explanation, 3 points.

### Step 3: RIC-side evidence and why both sides are needed — 9 points

```bash
cd ~/openairinterface5g
grep -naEi 'E2[ _-]SETUP[ _-]REQUEST|Accepting RAN function' lab7-artifacts/ric.log
```

Record:

```text
RIC E2 SETUP-REQUEST rx = line 16
PLMN reported by the RIC = 1. 1
Node ID reported by the RIC = 3584
RAN type reported by the RIC = ngran_gNB
One accepted RAN Function = RAN function ID 2 with def = ORAN-E2SM-KPM
```

Complete this table:

| E2 Setup event | Which log proves it | What it establishes |
|---|---|---|
| gNB transmits E2 Setup Request | `lab7-artifacts/gnb.log` (`line 136`: `[E2-AGENT]: E2 SETUP-REQUEST tx`) | The gNB's E2 Agent initialized and sent its E2 Setup Request with its Global E2 Node ID and Service Model plugins toward the RIC. |
| RIC receives E2 Setup Request | `lab7-artifacts/ric.log` (`line 16`: `[E2AP]: E2 SETUP-REQUEST rx from PLMN 1. 1 Node ID 3584 RAN type ngran_gNB`) | The Near-RT RIC received and decoded the gNB's request, identifying its PLMN (`001/01`), Node ID (`3584`), and node type (`ngran_gNB`). |
| RIC accepts advertised RAN Function(s) | `lab7-artifacts/ric.log` (`lines 17–24`, e.g., `line 17`: `[NEAR-RIC]: Accepting RAN function ID 2 with def = ORAN-E2SM-KPM`) | The RIC validated and accepted the Service Models (such as KPM and RC) advertised by the gNB for subsequent xApp subscriptions. |
| gNB receives E2 Setup Response | `lab7-artifacts/gnb.log` (`line 137`: `[E2-AGENT]: E2 SETUP RESPONSE rx`) | The E2AP handshake completed end-to-end and the gNB knows its registration and RAN Functions were accepted by the RIC. |

![task13](screenshots/task13.png)

Briefly answer:

1. Does the Node ID in the RIC log match the decimal value you computed in
   Step 1? What does that match prove?
   Yes, `Node ID 3584` in the RIC log (`line 16`) matches the decimal value `3584` computed from `0xe00` in Step 1. This match proves end-to-end identity propagation across the E2 interface: the exact gNB configured with `gNB_ID = 0xe00` is the node discovered and registered by the Near-RT RIC.
2. Why is the gNB-side `tx` line alone not sufficient to prove that E2 Setup
   completed?
   The gNB-side `tx` line alone only proves that the gNB sent the initial request message onto the network; it does not prove that the RIC was reachable, accepted the gNB's PLMN and RAN Functions, or returned an `E2 SETUP RESPONSE` rather than failing or dropping the request.

Scoring: screenshot, 2 points; five fields, 2 points; completed table, 2 points; two explanations, 3 points.

## 7. Task 2: E42 Setup and E2 Node Discovery — 15 points

Open Terminal D, go to `openair2/E2AP/flexric`, then build and run the Hello
World xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_hw -j"$(nproc)"

./build/examples/xApp/c/helloworld/xapp_hw \
  2>&1 | tee ../../../lab7-artifacts/xapp-hw.log
```

Submit **one** screenshot of the xApp output containing all four items below.
Highlight each one.

![task21](screenshots/task21.png)

| Required item in the screenshot | Points |
|---|---:|
| E42 Setup Request transmission and E42 Setup Response reception | 4 |
| The line reporting the number of connected E2 nodes | 3 |
| The `E2 node 0 info` line, including PLMN and RAN type | 3 |
| The line listing supported RAN Function IDs | 2 |

Record:

```text
Connected E2 nodes = 1
nb_id reported by the xApp = 3584
Supported RAN Function IDs = 2, 3, 142, 143, 144, 145, 146, 148
```

Briefly answer below the screenshot:

1. Does the xApp `nb_id` match the RIC Node ID from Task 1? Which three places
   does this one configured value now appear in?
   Yes, `nb_id 3584` reported by the xApp matches `Node ID 3584` reported by the Near-RT RIC in Task 1. This single configured gNB identifier now appears in three places: (1) the gNB configuration file (`gNB_ID = 0xe00` in `gnb.sa.band78.106prb.rfsim.conf`, and `nb_id = 3584` in `gnb.log`), (2) the Near-RT RIC log (`Node ID 3584` in `ric.log`), and (3) the xApp output (`nb_id 3584` in `xapp-hw.log`).
2. The xApp connects to the RIC, not to the gNB. Why? Name the interface at
   each end.
   In the O-RAN architecture, the Near-RT RIC acts as a central mediation and abstraction layer that manages E2 nodes, aggregates RAN topology/state, and routes control and telemetry messages so xApps do not need direct point-to-point connections to individual gNBs. The xApp connects to the Near-RT RIC over the **E42 interface** (FlexRIC's northbound xApp-to-RIC interface, `PORT = 36422`), while the Near-RT RIC connects southbound to the gNB's E2 Agent over the **E2 interface** (`PORT = 36421`).

Scoring: screenshot with four items, 12 points; two explanations, 3 points.

## 8. Run One KPM Measurement Session (data collection, not graded)

Task 3 and Task 4 both analyse the **same log**, produced by the single run in
this section. Collect the data first, then answer the questions.

### 8.1 Build the KPM monitoring xApp

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric
cmake --build build --target xapp_kpm_moni -j"$(nproc)"
```

### 8.2 Prepare the traffic generator

In Terminal E, start the iperf3 server inside the external DN container and find
its current address:

```bash
docker exec -d oai-ext-dn iperf3 -s
docker exec oai-ext-dn ss -lntp | grep 5201

EXT_DN_IP=$(docker inspect -f \
  '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}' oai-ext-dn)
echo "$EXT_DN_IP"
```

`LISTEN` on port `5201` means the server is ready. Do not assume a fixed
address: the container may receive a different IP after a Core restart. Use the
value `echo` printed in every command below.

Then store the UE address in a variable as well. The UE must already be
running with an `oaitun_ue1` interface, from Sections 4.4 and 4.5:

```bash
UE_IP=$(ip -br addr show oaitun_ue1 | awk '{print $3}' | cut -d/ -f1)
echo "$UE_IP"
```

```text
External DN IP = 192.168.70.135
UE IP = 10.0.0.2
```

> **Both variables exist only in the terminal that set them.** The `iperf3`
> commands in Section 8.3 must run in that **same terminal** (Terminal E). If
> you switch terminals, or see `Unable to connect to server`, check with
> `echo "$UE_IP" "$EXT_DN_IP"` and re-run the two commands above if needed.

### 8.3 Run the 100-second measurement

In Terminal D, start the KPM xApp:

```bash
cd ~/openairinterface5g/openair2/E2AP/flexric

XAPP_DURATION=100 stdbuf -oL -eL \
  ./build/examples/xApp/c/monitor/xapp_kpm_moni \
  2>&1 | tee ../../../lab7-artifacts/xapp-kpm.log
```

Then follow this timeline in Terminal E:

| Time after the xApp starts | Action | Sample |
|---|---|---|
| 0 – 15 s | Do nothing | **Idle** |
| about 15 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -R -t 30` | **DL** |
| when it finishes | wait a few seconds | — |
| about 55 s | `iperf3 -B $UE_IP -c $EXT_DN_IP -t 30` | **UL** |
| until 100 s | let the xApp finish | — |

`-R` is reverse mode: the external DN sends data to the UE, which is
**downlink**. Without `-R`, the UE sends to the external DN, which is
**uplink**.

**Save both iperf3 summaries**; Task 4 needs them.

### 8.4 Searching the log afterwards

```bash
cd ~/openairinterface5g
grep -n 'SUBSCRIPTION' lab7-artifacts/xapp-kpm.log
grep -n -A 10 'UE ID type' lab7-artifacts/xapp-kpm.log | less
```

> Run this section once. If something goes wrong and you need to repeat it,
> **redo 8.2 and 8.3 together**, not just the xApp, or the three conditions
> will not line up in time. Rename the old
> `lab7-artifacts/xapp-kpm.log` first so the two runs do not mix.

## 9. Task 3: KPM Subscription and Indication — 20 points

This task analyses `lab7-artifacts/xapp-kpm.log`, produced in Section 8.

### Step 1: Subscription evidence — 10 points

Find lines equivalent to:

```text
[xApp]: E42 RIC SUBSCRIPTION REQUEST tx RAN_FUNC_ID 2 ...
[xApp]: SUBSCRIPTION RESPONSE rx
```

Record:

```text
RAN_FUNC_ID used = 2
Which Service Model is that ID? = ORAN-E2SM-KPM
```

Submit one screenshot containing both lines. Seeing more than one
request/response pair is normal: the example xApp subscribes to more than one
report style.

![task31](screenshots/task31.png)

Briefly answer: in Task 1 the RIC accepted this RAN Function during E2 Setup.
What does the subscription here add that E2 Setup did not already prove?

E2 Setup only proved static capability negotiation: that the gNB supports `ORAN-E2SM-KPM` (RAN Function ID `2`) and that the Near-RT RIC registered it. The E42/E2 Subscription procedure dynamically activates an actual telemetry stream by specifying *what* KPIs to collect, *at what granularity* (e.g., UE-level), and *on what reporting trigger/period* (1000 ms), with the gNB's E2 Agent acknowledging (`SUBSCRIPTION RESPONSE rx`) that it has configured and started that measurement job.

Scoring: screenshot, 4 points; two fields, 2 points; explanation, 4 points.

### Step 2: KPM Indication evidence — 10 points

Find one **UE-level** report containing:

```text
KPM ind_msg ...
UE ID type = ...
DRB.UEThpDl = ...
DRB.UEThpUl = ...
```

The xApp also prints long reports beginning with `CARR.PDSCHMCSDist[...]`.
Those are cell-level MCS-distribution reports. They are valid KPM data, but do
not use them for this lab.

Submit one screenshot showing `KPM ind_msg` and at least two KPI values.

![task32](screenshots/task32.png)

Briefly answer:

1. What does the arrival of a KPM Indication prove that a Subscription
   Response alone does not?
   A Subscription Response only confirms that the gNB accepted the subscription request in its control plane; the arrival of a `KPM ind_msg` proves that the end-to-end telemetry data plane is actively running, that the gNB's MAC/RLC/PDCP layers are sampling live RAN counters every reporting period, and that the E2 Agent is successfully encoding and streaming those E2SM-KPM Indication messages through the Near-RT RIC to the xApp.
2. Which two KPI values did you pick, and what does each measure?
   Using **Report 25** (`KPM ind_msg latency = 1796779827444178 [μs]`, `UE ID type = gNB, amf_ue_ngap_id = 3, ran_ue_id = 1`):
   - **`DRB.UEThpDl = 31099.16 [kbps]`**: Measures the average Downlink Data Radio Bearer (DRB) throughput delivered to this specific UE over the 1-second reporting interval (approx. 31.1 Mbps).
   - **`RRU.PrbTotDl = 30 [%]`**: Measures the percentage of total available Downlink Physical Resource Blocks (PRBs) on the cell utilized to serve traffic during that reporting interval.

Scoring: screenshot, 4 points; two explanations, 6 points.

## 10. Task 4: Idle, DL and UL Comparison — 25 points

All three samples come from the **one** xApp run in Section 8, so the
subscription and the reporting period are identical across them.

### Step 1: The three-condition table — 10 points

Select one representative UE-level report per condition and complete:

| Condition | `DRB.UEThpDl` | `DRB.UEThpUl` | `RRU.PrbTotDl` | `RRU.PrbTotUl` | Report number |
|---|---:|---:|---:|---:|---:|
| Idle | `0.00 [kbps]` | `0.00 [kbps]` | `0 [%]` | `0 [%]` | `5` |
| DL (`-R`) | `31099.16 [kbps]` | `266.09 [kbps]` | `30 [%]` | `7 [%]` | `25` |
| UL (no `-R`) | `278.64 [kbps]` | `27079.61 [kbps]` | `1 [%]` | `98 [%]` | `74` |

Scoring: completed table with three conditions, 7 points; report numbers
identified, 3 points.

### Step 2: Downlink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the DL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is downlink.

![task32](screenshots/task32.png)  

![task42](screenshots/task42.png)


In **Report 25** (and the matching `iperf3 -R` summary showing `31.5 Mbits/sec` sender / `30.9 Mbits/sec` receiver), the direction is clearly downlink because **`DRB.UEThpDl` jumps to `31099.16 [kbps]`** (~31.1 Mbps) and **`DRB.PdcpSduVolumeDL` reaches `31 [Mb]`**, whereas `DRB.UEThpUl` remains minimal at `266.09 [kbps]` (with `DRB.PdcpSduVolumeUL = 0 [Mb]`). Correspondingly, Downlink PRB utilization rises to `RRU.PrbTotDl = 30 [%]` compared to only `RRU.PrbTotUl = 7 [%]` used for uplink TCP ACKs and control feedback.

### Step 3: Uplink evidence — 6 points

Submit one screenshot of a UE-level KPM report taken during the UL run, plus
the matching iperf3 summary. Briefly explain which values show that the
direction is uplink.

![task431](screenshots/task431.png)  

![task432](screenshots/task432.png)

In **Report 74** (and the matching `iperf3` summary showing `26.1 Mbits/sec` sender / `24.4 Mbits/sec` receiver), the direction is clearly uplink because **`DRB.UEThpUl` surges to `27079.61 [kbps]`** (~27.1 Mbps) and **`DRB.PdcpSduVolumeUL` reaches `26 [Mb]`**, while `DRB.UEThpDl` drops back to `278.64 [kbps]` (`DRB.PdcpSduVolumeDL = 0 [Mb]`). At the radio resource layer, Uplink PRB utilization saturates at **`RRU.PrbTotUl = 98 [%]`**, while Downlink PRB usage drops to `RRU.PrbTotDl = 1 [%]` (carrying only downlink TCP ACKs and scheduling grants).

### Step 4: Comparison — 3 points

Compare the three rows. State which KPI changed most clearly in each direction.

Two results are expected and are not errors:

- Values in the opposite direction are not zero. TCP acknowledgements, HARQ
  feedback and control signalling all use the other direction.
- UL throughput is lower than DL. This gNB uses a TDD configuration with more
  downlink than uplink resources.

Do not expect the KPM throughput and the iperf3 throughput to be numerically
equal. They are measured at different layers over different time windows.

- **Idle vs. Active traffic:** In the Idle state (Report `5`), all throughput and PRB utilization metrics sit at `0.00 [kbps]` and `0 [%]` because no user-plane data is scheduled.
- **Downlink (`-R`, Report `25`):** The KPI that changed most dramatically is **`DRB.UEThpDl`** (rising from `0.00` to `31099.16 [kbps]`), accompanied by **`RRU.PrbTotDl`** increasing from `0 [%]` to `30 [%]`, while `DRB.UEThpUl` (`266.09 [kbps]`) and `RRU.PrbTotUl` (`7 [%]`) show only minor reverse-direction activity for TCP ACKs and HARQ/CSI feedback.
- **Uplink (no `-R`, Report `74`):** The KPIs that changed most dramatically are **`DRB.UEThpUl`** (rising from `0.00` to `27079.61 [kbps]`) and **`RRU.PrbTotUl`** (jumping from `0 [%]` to `98 [%]`). Notably, although UL throughput (`27.08 Mbps`) is lower than DL throughput (`31.10 Mbps`) due to the TDD frame structure having fewer UL slots than DL slots, UL consumes nearly all available uplink radio resources (`98 [%]` vs. `30 [%]` PRBs in DL) to sustain that rate.

## 11. Task 5: Assemble the Procedure and Find Its Boundary — 15 points

### Step 1: Draw the full MSC — 7 points

```mermaid
sequenceDiagram
    participant xApp as KPM xApp
    participant RIC as Near-RT RIC
    participant gNB as gNB (E2 Agent)

    gNB->>RIC: 1. E2 Setup Request (gnb.log line 136 / ric.log line 16)
    RIC->>gNB: 2. E2 Setup Response (gnb.log line 137)
    xApp->>RIC: 3. E42 Setup Request (xapp-kpm.log line 22)
    RIC->>xApp: 4. E42 Setup Response (xapp-kpm.log line 23)
    xApp->>RIC: 5a. E42 RIC Subscription Request - RAN_FUNC_ID 2 (xapp-kpm.log line 26)
    RIC->>gNB: 5b. E2 RIC Subscription Request - RAN_FUNC_ID 2
    gNB->>RIC: 6a. E2 RIC Subscription Response
    RIC->>xApp: 6b. E42 Subscription Response (xapp-kpm.log line 27)
    loop Periodic Reporting (every 1000 ms, 100 indications)
        gNB->>RIC: 7a. E2 RIC Indication - KPM Report
        RIC->>xApp: 7b. E42 RIC Indication - KPM Report (xapp-kpm.log lines 30-39, ..., 1120-1129)
    end
    Note over xApp,gNB: [Absent in this run] xApp -->> RIC -->> gNB: RIC Control Request / RIC Control Acknowledge (no closed-loop control)
```

Scoring: correct order, 3 points; correct directions and endpoints, 2 points;
evidence labelled on every message, 2 points.

### Step 2: Separate capability, data and control — 5 points

| Claim | True in this lab? | Your evidence |
|---|---|---|
| The gNB supports the KPM Service Model | **Yes** | `lab7-artifacts/gnb.log` (`line 104`: `[E2 AGENT]: Opening plugin from path = /usr/local/lib/flexric/libkpm_sm.so`) and `lab7-artifacts/ric.log` (`line 17`: `[NEAR-RIC]: Accepting RAN function ID 2 with def = ORAN-E2SM-KPM`) |
| The RIC knows this gNB exists | **Yes** | `lab7-artifacts/ric.log` (`line 16`: `[E2AP]: E2 SETUP-REQUEST rx from PLMN   1. 1 Node ID 3584 RAN type ngran_gNB`) |
| An xApp receives KPM measurements from this gNB | **Yes** | `lab7-artifacts/xapp-kpm.log` (`line 30`: `1 KPM ind_msg latency = 1796779803436923 [μs]` followed by UE-level KPIs `lines 31–39`, e.g., `DRB.UEThpDl = 0.05 [kbps]`, `DRB.UEThpUl = 0.86 [kbps]`, repeated 100 times through `line 1120`) |
| An xApp changed the gNB scheduler | **No** | `lab7-artifacts/xapp-kpm.log` (`lines 22–28` and `lines 1130–1132`) shows only `E42 SETUP-REQUEST`, `E42 RIC SUBSCRIPTION REQUEST` (`RAN_FUNC_ID 2`), periodic `KPM ind_msg` reports, and `E42 RIC_SUBSCRIPTION_DELETE_REQUEST`; there are zero `RIC CONTROL REQUEST` (`E2SM-RC`) messages in `xapp-kpm.log`, `ric.log`, or `gnb.log`. |

### Step 3: The message that never appeared — 3 points

On your MSC from Step 1, mark the position where a **RIC Control Request**
would appear if an xApp were controlling the gNB. Use a dashed arrow or a note
to show that it did not occur in your run.

Briefly answer: which log line proves that KPM data reached the xApp, and which
**absent** event proves that no RAN control took place? Explain why the absence
of that event is legitimate evidence in this lab.

- **Log line proving KPM data reached the xApp:** `lab7-artifacts/xapp-kpm.log` `line 30` (`1 KPM ind_msg latency = 1796779803436923 [μs]`, followed by the decoded UE-level KPIs in `lines 31–39` such as `DRB.UEThpDl` and `DRB.UEThpUl`) directly proves that telemetry measurements generated by the gNB traversed the RIC and were received and parsed by `xapp_kpm_moni`.
- **Absent event proving no RAN control took place:** The complete absence of any **`RIC Control Request`** (and corresponding `RIC Control Acknowledge`, typically targeting `RAN_FUNC_ID 3` / `ORAN-E2SM-RC`) across `xapp-kpm.log`, `ric.log`, and `gnb.log`.
- **Why this absence is legitimate evidence:** In O-RAN's E2AP protocol, a Near-RT RIC xApp cannot modify gNB radio scheduling, slicing, or MAC parameters silently—every closed-loop control action must be explicitly signaled over E42/E2 via a `RIC Control Request` message logged by the xApp, RIC, and gNB E2 Agent. Because `xapp_kpm_moni` is strictly a passive monitoring xApp that only subscribes to `ORAN-E2SM-KPM` (`RAN_FUNC_ID 2`) and never transmits a `RIC Control Request`, the absence of that message in the complete session logs proves that the xApp operated exclusively in open-loop observation mode without altering the gNB's behavior.

## 12. Total

| Task | Points |
|---|---:|
| Task 1: E2 Setup and gNB identity | 25 |
| Task 2: E42 Setup and E2 node discovery | 15 |
| Task 3: KPM subscription and indication | 20 |
| Task 4: Idle, DL and UL comparison | 25 |
| Task 5: Full procedure and its boundary | 15 |
| **Total** | **100** |

## 13. Clean Up

Stop the components in reverse order: xApp, UE, gNB, RIC. The Core may stay
running.

## 14. When It Doesn't Work: Problems Caused by Environment Differences

The commands in this lab are the standard ones from OAI and FlexRIC
documentation, and should run as-is in a clean environment. But if your
machine also has other software installed, the following issues are the most
common. Work through them from top to bottom:

1. **gcc version mismatch.** Distributions such as Ubuntu 22.04 ship gcc 11 by
   default, and FlexRIC explicitly rejects gcc-11 (see Section 3.1). Switch
   compiler as described in section 1.1.1 of the FlexRIC README. **After
   switching, you must `rm -rf build` before re-running `cmake`**, or CMake
   will reuse the compiler cached from the previous run and the switch will
   have no effect.

2. **A leftover process is holding a port.** This usually happens when a
   previous gNB or UE was not shut down, and the new one fails to start with
   `Address already in use` (typically UDP `2152`). Check for leftover
   processes before starting:

   ```bash
   pgrep -af 'nr-softmodem|nr-uesoftmodem'
   ```

   If something is still running, stop it with `sudo pkill -f nr-softmodem` /
   `sudo pkill -f nr-uesoftmodem` and try again.

3. **The container IP is different from last time.** Docker assigns
   `oai-ext-dn`'s IP (and other containers') at startup, and it can change
   after the Core restarts or the container is rebuilt. This guide already
   handles that with the `$EXT_DN_IP` and `$UE_IP` variables (see Section 8.2),
   but if you split the commands across terminals, the variables will not
   follow you — re-run `echo` to confirm they are still set.

4. **`sudo` asks for a password.** On most teaching machines `sudo` is not
   passwordless. Be ready to type your password when starting the gNB, the UE,
   or running `cmake --install`. If a command appears to hang with no output,
   check whether it is waiting for a password rather than assuming it is
   frozen.

5. **E2 Setup, E42 Setup, and the KPM subscription all look fine, but
   `ping`/`iperf3` do not work at all.** If your machine also runs other
   software that modifies the Linux routing table, iptables, or nftables rules
   (container networking platforms, VPNs, virtualization environments, and
   similar), downlink packets returning to the host can be routed incorrectly
   instead of being delivered to the local `oaitun_ue1` interface. In this
   case, the control plane (E2/E42/subscription) will look completely normal,
   because none of that traffic uses this path — only the actual user-plane
   data fails. A first check:

   ```bash
   ip route get <the UE's IP address>
   ```

   If the result does not point to `oaitun_ue1`, or you know the host is
   running other network management tools (Kubernetes, container networking,
   a VPN client, etc.), this usually requires a change to the host's routing
   rules — it is not an OAI or FlexRIC problem. Ask your TA or system
   administrator for help; do not modify the system's routing configuration
   yourself.

6. **SELinux/AppArmor blocks a socket or the tun interface.** A few
   distributions enable stricter mandatory access control by default, which
   can prevent the rfsimulator socket from being created, or block creation of
   `oaitun_ue1`. If you see a permission-related `Permission denied` in a log
   even though you are sure you used `sudo`, check `dmesg | grep -i avc` or
   `journalctl -b | grep -i apparmor` for related entries.
