# Integrated Sensing and Communication (ISAC): UE-Assisted Sensing with gNB

An in-depth technical overview of User Equipment (UE)-assisted wireless sensing within Next-Generation (5G-Advanced / 6G) Cellular Networks.

---

## 1. System Architecture & Dual Perspectives

UE-assisted sensing transitions the network from a traditional **monostatic radar architecture** (where the gNB acts as both transmitter and receiver) to a **bistatic or multistatic cooperative architecture**. This framework is evaluated through two distinct technical lenses: Signal Processing and Network Protocols.

```
                  [ Target / Reflector ]
                       ^        \
                      /          \ (Reflected Echo)
    (Direct Path /   /            v
     Dual Waveform) /           +------+
                   /            |  UE  | (Receiver / Processing Node)
                  /             +------+
          +-------+                |
          |  gNB  |================+ (Control, Sync, & Reporting)
          +-------+
```

### 1.1 Signal Processing Perspective
From a signal processing standpoint, the system models the physical environment by analyzing how the dual-function waveform interacts with reflectors before reaching the receiver.

* **Mathematical Model:** The received signal $y(t)$ at the sensing receiver (the UE in downlink sensing) can be formulated as a sum of the direct path, line-of-sight (LoS) signal, and multiple target reflections:
  $$y(t) = h_{LoS} x(t - 	au_{LoS}) e^{j 2 \pi f_{D,LoS} t} + \sum_{i=1}^{N} lpha_i x(t - 	au_i) e^{j 2 \pi f_{D,i} t} + z(t)$$
  Where:
  * $x(t)$ is the transmitted dual-function waveform (e.g., OFDM-based ISAC waveform).
  * $lpha_i$, $	au_i$, and $f_{D,i}$ represent the complex attenuation factor, propagation delay, and Doppler shift associated with the $i$-th target path, respectively.
  * $z(t)$ is the additive white Gaussian noise (AWGN) combined with multi-user communication interference.
* **Parameter Estimation:** The UE or gNB applies algorithms such as **2D-FFT (Fast Fourier Transform)** or **MUSIC (Multiple Signal Classification)** on the extracted Channel State Information (CSI) or specialized reference signals to resolve the Range-Doppler-Angle profile of the target.
* **Waveform Design:** Optimizing the ambiguity function of the waveform is critical to maintaining a low peak-to-sidelobe ratio (PSLR) for target resolution while preventing degradation in data throughput or error vector magnitude (EVM) for communications.

### 1.2 Network Architecture & Protocol Perspective
From a protocol and network management standpoint, the integration requires updates to the 3GPP Next-Generation Radio Access Network (NG-RAN) framework (spanning Release 19/20).

* **Sensing Resource Allocation:** The gNB acts as the central coordinator, dynamically scheduling time-frequency resources. It configures the transmission of **Sensing Reference Signals (SRS)** or repurposes **Positioning Reference Signals (PRS)** via Radio Resource Control (RRC) signaling.
* **Reporting Mechanisms:** To keep signaling overhead low, UEs do not usually transmit raw high-bandwidth digitized IQ samples. Instead, they operate in varying degrees of abstraction:
  * *Low Abstraction:* Reporting processed Channel State Information (CSI) matrices or delay-Doppler maps.
  * *High Abstraction:* Reporting fully extracted target state vectors (e.g., calculated range, velocity vector, and tracking confidence scores).
* **Synchronization & Timing Control:** The network utilizes enhanced **Network Listening** or **SideLink-assisted synchronization mechanisms** to track the relative clock drift between the gNB and the distributed UEs, which is a prerequisite for precise bistatic range estimation.

---

## 2. Quantitative Architecture Comparison

| Metric / Parameter | Monostatic Sensing (gNB Only) | UE-Assisted Multistatic Sensing |
| :--- | :--- | :--- |
| **Sensing Geometry** | Co-located Transmitter & Receiver | Physically Separated Nodes (Bistatic/Multistatic) |
| **Coverage & Blind Spots** | High vulnerability to blockages / Line-of-Sight constraints | High spatial diversity; distributed anchors eliminate shadow zones |
| **Self-Interference Mitigation** | Requires massive TX-to-RX isolation or full-duplex cancellation | Inherently isolated due to physical separation between gNB and UE |
| **Synchronization Overhead** | **Zero** (Nodes share a common local oscillator clock) | **High** (Demands tight sub-nanosecond time/phase synchronization) |
| **Primary Constraints** | High edge-computing and analog hardware complexity | Extreme UE battery consumption, mobility-induced anchor errors |
| **Typical Use Cases** | Large-scale macro area tracking, weather, traffic monitoring | Precision indoor localization, drone tracking, gesture recognition |

