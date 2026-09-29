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
