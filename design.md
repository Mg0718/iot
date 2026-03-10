# Agricultural Perimeter Intelligence Platform - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
[Minimal Sensor Layer]
  ├─ mmWave Radar (IWR6843)
  └─ Geophone (Ground Vibration)
         ↓
[Sensor Node - Zephyr RTOS]
  ├─ Radar Signal Processing
  ├─ Vibration Spectrum Analysis
  ├─ Feature Extraction
  └─ Low-Power Management
         ↓ (LoRa)
[Edge Node - ROS2 Humble]
  ├─ Sensor Fusion Module
  ├─ Trajectory Modeling Engine
  ├─ Risk Scoring Engine
  ├─ Behavior Analysis Module
  ├─ Deterrent Controller
  ├─ Cyber Anomaly Detector
  └─ WebSocket Server
         ↓
[Spatial Intelligence Dashboard]
  ├─ Intrusion Heatmap
  ├─ Trajectory Visualization
  ├─ Risk Score Display
  └─ Event Analytics
         ↓
[Farmer Interface]
  ├─ Web Dashboard
  └─ SMS Alerts (Risk-Based)
```

### 1.2 Design Philosophy

**Efficiency Over Complexity**:
- Minimal sensor set (radar + geophone)
- Maximum intelligence extraction
- Behavior modeling > simple detection
- Risk-based actions > fixed triggers

**IP Differentiation**:
- Focus on trajectory intelligence (white space)
- Avoid crowded patent areas (ultrasonic, drone, camera-only)
- Cyber-physical fusion (unique in agriculture)


## 2. Component Design

### 2.1 Minimal Sensor Layer

#### 2.1.1 mmWave Radar Subsystem
**Sensor**: Texas Instruments IWR6843 (or equivalent)
- Frequency: 60-64 GHz
- Range: 100+ meters
- Angular resolution: ±15° (azimuth), ±15° (elevation)
- Velocity resolution: 0.1 m/s
- Update rate: 10Hz

**Output Data**:
- Range (distance to object)
- Velocity (radial speed)
- Angle (azimuth, elevation)
- Micro-Doppler signature (gait pattern)
- RCS (radar cross-section, mass proxy)

**Why Radar Over LiDAR**:
- Works in darkness, fog, dust, rain
- Lower power consumption
- Lower cost ($50 vs $200+)
- Velocity measurement built-in
- Longer range capability
- Less mechanical fragility

#### 2.1.2 Geophone Subsystem
**Sensor**: SM-24 Geophone (or equivalent)
- Frequency range: 1-100Hz
- Sensitivity: 28.8 V/(m/s)
- Purpose: Ground-coupled vibration detection

**Signal Processing**:
- High-pass filter (>1Hz) to remove wind/irrigation baseline
- FFT for frequency spectrum analysis
- Peak detection for gait frequency
- Energy calculation for mass inference

**Output Features**:
- Dominant frequency (gait periodicity)
- Spectral energy (mass estimate)
- Event duration
- Correlation timestamp

**Why Geophone**:
- Soil-coupled signal (hard to spoof)
- Works in all weather
- Provides mass inference (human vs animal)
- Complements radar (different physics)
- Low power, passive sensing

#### 2.1.3 Optional: Thermal Camera (Future)
**Only if needed for enhanced classification**:
- Low-res thermal (80x60 pixels)
- Used for heat signature validation
- Not required for MVP



### 2.2 Sensor Node (Microcontroller Layer)

**Platform**: STM32F4 or ESP32
**OS**: Zephyr RTOS

**Responsibilities**:
1. Radar data acquisition and processing
2. Geophone signal conditioning and FFT
3. Feature extraction
4. Data packetization
5. Low-power state management
6. LoRa communication

**Radar Processing Pipeline**:
```
Raw radar frame (range-Doppler-angle)
  ↓
CFAR detection (constant false alarm rate)
  ↓
Object clustering (DBSCAN)
  ↓
Feature extraction:
  - Range (m)
  - Velocity (m/s)
  - Angle (degrees)
  - RCS (dBsm)
  - Micro-Doppler features
  ↓
Packet formation
```

**Geophone Processing Pipeline**:
```
Raw vibration signal (analog)
  ↓
ADC sampling (1kHz)
  ↓
High-pass filter (1Hz cutoff)
  ↓
Windowed FFT (1024 points)
  ↓
Feature extraction:
  - Dominant frequency
  - Spectral energy
  - Zero-crossing rate
  ↓
Packet formation
```

**Data Packet Format**:
```c
struct SensorPacket {
    uint32_t timestamp_ms;
    uint8_t node_id;
    
    // Radar features
    float range_m;
    float velocity_mps;
    float azimuth_deg;
    float elevation_deg;
    float rcs_dbsm;
    float micro_doppler[8];  // Doppler signature
    
    // Geophone features
    float gait_freq_hz;
    float spectral_energy;
    float duration_s;
    