---

## 3. Core Technical Challenges & Remediation Strategies

1. **Phase and Time Asynchrony:**
   * *The Problem:* Even tiny fractional offsets between the gNB clock and the UE clock map directly to massive structural distance measurement errors (since light travels roughly 30 cm per nanosecond).
   * *Remediation:* Implementing **Direct Path Phase Compensation**, where the receiver continuously measures the direct line-of-sight path from the transmitter as a reference phase to compute relative bistatic delays.
2. **Anchor Position Uncertainty:**
   * *The Problem:* Mobile UEs acting as sensing receivers change positions constantly. Any ambiguity in the UE’s own location propagates into the calculated absolute coordinates of the device-free target.
   * *Remediation:* Fusing multi-cell cellular positioning metrics with onboard IMU (Inertial Measurement Unit) data at the UE to maintain a continuous, sub-decimeter anchor localization baseline.
3. **Data Association & Target Ghosting:**
   * *The Problem:* When multiple UEs return distinct bistatic target reflections to the gNB, mapping which echo belongs to which physical obstacle is highly ambiguous, resulting in "ghost targets."
   * *Remediation:* Deploying **Advanced Multi-Hypothesis Tracking (MHT)** filters and machine-learning-based clustering at the gNB edge processor to fuse disparate spatial inputs coherently.
4. **Signaling Overhead vs. Sensing Accuracy:**
   * *The Problem:* Streaming complete delay-Doppler metrics from dozens of UEs quickly saturates the uplink communication channels, starving standard data services.
   * *Remediation:* Utilizing **Compressed Sensing (CS)** algorithms and sparse reporting profiles, where UEs only upload deviations or updates that cross specific metric thresholds.


# 6G Network-Based Sensing with UE Assistance: Integrated Signaling & Architecture Design

This document details the architectural, programmatic, and physical layer frameworks required to extend **6G Network-Based (Monostatic/Bistatic) Sensing** by incorporating **User Equipment (UE) Assistance Information**. By transforming standalone gNB radar architectures into distributed, cooperative **Multistatic ISAC Systems**, this design dramatically mitigates line-of-sight blockage, eliminates monostatic self-interference, and optimizes spatial diversity.

---

## 1. High-Level Architectural Flow

The system framework dynamically balances traditional communication throughput with distributed radar functionalities. The lifecycle comprises four distinct operational phases:

```
+------------------+     1. Trigger Request (RRC)     +------------------+
|                  | -------------------------------> |                  |
|                  |     2. Dynamic Schedule (DCI)    |                  |
|  6G gNB Anchor   | -------------------------------> |  Assisting UE    |
|   (TX/RX Node)   |     3. Waveform Reflection       |   (Sensing Node) |
|                  | . . . . . . . (Target) . . . . > |                  |
|                  |     4. Report Delivery (UCI)     |                  |
|                  | <------------------------------- |                  |
+------------------+                                  +------------------+
```

1. **Sensing Configuration & Triggering (L3 RRC):** The gNB assesses environmental gaps, identifies candidate assisting UEs based on location/battery profiles, and pushes sensing measurement configurations.
2. **Dynamic Resource Scheduling (L2 MAC-CE / L1 DCI):** The gNB schedules dedicated Downlink (DL) sensing slots or Uplink (UL) reference signal tracking slots with microsecond-level agility.
3. **Waveform Transmission & Target Interaction (L1 Physical):** The gNB transmits optimized dual-function ISAC waveforms. The signals strike the passive target, scattering echoes toward the assisting UE.
4. **Assistance Feature Extraction & Reporting (L1/L2 Uplink):** The UE captures the reflections, executes local edge-processing (e.g., clutter suppression, time-frequency filtering), and transmits derived assistance parameters back to the gNB.

---

## 2. Layer 3 (L3) RRC Management & Configuration

Layer 3 governs the session lifecycle, admission control, and long-term semi-static resource configuration via the **Radio Resource Control (RRC)** protocol.

### 2.1 RRC Information Element (IE) Extensions
To orchestrate UE-assisted sensing, standard 6G RRC configurations are extended to include the `SensingAssistanceConfig` Information Element. This structure outlines the required measurement quantities, target windows, and reporting thresholds.