    uint16_t checksum;
};
```

**Power Management**:
- Sleep mode: 50mW
- Active radar: 2W
- Active geophone: 100mW
- LoRa TX: 500mW (burst)
- Duty cycle: 5% active (continuous monitoring mode)



### 2.3 Edge Node (ROS2 Layer)

**Platform**: Raspberry Pi 4 (4GB)
**OS**: Ubuntu 22.04 + ROS2 Humble

#### 2.3.1 ROS2 Node Architecture

**Core Nodes**:
1. `sensor_bridge_node`: Receives LoRa packets, publishes to ROS2 topics
2. `fusion_node`: Combines radar + geophone features
3. `trajectory_node`: Models intrusion path and behavior
4. `risk_scoring_node`: Computes dynamic risk score
5. `deterrent_node`: Executes risk-based deterrent actions
6. `cyber_monitor_node`: Detects ROS2 topic anomalies
7. `websocket_node`: Streams spatial intelligence to dashboard

**ROS2 Topics**:
```
/sensors/radar/detections (custom_msgs/RadarDetection)
/sensors/geophone/spectrum (custom_msgs/GeophoneSpectrum)
/fusion/object (custom_msgs/FusedObject)
/trajectory/path (custom_msgs/IntrusionTrajectory)
/risk/score (custom_msgs/RiskScore)
/deterrent/command (custom_msgs/DeterrentAction)
/cyber/anomaly (custom_msgs/CyberAnomaly)
/spatial/heatmap (custom_msgs/IntrusionHeatmap)
```

#### 2.3.2 Sensor Fusion Module

**Algorithm**: Bayesian Fusion with Temporal Correlation

**Input Features**:
| Feature | Source | Type | Purpose |
|---------|--------|------|---------|
| Range | Radar | Float (m) | Position |
| Velocity | Radar | Float (m/s) | Speed profile |
| RCS | Radar | Float (dBsm) | Mass proxy |
| Micro-Doppler | Radar | Float[8] | Gait signature |
| Gait frequency | Geophone | Float (Hz) | Gait validation |
| Spectral energy | Geophone | Float | Mass validation |

**Fusion Logic**:
```python
def fuse_sensors(radar_data, geophone_data):
    # Temporal correlation (within 2 seconds)
    if abs(radar_data.timestamp - geophone_data.timestamp) > 2.0:
        return None  # No correlation
    
    # Spatial correlation (geophone within 20m of radar detection)
    if radar_data.range > 20.0 and geophone_data.energy < threshold:
        return None  # Too far for geophone
    
    # Extract composite features
    mass_estimate = combine_rcs_and_energy(radar_data.rcs, geophone_data.energy)
    gait_confidence = correlate_doppler_and_frequency(
        radar_data.micro_doppler, 
        geophone_data.gait_freq
    )
    
    # Classification
    intruder_class = classify(
        mass=mass_estimate,
        velocity=radar_data.velocity,
        gait_freq=geophone_data.gait_freq,
        gait_confidence=gait_confidence
    )
    
    return FusedObject(
        position=(radar_data.range, radar_data.azimuth),
        velocity=radar_data.velocity,
        mass=mass_estimate,
        intruder_class=intruder_class,
        confidence=gait_confidence
    )
```

**Classification Rules** (Phase 1 - Rule-Based):
```python
def classify(mass, velocity, gait_freq, gait_confidence):
    # Human: 50-100kg, 0.5-2 m/s, 1-2 Hz gait
    if 50 <= mass <= 100 and 0.5 <= velocity <= 2.0 and 1.0 <= gait_freq <= 2.0:
        return "HUMAN"
    
    # Large animal: 200-500kg, 1-4 m/s, 2-4 Hz gait
    elif 200 <= mass <= 500 and 1.0 <= velocity <= 4.0 and 2.0 <= gait_freq <= 4.0:
        return "LARGE_ANIMAL"
    
    # Small animal: 5-50kg, 0.5-3 m/s, 3-8 Hz gait
    elif 5 <= mass <= 50 and 0.5 <= velocity <= 3.0 and 3.0 <= gait_freq <= 8.0:
        return "SMALL_ANIMAL"
    
    # Vehicle: >500kg, >5 m/s, >10 Hz vibration
    elif mass > 500 and velocity > 5.0:
        return "VEHICLE"
    
    else:
        return "UNKNOWN"
```



#### 2.3.3 Trajectory Modeling Engine

**Purpose**: Model intrusion behavior, not just detect presence

**Tracking Algorithm**: Kalman Filter with Hungarian Association

**Trajectory Features**:
```python
class IntrusionTrajectory:
    object_id: int
    positions: List[Tuple[float, float, float]]  # (x, y, timestamp)
    velocities: List[float]
    entry_point: Tuple[float, float]
    entry_angle: float  # degrees from north
    current_direction: float
    pause_events: List[Tuple[float, float, float]]  # (x, y, duration)
    total_distance: float
    time_in_zone: float
    zone_id: str
```

**Behavior Analysis**:
```python
def analyze_behavior(trajectory):
    # Entry vector
    entry_angle = compute_entry_angle(trajectory.entry_point, trajectory.positions[0])
    
    # Speed profile
    avg_speed = trajectory.total_distance / trajectory.time_in_zone
    speed_variance = np.var(trajectory.velocities)
    
    # Pause detection (velocity < 0.2 m/s for > 3 seconds)
    pauses = detect_pauses(trajectory.velocities, threshold=0.2, min_duration=3.0)
    
    # Direction changes
    direction_changes = count_direction_changes(trajectory.positions, threshold=45)
    
    # Path straightness (0 = straight, 1 = very curved)
    straightness = compute_path_straightness(trajectory.positions)
    
    # Intent inference
    if straightness < 0.3 and len(pauses) == 0:
        intent = "PASSING_THROUGH"
    elif len(pauses) > 2 or straightness > 0.7:
        intent = "TARGETING"
    else:
        intent = "EXPLORING"
    
    return BehaviorProfile(
        entry_angle=entry_angle,
        avg_speed=avg_speed,
        speed_variance=speed_variance,
        pause_count=len(pauses),
        direction_changes=direction_changes,
        straightness=straightness,
        intent=intent
    )
```

**Repeated Pattern Detection**:
```python
def detect_repeated_patterns(current_trajectory, historical_trajectories):
    # Compare current path to historical paths
    for hist_traj in historical_trajectories:
        # Compute path similarity (Frechet distance)
        similarity = frechet_distance(current_trajectory.positions, hist_traj.positions)
        
        # If paths are within 5m tolerance
        if similarity < 5.0:
            return True, hist_traj.id
    
    return False, None
```



#### 2.3.4 Risk Scoring Engine

**Purpose**: Compute dynamic risk score based on multiple factors

**Risk Score Formula**:
```python
def compute_risk_score(fused_object, trajectory, behavior, context):
    # Base factors
    mass_factor = normalize_mass(fused_object.mass)  # 0-1
    velocity_factor = normalize_velocity(trajectory.avg_speed)  # 0-1
    
    # Behavior factors
    pause_factor = min(behavior.pause_count / 5.0, 1.0)  # More pauses = higher risk
    straightness_factor = 1.0 - behavior.straightness  # Curved path = higher risk
    
    # Temporal factors
    time_factor = get_time_risk(context.current_time)  # Night = higher risk
    
    # Spatial factors
    zone_factor = get_zone_sensitivity(trajectory.zone_id)  # Crop zones = higher risk
    
    # Historical factors
    repeat_factor = 1.0 if is_repeated_pattern(trajectory) else 0.5
    
    # Weighted combination
    risk_score = (
        0.20 * mass_factor +
        0.15 * velocity_factor +
        0.25 * pause_factor +
        0.15 * straightness_factor +
        0.10 * time_factor +
        0.10 * zone_factor +
        0.05 * repeat_factor
    )
    
    # Clamp to [0, 1]
    return np.clip(risk_score, 0.0, 1.0)
```

**Risk Level Classification**:
```python
def classify_risk_level(risk_score):
    if risk_score < 0.3:
        return "SILENT"  # Log only
    elif risk_score < 0.5:
        return "LOW"  # Light sweep
    elif risk_score < 0.7:
        return "MEDIUM"  # Light + brief siren
    elif risk_score < 0.9:
        return "HIGH"  # Continuous siren + SMS
    else:
        return "CRITICAL"  # Full deterrent + community alert
```

**Time-Based Risk Adjustment**:
```python
def get_time_risk(current_time):
    hour = current_time.hour
    
    # Night hours (22:00 - 06:00): Higher risk
    if 22 <= hour or hour < 6:
        return 0.8
    # Dawn/dusk (06:00-08:00, 18:00-22:00): Medium risk
    elif (6 <= hour < 8) or (18 <= hour < 22):
        return 0.5
    # Day hours: Lower risk
    else:
        return 0.2
```

**Zone-Based Risk Adjustment**:
```python
def get_zone_sensitivity(zone_id):
    zone_config = {
        "crop_zone_a": 0.9,  # High-value crops
        "crop_zone_b": 0.7,
        "perimeter": 0.5,
        "access_road": 0.2,  # Expected traffic
        "buffer_zone": 0.3
    }
    return zone_config.get(zone_id, 0.5)
```



#### 2.3.5 Behavior-Aware Deterrent System

**Hardware**:
- Siren: 120dB piezo buzzer (GPIO controlled)
- Floodlight: 50W LED (relay controlled)
- Directional light: Servo-mounted LED spotlight

**Deterrent Strategy** (Risk-Based, NOT Fixed):

| Risk Level | Risk Score | Action | Rationale |
|------------|------------|--------|-----------|
| SILENT | 0.0-0.3 | Log only, no deterrent | Likely false positive or low threat |
| LOW | 0.3-0.5 | Directional light sweep | Gentle warning, minimal disturbance |
| MEDIUM | 0.5-0.7 | Light + 2-second siren pulse | Clear warning, still reversible |
| HIGH | 0.7-0.9 | Continuous siren + SMS alert | Active threat, farmer notified |
| CRITICAL | 0.9-1.0 | Full deterrent + community alert | Imminent danger, escalate |

**Control Logic**:
```python
def execute_deterrent(risk_score, risk_level, trajectory):
    if risk_level == "SILENT":
        # Log only
        log_event(trajectory, risk_score)
    
    elif risk_level == "LOW":
        # Directional light sweep toward intruder
        angle = trajectory.current_direction
        activate_directional_light(angle, duration=5.0)
        log_event(trajectory, risk_score)
    
    elif risk_level == "MEDIUM":
        # Light + brief siren
        activate_floodlight(duration=10.0)
        activate_siren(mode="pulse", duration=2.0)
        log_event(trajectory, risk_score)
    
    elif risk_level == "HIGH":
        # Continuous siren + SMS
        activate_floodlight(duration=60.0)
        activate_siren(mode="continuous", duration=30.0)
        send_sms_alert(trajectory, risk_score, priority="high")
        log_event(trajectory, risk_score)
    
    elif risk_level == "CRITICAL":
        # Full deterrent + community alert
        activate_floodlight(duration=120.0)
        activate_siren(mode="continuous", duration=60.0)
        send_sms_alert(trajectory, risk_score, priority="critical")
        send_community_alert(trajectory, risk_score)
        log_event(trajectory, risk_score)
```

**Design Rationale** (IP Differentiation):
- NOT ultrasonic-based (patent-crowded)
- NOT fixed animal/human/vehicle triggers (generic)
- Risk-scored escalation based on behavior intelligence (novel)
- Integrates trajectory analysis into deterrent decision (white space)



#### 2.3.6 Cyber-Physical Monitoring

**Purpose**: Detect ROS2 topic anomalies and cyber intrusion attempts

**Monitored Topics**:
- `/sensors/radar/detections`
- `/sensors/geophone/spectrum`
- `/fusion/object`
- `/deterrent/command`

**Anomaly Detection**:
```python
class CyberMonitor:
    def __init__(self):
        self.topic_baselines = {}  # Normal behavior profiles
        self.anomaly_threshold = 3.0  # Standard deviations
    
    def monitor_topic(self, topic_name, message):
        # Extract features
        features = {
            'message_rate': self.compute_rate(topic_name),
            'message_size': len(message),
            'latency': self.compute_latency(topic_name),
            'sequence_gap': self.check_sequence(message)
        }
        
        # Compare to baseline
        baseline = self.topic_baselines[topic_name]
        anomaly_score = self.compute_anomaly_score(features, baseline)
        
        # Detect anomalies
        if anomaly_score > self.anomaly_threshold:
            self.trigger_cyber_alert(topic_name, anomaly_score, features)
    
    def trigger_cyber_alert(self, topic_name, score, features):
        # Enter safe mode
        self.enter_safe_mode()
        
        # Alert operator
        send_sms_alert(
            message=f"CYBER ANOMALY: {topic_name} (score: {score:.2f})",
            priority="critical"
        )
        
        # Log for forensics
        log_cyber_event(topic_name, score, features)
    
    def enter_safe_mode(self):
        # Disable deterrents (prevent malicious activation)
        disable_all_deterrents()
        
        # Continue sensor logging (maintain situational awareness)
        continue_sensor_logging()
        
        # Require manual reset
        set_system_state("SAFE_MODE")