```asn
SensingAssistanceConfig-r26 ::= SEQUENCE {
    sensingSessionID             INTEGER (0..255),
    sensingMode                  ENUMERATED {downlink-passive, uplink-active, bistatic-cross},
    targetSearchWindow           SEQUENCE {
        expectedRangeMin         INTEGER (0..1000),  -- in meters
        expectedRangeMax         INTEGER (0..1000),  -- in meters
        expectedDopplerMax       INTEGER (0..500)    -- in m/s
    },
    reportingGranularity         ENUMERATED {raw-csi, compressed-ddm, state-vector},
    reportingTriggerCriteria     CHOICE {
        periodic                 SEQUENCE { periodicity INTEGER (10..640) }, -- in ms
        eventTriggered           SEQUENCE {
            rangeThresholdDelta  INTEGER (1..50),    -- Minimum target movement to trigger
            snrThresholdMin      INTEGER (-20..30)   -- Minimum SNR to qualify valid echo
        }
    },
    clutterMitigationProfile     ENUMERATED {static-subtraction, doppler-gating, null-steering}
}
```

### 2.2 Control Plane Call Flow (Configuration & Setup)
The signaling orchestration below establishes the sensing session, exchanges node capability metrics, and arms the lower layers for active tracking.

```
  UE (Assisting Node)                                      gNB (Sensing Anchor)
       |                                                             |
       | <------------ 1. UE Capability Enquiry (ISAC) ------------- |
       |               (Queries UE radar capabilities)               |
       |                                                             |
       | ------------ 2. UE Capability Information --------------> |
       |               (Reports: Rx antennas, max FFT size,          |
       |                processing latency, power limits)            |
       |                                                             |
       | <---------- 3. RRCReconfiguration (Sensing) ---------------- |
       |               (Delivers SensingAssistanceConfig IE,         |
       |                defines measurement window & report types)   |
       |                                                             |
       | ----------- 4. RRCReconfigurationComplete -----------------> |
       |               (Acknowledges session initialization)         |
       |                                                             |
```

---

## 3. Layer 2 (L2) MAC Control & Scheduling Architecture

Layer 2 bridges long-term LRC configurations with fast L1 slot schedules. It manages fast activation, deactivation, and beam orientation adjustments via **MAC Control Elements (MAC-CE)**.

### 3.1 MAC-CE Frame Formats for Sensing Activation
When the gNB detects a tracking gap or a rapid physical security trigger, it avoids slow RRC cycles and uses a fast MAC-CE to instantly command the UE to open its sensing receiver window.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|A/D| Reserved  |       Sensing Session ID                      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                 Sensing Reference Signal ID                   |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Spatial Relation Info (Rx Beam Index / Panel Activation)      |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
*   **A/D (1 bit):** Activation or Deactivation flag (1 = Activate sensing window, 0 = Stand down).
*   **Sensing Session ID (7 bits):** Maps to the parameters set by the L3 RRC structure.
*   **Sensing Reference Signal ID (8 bits):** Explicitly links the window to a scheduled physical waveform pattern (e.g., customized PRS or advanced SRS patterns).
*   **Spatial Relation Info (16 bits):** Directs the UE's internal phased arrays to form a specific spatial reception beam toward the predicted reflection zone rather than the gNB direct path.

---

## 4. Layer 1 (L1) Physical Signaling & Resource Grid

Layer 1 handles microseconds-level resource allocation, physical waveform adjustments, and the high-speed extraction of echo parameters.

### 4.1 Downlink Control Information (DCI) Format Extension
The gNB orchestrates fast, slot-by-slot coordination using a dedicated **DCI Format (e.g., DCI Format 4_0)** within the Physical Downlink Control Channel (PDCCH). This synchronization prevents the UE from mistaking target echo delays for standard data path multipath delays.

| Field | Bitwidth | Functional Description |
| :--- | :--- | :--- |
| **Sensing Block Indicator** | 1 bit | Toggles the active slot as a dual-purpose ISAC transmission block. |
| **Waveform Mutex Mask** | 2 bits | Defines subcarriers muted for data to provide zero-power interference barriers for echo detection. |
| **Bistatic Delay Offset ($	au_{0}$)**| 6 bits | Provides the direct-path cross-link time-of-flight estimation for strict gNB-UE clock synchronization. |
| **Feedback Resource Assignment** | 5 bits | Designates exact PUCCH slots/codes for fast parameter reporting. |