```

**Anomaly Types**:
1. **Topic flooding**: Message rate > 10x baseline
2. **Spoofing**: Unexpected message patterns
3. **Latency spikes**: Processing delay > 5x baseline
4. **Sequence gaps**: Missing messages in sequence

**Design Rationale**:
- Integrates cyber and physical intrusion detection (unique in agriculture)
- Prevents malicious deterrent activation
- Maintains logging even in safe mode



### 2.4 Spatial Intelligence Dashboard

**Framework**: React + TypeScript + Zustand + WebGL

**Components**:

1. **Intrusion Heatmap Panel**
   - Grid-based heatmap (5m resolution)
   - Color-coded by intrusion frequency
   - Time-range filtering (24h, 7d, 30d, 90d)
   - Zone overlay (crop zones, perimeter, roads)

2. **Trajectory Visualization Panel**
   - Real-time trajectory trails
   - Velocity vectors (arrows)
   - Pause markers (red dots)
   - Entry/exit points
   - Path prediction (dotted line)

3. **Risk Score Display**
   - Current risk score (0.0-1.0)
   - Risk level indicator (color-coded)
   - Risk factor breakdown (mass, velocity, behavior, time, zone)
   - Historical risk trend graph

4. **Event Log Panel**
   - Filterable event list (risk level, type, date)
   - Event details (timestamp, location, trajectory, risk score)
   - Export to CSV

5. **System Status Panel**
   - Sensor health (radar, geophone, LoRa, GSM)
   - Battery level
   - Solar charging status
   - Network connectivity
   - Cyber status (normal / safe mode)

**WebSocket Protocol**:
```typescript
interface WebSocketMessage {
    type: 'RADAR' | 'TRAJ' | 'RISK' | 'HEATMAP' | 'CYBER';
    timestamp: number;
    data: ArrayBuffer | object;
}

// RADAR message
interface RadarMessage {
    type: 'RADAR';
    timestamp: number;
    data: {
        range: number;
        velocity: number;
        azimuth: number;
        elevation: number;
    };
}

// TRAJ message
interface TrajectoryMessage {
    type: 'TRAJ';
    timestamp: number;
    data: {
        object_id: number;
        positions: Array<[number, number, number]>;
        velocities: number[];
        pauses: Array<[number, number, number]>;
    };
}

// RISK message
interface RiskMessage {
    type: 'RISK';
    timestamp: number;
    data: {
        object_id: number;
        risk_score: number;
        risk_level: string;
        factors: {
            mass: number;
            velocity: number;
            pause: number;
            straightness: number;
            time: number;
            zone: number;
        };
    };
}

// HEATMAP message
interface HeatmapMessage {
    type: 'HEATMAP';
    timestamp: number;
    data: {
        grid: number[][];  // 2D array of intrusion counts
        resolution: number;  // meters per cell
    };
}
```

**State Management** (Zustand):
```typescript
interface SpatialIntelligenceStore {
    // Current state
    activeTrajectories: Map<number, Trajectory>;
    riskScores: Map<number, RiskScore>;
    heatmap: number[][];
    events: Event[];
    systemStatus: SystemStatus;
    
    // Actions
    updateTrajectory: (id: number, trajectory: Trajectory) => void;
    updateRiskScore: (id: number, risk: RiskScore) => void;
    updateHeatmap: (heatmap: number[][]) => void;
    addEvent: (event: Event) => void;
    updateSystemStatus: (status: SystemStatus) => void;
}
```



### 2.5 Communication Layer

#### 2.5.1 Sensor Node ↔ Edge Node
**Protocol**: LoRaWAN
- Frequency: 868MHz (EU) / 915MHz (US)
- Data rate: 5kbps (SF7) to 0.3kbps (SF12)
- Range: 2-5km (rural, line-of-sight)
- Packet size: 51-222 bytes (depending on SF)

**Packet Structure**:
```
[Header: 4 bytes] [Payload: 64 bytes] [CRC: 2 bytes]

Header:
  - timestamp (uint32_t)
  
Payload:
  - node_id (uint8_t)
  - radar features (32 bytes)
  - geophone features (16 bytes)
  - reserved (16 bytes)
```

#### 2.5.2 Edge Node ↔ Dashboard
**Protocol**: WebSocket (binary + JSON)
- Port: 8080
- TLS encryption (wss://)
- Compression: gzip

**Message Types**: RADAR, TRAJ, RISK, HEATMAP, CYBER

#### 2.5.3 SMS Alerting
**Module**: SIM800L GSM module
**Trigger**: Risk level ≥ HIGH (0.7)

**Message Format**:
```
ALERT [HIGH]: Human detected
Zone: Crop A, Entry: North
Risk: 0.82, Speed: 1.2 m/s
Time: 2026-03-03 22:15:30
View: http://farm.local/event/12345
```

**Fallback Logic**:
- Primary: WiFi/Ethernet → WebSocket
- Backup: GSM → SMS
- If both fail: Local logging continues



## 3. Data Flow

### 3.1 End-to-End Detection Flow

```
1. Radar detects object at 50m, velocity 1.5 m/s
   ↓
2. Geophone detects vibration, gait freq 1.8 Hz
   ↓
3. Sensor node processes features, sends LoRa packet
   ↓
4. Edge node receives packet, publishes to /sensors/radar and /sensors/geophone
   ↓
5. Fusion node correlates radar + geophone → FusedObject (Human, 70kg, 1.5 m/s)
   ↓
6. Trajectory node tracks position, builds path
   ↓
7. Behavior analysis: Entry angle 45°, 2 pauses, curved path → Intent: TARGETING
   ↓
8. Risk scoring: mass=0.7, velocity=0.5, pause=0.4, time=0.8, zone=0.9 → Risk=0.75 (HIGH)
   ↓
9. Deterrent node: Activate continuous siren + floodlight + SMS
   ↓
10. WebSocket streams trajectory + risk to dashboard
   ↓
11. Farmer receives SMS + views dashboard
```

**Latency Budget**:
- Detection to fusion: 500ms
- Fusion to risk score: 500ms
- Risk score to deterrent: 200ms
- Deterrent to SMS: 3000ms
- **Total: <5 seconds**

### 3.2 Data Persistence

**Database**: SQLite (edge node)

**Schema**:
```sql
CREATE TABLE intrusion_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME NOT NULL,
    object_id INTEGER,
    intruder_class TEXT,
    confidence REAL,
    risk_score REAL,
    risk_level TEXT,
    entry_point_x REAL,
    entry_point_y REAL,
    entry_angle REAL,
    avg_velocity REAL,
    pause_count INTEGER,
    path_straightness REAL,
    intent TEXT,
    zone_id TEXT,
    deterrent_level TEXT,
    trajectory_data BLOB  -- Serialized trajectory
);

CREATE TABLE sensor_health (
    sensor_id TEXT PRIMARY KEY,
    sensor_type TEXT,
    last_seen DATETIME,
    battery_level REAL,
    status TEXT,
    error_count INTEGER
);

CREATE TABLE intrusion_heatmap (
    grid_x INTEGER,
    grid_y INTEGER,
    intrusion_count INTEGER,
    last_intrusion DATETIME,
    PRIMARY KEY (grid_x, grid_y)
);

CREATE TABLE cyber_events (
    id INTEGER PRIMARY KEY AUTOINCREMENT,
    timestamp DATETIME,
    topic_name TEXT,
    anomaly_type TEXT,
    anomaly_score REAL,
    features TEXT  -- JSON
);
```



## 4. Algorithms

### 4.1 Mass Estimation from Radar RCS

```python
def estimate_mass_from_rcs(rcs_dbsm, frequency_ghz=60):
    """
    Estimate object mass from radar cross-section.
    Empirical model based on RCS-mass correlation.
    """
    # Convert dBsm to m²
    rcs_m2 = 10 ** (rcs_dbsm / 10)
    
    # Empirical formula (calibrated for 60 GHz)
    # RCS ≈ k * mass^(2/3) for biological targets
    k = 0.01  # Calibration constant
    mass_kg = (rcs_m2 / k) ** (3/2)
    
    return mass_kg
```

### 4.2 Gait Frequency Extraction

```python
def extract_gait_frequency(vibration_signal, sample_rate=1000):
    """
    Extract dominant gait frequency from geophone signal.
    """
    # High-pass filter (remove DC and low-freq noise)
    sos = signal.butter(4, 1.0, 'hp', fs=sample_rate, output='sos')
    filtered = signal.sosfilt(sos, vibration_signal)
    
    # Windowed FFT
    window = signal.hann(1024)
    freqs, psd = signal.welch(filtered, fs=sample_rate, window=window, nperseg=1024)
    
    # Find dominant frequency in gait range (0.5-10 Hz)
    gait_mask = (freqs >= 0.5) & (freqs <= 10.0)
    gait_freqs = freqs[gait_mask]
    gait_psd = psd[gait_mask]
    
    dominant_freq = gait_freqs[np.argmax(gait_psd)]
    spectral_energy = np.sum(gait_psd)
    
    return dominant_freq, spectral_energy
```

### 4.3 Path Straightness Metric

```python
def compute_path_straightness(positions):
    """
    Compute path straightness: 0 = straight line, 1 = very curved.
    Uses ratio of path length to direct distance.
    """
    if len(positions) < 2:
        return 0.0
    
    # Total path length (sum of segment lengths)
    path_length = 0.0
    for i in range(1, len(positions)):
        dx = positions[i][0] - positions[i-1][0]
        dy = positions[i][1] - positions[i-1][1]
        path_length += np.sqrt(dx**2 + dy**2)
    
    # Direct distance (start to end)
    dx_direct = positions[-1][0] - positions[0][0]
    dy_direct = positions[-1][1] - positions[0][1]
    direct_distance = np.sqrt(dx_direct**2 + dy_direct**2)
    
    if direct_distance < 1.0:  # Too short to measure
        return 0.0
    
    # Straightness = 1 - (direct / path)
    # If path = direct, straightness = 0 (straight)
    # If path >> direct, straightness → 1 (curved)
    straightness = 1.0 - (direct_distance / path_length)
    
    return np.clip(straightness, 0.0, 1.0)
```

### 4.4 Frechet Distance for Pattern Matching

```python
def frechet_distance(path1, path2):
    """
    Compute Frechet distance between two paths.
    Used for detecting repeated intrusion patterns.
    """
    n, m = len(path1), len(path2)
    ca = np.full((n, m), -1.0)
    
    def c(i, j):
        if ca[i, j] > -1:
            return ca[i, j]
        
        # Euclidean distance between points
        d = np.sqrt((path1[i][0] - path2[j][0])**2 + 
                    (path1[i][1] - path2[j][1])**2)
        
        if i == 0 and j == 0:
            ca[i, j] = d
        elif i > 0 and j == 0:
            ca[i, j] = max(c(i-1, 0), d)
        elif i == 0 and j > 0:
            ca[i, j] = max(c(0, j-1), d)
        elif i > 0 and j > 0:
            ca[i, j] = max(min(c(i-1, j), c(i-1, j-1), c(i, j-1)), d)
        else:
            ca[i, j] = float('inf')
        
        return ca[i, j]
    
    return c(n-1, m-1)