### 4.2 Uplink Control Information (UCI) Reporting
Once the UE samples the physical echo, it maps the parsed parameters directly into a high-speed **Physical Uplink Control Channel (PUCCH)** frame or piggybacks it onto a scheduled **Physical Uplink Shared Channel (PUSCH)** burst.

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|       Target Delay Metric (Tau_i) - Range Vector              |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|    Target Doppler Metric (f_D,i)      |  Target AoA / AoD    |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|  Amplitude / RCS Estimate ($lpha_i$) | Confidence Metric (Q)|
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```
*   **Target Delay Metric ($	au_i$):** Represents the measured bistatic time-of-flight delta.
*   **Target Doppler Metric ($f_{D,i}$):** Tracks frequency shifts caused by target motion relative to the UE vector.
*   **Target AoA / AoD:** Quantifies the angle of arrival of the echo reflection relative to the UE's local coordinate system.
*   **Confidence Metric (Q):** A 4-bit reliability score based on the processed Signal-to-Noise Ratio (SNR) after clutter cancellation.

---

## 5. Physical Layer Core Signal Processing System

The physical layer uses an adapted **Orthogonal Frequency Division Multiplexing (OFDM)** structure, ensuring that the same radio frame serves communication payloads and active environmental radar functionality simultaneously.

### 5.1 Mathematical System Model
The gNB transmits a continuous string of dual-purpose symbols over $N$ subcarriers and $M$ OFDM symbols. The baseband signal model is represented as:

$$s(t) = \sum_{m=0}^{M-1} \sum_{n=0}^{N-1} d(n,m) e^{j 2 \pi n \Delta f (t - m T_0)} rect\left(rac{t - m T_0}{T_0}
ight)$$

Where:
* $d(n,m)$ is the complex data symbol modulated onto subcarrier $n$ during symbol index $m$.
* $\Delta f$ is the subcarrier spacing.
* $T_0$ is the total symbol duration (including the cyclic prefix).

When this waveform strikes a moving target and scatters toward the assisting UE, the raw signal received at the UE array ($y(t)$) contains both the high-energy Direct Path Line-of-Sight ($H_{	ext{Direct}}$) and the low-energy Target Scattered Reflection ($H_{	ext{Target}}$):

$$y(t) = H_{	ext{Direct}} \cdot s(t - 	au_0) + lpha \cdot s(t - 	au_{	ext{bistatic}}) e^{j 2 \pi f_D t} + z(t)$$

Where:
* $	au_0$ is the direct gNB-to-UE propagation time (known via synchronization loops).
* $lpha$ is the complex path attenuation incorporating the target's **Radar Cross Section (RCS)**.
* $	au_{	ext{bistatic}}$ is the total bistatic time delay ($	ext{Distance}_{	ext{gNB-to-Target}} + 	ext{Distance}_{	ext{Target-to-UE}}$ divided by the speed of light).
* $f_D$ is the induced bistatic Doppler shift.
* $z(t)$ represents additive white Gaussian noise (AWGN) combined with environmental clutter.

### 5.2 Signal Extraction Workflow at the UE
To construct the actionable parameter matrices reported in the UCI, the UE implements a multi-stage DSP chain:

```
    Raw IQ Samples (Rx) 
            │
            ▼
┌───────────────────────┐
│ Clutter Cancellation  │ ──► Subtracts known Direct Path via reference symbol
└───────────────────────┘     cross-correlation or spatial nulling.
            │
            ▼
┌───────────────────────┐
│ Element-Wise Division │ ──► Divides received symbols by known communication matrix:
└───────────────────────┘     H(n,m) = Y(n,m) / d(n,m). Extracts pure channel matrix.
            │
            ▼
┌───────────────────────┐
│     1D-FFT (Range)    │ ──► Transforms along the subcarrier axis (n) 
└───────────────────────┘     to isolate the bistatic delay peaks.
            │
            ▼
┌───────────────────────┐
│    2D-FFT (Doppler)   │ ──► Transforms along the symbol axis (m) 
└───────────────────────┘     to extract target velocity components.
            │
            ▼
┌───────────────────────┐
│  Spatial Angle (MUSIC)│ ──► Computes Eigen-decomposition across the antenna matrix
└───────────────────────┘     to determine target Angle of Arrival (AoA).
            │
            ▼
    Assistance Metric Extraction (To L2/L1 Reporting Loops)
```

Through this layered architecture, the 6G network leverages distributed UEs as dynamic sensing arrays, eliminating blind spots and maximizing localization precision across the environment.