```



## 5. Error Handling and Edge Cases

### 5.1 False Positive Mitigation

**Multi-Sensor Confirmation**:
- Require both radar AND geophone detection within 2 seconds
- If only radar: confidence = 0.5 (reduced)
- If only geophone: confidence = 0.3 (very low)
- If both: confidence = 0.9 (high)

**Temporal Filtering**:
- Object must persist for ≥2 seconds
- Ignore transient detections (birds, debris)

**Velocity Pattern Analysis**:
- Wind-blown vegetation: erratic velocity, no gait pattern
- Real intruder: consistent velocity, clear gait frequency

**Environmental Adaptation**:
- Rain: Increase detection threshold by 20%
- Fog: Reduce radar range expectation
- High wind: Disable geophone (too noisy)

### 5.2 Network Failure Handling

**Offline Mode**:
- Continue detection and deterrence locally
- Store events in SQLite
- Queue SMS messages for retry
- When network restored: Sync events to cloud (future)

**LoRa Failure**:
- Sensor node stores packets in flash memory
- Retry transmission up to 3 times
- If still failed: Log error, continue sensing

**GSM Failure**:
- Log SMS failure
- Display alert on dashboard (if WiFi available)
- Store message for manual review

### 5.3 Power Management

**Solar Panel**: 50W
**Battery**: 12V 100Ah (1200Wh)

**Power Budget**:
| Component | Power | Duty Cycle | Avg Power |
|-----------|-------|------------|-----------|
| Radar | 2W | 100% | 2W |
| Geophone | 0.1W | 100% | 0.1W |
| MCU | 0.5W | 100% | 0.5W |
| LoRa TX | 0.5W | 1% | 0.005W |
| Edge node | 5W | 100% | 5W |
| GSM (idle) | 0.5W | 100% | 0.5W |
| **Total** | | | **8.1W** |

**Daily Energy**:
- Consumption: 8.1W × 24h = 194Wh/day
- Solar generation: 50W × 5h (avg sun) = 250Wh/day
- Net: +56Wh/day (sustainable)

**Low Battery Mode** (<20%):
- Reduce radar duty cycle to 50%
- Disable floodlight
- SMS alerts only (no siren)
- Dashboard update rate: 0.5Hz

### 5.4 Environmental Challenges

**Rain**:
- Radar: Unaffected (60 GHz penetrates rain)
- Geophone: Increased noise → raise threshold

**Fog**:
- Radar: Slight attenuation → reduce range to 80m
- Geophone: Unaffected

**Dust**:
- Radar: Minimal impact
- Periodic cleaning alert (every 30 days)

**Temperature Extremes**:
- <0°C: Battery heater activates
- >45°C: Reduce radar duty cycle to prevent overheating



## 6. Testing Strategy

### 6.1 Unit Tests

**Sensor Processing**:
- Radar CFAR detection algorithm
- Geophone FFT and frequency extraction
- Mass estimation from RCS
- Gait frequency extraction

**Fusion Logic**:
- Temporal correlation (within 2s window)
- Spatial correlation (geophone range)
- Classification rules (human/animal/vehicle)

**Trajectory Modeling**:
- Kalman filter prediction
- Path straightness calculation
- Pause detection
- Frechet distance computation

**Risk Scoring**:
- Risk score formula (all factors)
- Risk level classification
- Time-based adjustment
- Zone-based adjustment

### 6.2 Integration Tests

**ROS2 Pipeline**:
- Sensor bridge → Fusion node
- Fusion → Trajectory node
- Trajectory → Risk scoring node
- Risk scoring → Deterrent node

**WebSocket Communication**:
- Message serialization/deserialization
- Binary protocol handling
- Connection recovery

**SMS Gateway**:
- Message formatting
- Delivery confirmation
- Fallback logic

### 6.3 System Tests

**End-to-End Scenarios**:
1. Human intrusion at night (high risk)
2. Animal passing through during day (low risk)
3. Vehicle on access road (medium risk)
4. Repeated pattern detection
5. Network failure recovery
6. Power failure recovery
7. Cyber anomaly detection

**Field Tests**:
- Human walking at various speeds
- Controlled animal intrusion (livestock)
- Vehicle detection (tractor, car)
- Night operation (0 lux)
- Rain/fog conditions
- Multi-node coordination

### 6.4 Property-Based Tests

**Detection Properties**:
- For any object ≥50kg moving at 0.5-5 m/s within 100m, detection occurs within 2s
- For any detection, extracted features are within valid ranges

**Risk Scoring Properties**:
- Risk score always in [0.0, 1.0]
- Higher pause count → higher risk score
- Night time → higher risk score than day

**Deterrent Properties**:
- Risk score <0.3 → no deterrent activated
- Risk score ≥0.7 → SMS sent within 5s
- Cyber anomaly detected → deterrents disabled



## 7. Deployment

### 7.1 Hardware Installation

**Sensor Node Placement**:
- Perimeter spacing: 100m (radar range)
- Height: 2m above ground (optimal radar coverage)
- Geophone: Buried 10cm underground, 5m from sensor node
- Enclosure: IP67 weatherproof box
- Solar panel: South-facing, 30° tilt

**Edge Node Setup**:
- Central location (minimize LoRa path loss)
- Weatherproof enclosure with ventilation
- Ethernet/WiFi connection to router
- GSM antenna: External, elevated
- Battery bank: Indoor or temperature-controlled

**Deterrent Hardware**:
- Siren: Mounted at 3m height
- Floodlight: 50W LED, 180° coverage
- Directional light: Servo-mounted, 360° rotation

### 7.2 Software Deployment

**Sensor Node (Zephyr)**:
```bash
# Build firmware
west build -b stm32f4_disco app/sensor_node

# Flash to device
west flash
```

**Edge Node (ROS2)**:
```bash
# Install ROS2 Humble
sudo apt install ros-humble-desktop

# Clone workspace
git clone https://github.com/farm-intelligence/perimeter-platform.git
cd perimeter-platform

# Build ROS2 packages
colcon build --symlink-install

# Source workspace
source install/setup.bash

# Launch system
ros2 launch perimeter_intelligence full_system.launch.py
```

**Dashboard**:
```bash
# Build frontend
cd dashboard
npm install
npm run build

# Deploy to edge node
scp -r dist/ pi@edge-node:/var/www/dashboard/
```

### 7.3 Configuration

**Farm Boundary** (GeoJSON):
```json
{
  "type": "Polygon",
  "coordinates": [[
    [lon1, lat1],
    [lon2, lat2],
    [lon3, lat3],
    [lon1, lat1]
  ]]
}
```

**Zone Configuration**:
```yaml
zones:
  - id: crop_zone_a
    name: "High-Value Crops"
    sensitivity: 0.9
    polygon: [[x1,y1], [x2,y2], ...]
  
  - id: perimeter
    name: "Perimeter Buffer"
    sensitivity: 0.5
    polygon: [[x1,y1], [x2,y2], ...]
  
  - id: access_road
    name: "Access Road"
    sensitivity: 0.2
    polygon: [[x1,y1], [x2,y2], ...]
```

**Sensor Calibration**:
```yaml
sensors:
  - node_id: 1
    position: [x, y, z]
    radar_offset: [0, 0, 2.0]  # 2m height
    geophone_position: [x+5, y, -0.1]  # 5m away, 10cm underground
  
  - node_id: 2
    position: [x, y, z]
    ...
```



## 8. Security Considerations

### 8.1 Physical Security
- Tamper-proof enclosures with seals
- Sensor node authentication (HMAC-SHA256)
- Encrypted LoRa communication (AES-128)

### 8.2 Network Security
- WebSocket TLS encryption (wss://)
- Dashboard authentication (JWT tokens)
- Rate limiting on SMS gateway (prevent abuse)
- Firewall rules (only necessary ports open)

### 8.3 Cyber-Physical Security
- ROS2 topic monitoring (anomaly detection)
- Safe mode on cyber intrusion (disable deterrents)
- Audit logging (all deterrent activations)
- Forensic data retention (90 days)

### 8.4 Data Privacy
- No video/audio recording (privacy compliant)
- Anonymized trajectory data
- Local-first storage (no cloud dependency)
- GDPR-compliant data retention policies



## 9. Performance Requirements

### 9.1 Detection Performance
- Human detection rate: ≥95%
- False positive rate: ≤5%
- Detection range: 100m (radar)
- Vibration detection range: 20m (geophone)
- Classification accuracy: ≥85%

### 9.2 Latency Requirements
- Detection to fusion: <1 second
- Fusion to risk score: <1 second
- Risk score to deterrent: <500ms
- Alert to SMS: <5 seconds
- Dashboard update rate: 2Hz (active intrusion), 0.5Hz (idle)

### 9.3 Reliability Requirements
- System uptime: ≥99% (24h operation)
- Sensor node battery life: ≥7 days (no solar)
- Edge node battery life: ≥24 hours (no solar)
- LoRa packet delivery rate: ≥95%
- SMS delivery rate: ≥98%

### 9.4 Scalability Requirements
- Support up to 16 sensor nodes per edge node
- Handle up to 10 simultaneous intrusions
- Store ≥90 days of historical data
- Heatmap grid: up to 1000x1000 cells



## 10. Bill of Materials (BOM)

### 10.1 Per Sensor Node
| Component | Model | Cost (USD) |
|-----------|-------|------------|
| mmWave Radar | IWR6843 | $50 |
| Geophone | SM-24 | $15 |
| Microcontroller | STM32F4 | $10 |
| LoRa Module | SX1276 | $8 |
| Enclosure (IP67) | Custom | $20 |
| Solar Panel (10W) | Generic | $15 |
| Battery (12V 7Ah) | Generic | $20 |
| Misc (cables, PCB) | - | $10 |
| **Total per node** | | **$148** |

### 10.2 Edge Node
| Component | Model | Cost (USD) |
|-----------|-------|------------|
| Single-board computer | Raspberry Pi 4 (4GB) | $55 |
| LoRa Gateway | RAK2245 | $40 |
| GSM Module | SIM800L | $10 |
| Enclosure | Weatherproof box | $30 |
| Solar Panel (50W) | Generic | $50 |
| Battery (12V 100Ah) | Generic | $100 |
| Siren (120dB) | Piezo buzzer | $15 |
| Floodlight (50W LED) | Generic | $25 |
| Directional Light + Servo | Generic | $20 |
| Misc (cables, relays) | - | $20 |
| **Total edge node** | | **$365** |

### 10.3 System Total (4 Sensor Nodes)
| Item | Quantity | Cost (USD) |
|------|----------|------------|
| Sensor Nodes | 4 | $592 |
| Edge Node | 1 | $365 |
| **Grand Total** | | **$957** |

**Cost Comparison**:
- Previous design (LiDAR + PIR + acoustic + thermal): ~$2500
- Efficient design (radar + geophone): ~$960
- **Savings: 62%**



## 11. IP Differentiation and Patent Strategy

### 11.1 White Space Positioning

**What is NOT novel** (avoid claiming):
- Multi-sensor perimeter detection (crowded)
- PIR + camera + siren systems (generic)
- Solar-powered wireless nodes (common)
- SMS alerts on intrusion (standard)
- Ultrasonic deterrents (patented)
- Drone-based agricultural monitoring (ADPS territory)

**What IS novel** (focus here):
1. **Trajectory-based risk scoring for agricultural intrusion**
   - Risk score formula combining mass, velocity, pause behavior, path straightness, time, and zone
   - Dynamic deterrent escalation based on behavior intelligence (not fixed triggers)

2. **Radar + geophone fusion for farmland intrusion**
   - Specific fusion algorithm for agricultural soil conditions
   - Mass estimation from RCS + vibration energy
   - Gait frequency correlation between micro-Doppler and geophone

3. **ROS2-native cyber-physical intrusion platform**
   - Integrated physical and cyber anomaly detection
   - Safe mode on cyber intrusion (disable deterrents, continue logging)
   - Topic-level monitoring for agricultural CPS

4. **Spatial intelligence layer for farm perimeter**
   - Intrusion heatmap with pattern change detection
   - Repeated route identification (Frechet distance)
   - Intent inference (passing through vs. targeting)

### 11.2 Design-Around Strategy

**Ultrasonic Deterrents** (WO2015127292A1, US8054186B1):
- Avoid: Ultrasonic-only deterrent mechanisms
- Use: Risk-scored escalation with conventional siren/light

**ADPS** (US20240373836A1):
- Avoid: Drone-centric LiDAR/camera patrol
- Use: Ground-based radar/geophone with ROS2 edge processing

**BirdsVision/Rivian** (US20100201525A1, US20240101059A1):
- Avoid: Camera-based animal targeting with zone-specific deterrents
- Use: Radar-based trajectory modeling with behavior-aware risk scoring

**Sony Heatmap** (US11636745B2):
- Avoid: Vision-based zone heatmap with repellent targeting
- Use: Multi-sensor spatial intelligence with trajectory prediction

### 11.3 Potential Patent Claims (Future)

**Claim 1**: A method for agricultural intrusion risk assessment comprising:
- Fusing mmWave radar and geophone data to extract mass and gait features
- Modeling intrusion trajectory with pause detection and path straightness
- Computing dynamic risk score based on behavior, time, and zone factors
- Executing graded deterrent escalation based on risk score

**Claim 2**: A ROS2-based cyber-physical intrusion detection system comprising:
- Physical intrusion detection via radar-geophone fusion
- Cyber intrusion detection via ROS2 topic anomaly monitoring
- Safe mode activation on cyber anomaly (disable deterrents, continue logging)

**Claim 3**: A spatial intelligence platform for agricultural perimeter comprising:
- Intrusion heatmap with grid-based frequency tracking
- Repeated pattern detection using Frechet distance
- Intent inference based on trajectory behavior analysis



## 12. Future Enhancements

### 12.1 Phase 2 Features

**Advanced ML Models**:
- Random Forest classifier (replace rule-based)
- LSTM for trajectory prediction
- Anomaly detection for unusual patterns

**Federated Learning**:
- Multi-farm collaborative threat intelligence
- Privacy-preserving model updates
- Shared intrusion pattern database

**Mobile App**:
- iOS/Android native apps
- Push notifications
- Live trajectory viewing
- Remote deterrent control

**Cloud Analytics**:
- Aggregate intrusion statistics across farms
- Seasonal pattern analysis
- Government reporting API

### 12.2 Phase 3 Research Directions

**Edge AI Optimization**:
- TensorRT acceleration (Jetson Nano)
- Quantized models (INT8)
- Real-time CNN classification

**Mesh Network Topology**:
- Multi-hop LoRa mesh
- Distributed trajectory tracking
- Fault-tolerant routing

**Precision Agriculture Integration**:
- Crop health correlation with intrusion patterns
- Irrigation system integration
- Autonomous response (e.g., sprinkler activation)

**Advanced Deterrents**:
- Directional acoustic beams (non-ultrasonic)
- Adaptive light patterns (species-specific)
- Drone-based patrol (design around ADPS)



## 13. Correctness Properties

### 13.1 Detection Properties
**Property 1.1**: For any object with mass ≥50kg moving at velocity 0.5-5 m/s within 100m range, the system shall generate a radar detection within 2 seconds.

**Property 1.2**: For any radar detection, extracted features (range, velocity, RCS) shall be within physically valid ranges.

**Property 1.3**: For any geophone detection, extracted gait frequency shall be in range [0.5, 10.0] Hz.

### 13.2 Fusion Properties
**Property 2.1**: For any radar and geophone detection with timestamp difference <2 seconds, fusion shall produce a FusedObject.

**Property 2.2**: For any FusedObject, the intruder_class shall be one of: HUMAN, LARGE_ANIMAL, SMALL_ANIMAL, VEHICLE, UNKNOWN.

**Property 2.3**: For any FusedObject with mass >100kg and velocity >5 m/s, classification shall be VEHICLE or UNKNOWN (never HUMAN or ANIMAL).

### 13.3 Trajectory Properties
**Property 3.1**: For any tracked object, trajectory positions shall have monotonically increasing timestamps.

**Property 3.2**: For any trajectory, path straightness shall be in range [0.0, 1.0].

**Property 3.3**: For any trajectory with ≥3 positions, entry angle shall be computable and in range [0, 360] degrees.

### 13.4 Risk Scoring Properties
**Property 4.1**: For any risk score computation, the output shall be in range [0.0, 1.0].

**Property 4.2**: For any trajectory with pause_count >5, risk score shall be ≥0.5.

**Property 4.3**: For any intrusion during night hours (22:00-06:00), risk score shall be ≥0.1 higher than equivalent day intrusion.

**Property 4.4**: For any intrusion in high-sensitivity zone (sensitivity ≥0.8), risk score shall be ≥0.1 higher than low-sensitivity zone.

### 13.5 Deterrent Properties
**Property 5.1**: For any risk score <0.3, no deterrent action shall be triggered (silent logging only).

**Property 5.2**: For any risk score ≥0.7, SMS alert shall be sent within 5 seconds.

**Property 5.3**: For any deterrent activation, exactly one event log entry shall be created (no duplicates).

**Property 5.4**: For any deterrent activation, the deterrent level shall match the risk level (SILENT→none, LOW→light, MEDIUM→light+siren, HIGH→continuous+SMS, CRITICAL→full+community).

### 13.6 Cyber-Physical Properties
**Property 6.1**: For any ROS2 topic with message rate >10x baseline, a cyber anomaly alert shall be generated.

**Property 6.2**: For any cyber anomaly detection, the system shall enter safe mode within 1 second.

**Property 6.3**: In safe mode, all deterrent commands shall be ignored (no activation).

**Property 6.4**: In safe mode, sensor logging shall continue (no data loss).

### 13.7 Communication Properties
**Property 7.1**: For any WebSocket message, the message type shall be one of: RADAR, TRAJ, RISK, HEATMAP, CYBER.

**Property 7.2**: For any LoRa packet transmission failure, the system shall retry up to 3 times before logging error.

**Property 7.3**: For any SMS alert, the message shall contain all required fields: timestamp, risk_level, intruder_class, location, risk_score.

### 13.8 Data Integrity Properties
**Property 8.1**: For any intrusion event stored in database, all required fields (timestamp, risk_score, risk_level, intruder_class) shall be non-null.

**Property 8.2**: For any trajectory stored in database, positions shall be ordered by ascending timestamp.

**Property 8.3**: For any heatmap grid cell, intrusion_count shall be ≥0.

### 13.9 Performance Properties
**Property 9.1**: For any detection event, end-to-end latency (detection → risk score → deterrent) shall be ≤3 seconds.

**Property 9.2**: For any active intrusion, dashboard update rate shall be ≥1Hz.

**Property 9.3**: For any sensor node, battery life shall be ≥7 days without solar charging.

## 14. Testing Framework

**Property-Based Testing Library**: Hypothesis (Python) for ROS2 nodes

**Test Strategy**:
- Generate random sensor inputs (radar detections, geophone spectra)
- Verify properties hold across all valid inputs
- Use shrinking to find minimal failing cases
- Integrate with pytest for CI/CD
- Run nightly property test suite (1000+ iterations per property)

**Example Property Test**:
```python
from hypothesis import given, strategies as st

@given(
    mass=st.floats(min_value=50, max_value=500),
    velocity=st.floats(min_value=0.5, max_value=5.0),
    pause_count=st.integers(min_value=0, max_value=10),
    time_hour=st.integers(min_value=0, max_value=23),
    zone_sensitivity=st.floats(min_value=0.0, max_value=1.0)
)
def test_risk_score_in_valid_range(mass, velocity, pause_count, time_hour, zone_sensitivity):
    """Property 4.1: Risk score shall always be in [0.0, 1.0]"""
    risk_score = compute_risk_score(mass, velocity, pause_count, time_hour, zone_sensitivity)
    assert 0.0 <= risk_score <= 1.0
```

---

## Summary

This design document presents an **efficient, IP-differentiated Agricultural Perimeter Intelligence Platform** that:

1. **Minimizes sensor complexity**: Radar + geophone (not LiDAR + camera + thermal)
2. **Maximizes intelligence extraction**: Trajectory modeling, behavior analysis, risk scoring
3. **Avoids patent-crowded spaces**: No ultrasonic, no drone-centric, no camera-only
4. **Focuses on white space**: Spatial intelligence, cyber-physical fusion, behavior-aware deterrence
5. **Achieves competitive performance**: ≥95% detection, ≤5% false positives, <3s latency
6. **Reduces cost by 62%**: $960 vs $2500 for previous design

**Positioning**: "ROS2-Based Agricultural Perimeter Intelligence Platform with Behavior-Aware Intrusion Modeling"

**Not**: "Multi-sensor farm alarm system"
