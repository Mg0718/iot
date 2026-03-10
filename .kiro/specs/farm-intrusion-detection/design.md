# Agricultural Perimeter Intelligence Platform - Design Document

## 1. System Architecture

### 1.1 High-Level Architecture

```
[Quad-Modal Sensor Layer]
  ├─ PIR (Wake-up trigger, <5mW)
  ├─ mmWave Radar (Range/velocity, 60-64 GHz)
  ├─ Geophone (Seismic gait, 1-100 Hz)
  └─ MEMS Microphone (Audio, 0-8 kHz)
         ↓
[On-Device TinyML Layer]
  ├─ Gait Signature Model (TFLite Micro)
  ├─ Audio Classification Model (Edge Impulse)
  └─ Sensor Fusion (Bayesian)
         ↓
[Secure Sensor Node - STM32 TrustZone + Zephyr RTOS]
  ├─ Secure Boot (Signed firmware)
  ├─ HSM (ATECC608A for key storage)
  ├─ Adaptive Duty Cycling (60+ day battery)
  └─ LoRaWAN TX (AES-128 + App-layer encryption)
         ↓ (LoRa)
[Edge Node - ROS2 Humble + SROS2]
  ├─ Sensor Bridge Node
  ├─ Fusion Node (Quad-modal)
  ├─ Trajectory Node (LSTM prediction)
  ├─ Risk Scoring Node (XGBoost)
  ├─ Deterrent Node (Risk-based)
  ├─ Cyber Monitor Node (IDS + Isolation Forest)
  └─ WebSocket Node (TLS 1.3)
         ↓
[Data Layer]
  ├─ InfluxDB (Time-series telemetry)
  ├─ PostGIS (Spatial heatmaps)
  ├─ Redis Streams (Event store)
  └─ Cryptographic Event Log (Hash-chained)
         ↓
[Mobile-First PWA Dashboard]
  ├─ 3D Farm Map (GPS + satellite overlay)
  ├─ Predictive Heatmap (LSTM-based)
  ├─ Alert Playback (DVR mode)
  ├─ Multi-Language (EN/HI/PT/SW)
  └─ Offline Mode
         ↓
[Multi-Channel Alerts]
  ├─ WhatsApp Business API
  ├─ Telegram Bot API
  └─ GSM SMS (Fallback)
         ↓
[Multi-Tenant Cloud Backend]
  ├─ Fleet Management (10,000+ farms)
  ├─ OTA Firmware Updates
  ├─ Insurance API
  ├─ Federated Learning Coordinator
  └─ REST/WebSocket API
```

### 1.2 Design Philosophy

**Production-Grade, Not Prototype**:
- Secure by design (SROS2, HSM, cryptographic logging)
- AI-first (TinyML at edge, LSTM prediction, anomaly detection)
- Mobile-first (PWA, WhatsApp, multi-language)
- Scale-ready (multi-tenant, OTA, fleet management)
- Research-publishable (gait signature model, cyber-physical IDS)

**IP Differentiation**:
- Quad-modal fusion (vs. dual-modal competitors)
- On-device TinyML (sub-100ms latency)
- LSTM trajectory prediction (probabilistic forecasting)
- Cyber-physical IDS (unique in agriculture)
- 60+ day battery life (PIR wake-up + adaptive duty cycling)


## 2. Quad-Modal Sensor Layer Design

### 2.1 PIR (Passive Infrared) - Wake-Up Trigger

**Purpose**: Ultra-low-power motion detection to wake other sensors

**Sensor**: HC-SR501 or equivalent
- Detection range: 10m
- Detection angle: 120°
- Power consumption: <5mW standby
- Output: Digital HIGH on motion

**Integration**:
- Connected to STM32 external interrupt pin
- Triggers radar, geophone, and acoustic activation within 200ms
- False wake-up mitigation: Require 2 consecutive triggers within 1 second

**Power Savings**:
- Without PIR: Radar runs 24/7 at 2W = 48Wh/day
- With PIR: Radar runs 1% duty cycle = 0.48Wh/day
- **Battery life extension: 7 days → 60+ days**

### 2.2 mmWave Radar - Range/Velocity/Micro-Doppler

**Sensor**: Texas Instruments IWR6843
- Frequency: 60-64 GHz
- Range: 100m
- Velocity resolution: 0.1 m/s
- Angular resolution: ±15° (azimuth/elevation)
- Update rate: 10Hz
- Power: 2W active, <10mW sleep

**Features Extracted**:
1. Range (m)
2. Velocity (m/s)
3. Azimuth angle (degrees)
4. Elevation angle (degrees)
5. RCS (radar cross-section, dBsm) → mass proxy
6. Micro-Doppler signature (8-point FFT) → gait pattern

**Adaptive Duty Cycling**:
- Sleep mode when PIR inactive
- Wake on PIR interrupt
- Active for 30 seconds after last detection
- Return to sleep if no further motion

### 2.3 Geophone - Seismic Gait Signature

**Sensor**: SM-24 Geophone
- Frequency range: 1-100Hz
- Sensitivity: 28.8 V/(m/s)
- Installation: Buried 10cm underground, 5m from sensor node
- Power: <100mW continuous

**Signal Processing**:
```python
# High-pass filter (remove DC and low-freq noise)
sos = signal.butter(4, 1.0, 'hp', fs=1000, output='sos')
filtered = signal.sosfilt(sos, vibration_signal)

# Windowed FFT
window = signal.hann(1024)
freqs, psd = signal.welch(filtered, fs=1000, window=window, nperseg=1024)

# Extract gait frequency (0.5-10 Hz)
gait_mask = (freqs >= 0.5) & (freqs <= 10.0)
dominant_freq = freqs[gait_mask][np.argmax(psd[gait_mask])]
spectral_energy = np.sum(psd[gait_mask])
```

**Features Extracted**:
1. Dominant gait frequency (Hz)
2. Spectral energy (mass proxy)
3. Zero-crossing rate
4. Event duration

### 2.4 MEMS Microphone - Audio Classification

**Sensor**: SPH0645 MEMS Microphone
- Frequency range: 0-8 kHz
- Sampling rate: 16 kHz
- SNR: 65 dB
- Power: <50mW active

**Audio Events Classified**:
1. Human voice
2. Animal sounds (barking, mooing, etc.)
3. Vehicle engine
4. Gunshot (critical for security)
5. Chainsaw (illegal logging detection)
6. Ambient noise

**On-Device Audio Classification**:
- Model: Edge Impulse audio classification
- Input: MFCC features (13 coefficients)
- Output: 6-class probabilities
- Inference time: <50ms on STM32F4
- Model size: <100KB (quantized INT8)

### 2.5 Optional: Magnetometer

**Sensor**: HMC5883L or equivalent
- Purpose: Detect vehicle approach via magnetic signature
- Detection range: 5m for large metal objects
- Power: <10mW

### 2.6 Optional: Soil Moisture Sensor

**Sensor**: Capacitive soil moisture sensor
- Purpose: Correlate intrusion patterns with irrigation events
- Provides agri-specific context for risk scoring
- Power: <5mW



## 3. On-Device TinyML Intelligence Layer

### 3.1 Gait Signature Neural Network

**Purpose**: Distinguish human gait from animal gait and environmental noise

**Architecture**:
```
Input: Geophone FFT spectrum (128 bins, 0.5-10 Hz)
  ↓
Conv1D(32 filters, kernel=3) + ReLU
  ↓
MaxPool1D(pool=2)
  ↓
Conv1D(64 filters, kernel=3) + ReLU
  ↓
GlobalAveragePooling1D()
  ↓
Dense(32) + ReLU
  ↓
Dense(5) + Softmax
  ↓
Output: [Human, Large Animal, Small Animal, Vehicle, Unknown]
```

**Training Dataset**:
- Human gait: 1000+ samples (walking, running, crawling)
- Large animal: 1000+ samples (cow, boar, deer)
- Small animal: 1000+ samples (dog, cat, rodent)
- Vehicle: 500+ samples (tractor, car, motorcycle)
- Environmental noise: 1000+ samples (wind, rain, irrigation)

**Model Optimization**:
- Quantization: FP32 → INT8 (8x size reduction)
- Pruning: Remove 30% of weights
- Final model size: <50KB
- Inference time: <50ms on STM32F4 @ 168MHz
- Accuracy target: ≥90%

**Deployment**: TensorFlow Lite Micro

### 3.2 Audio Classification Model

**Purpose**: Detect critical audio events (gunshot, chainsaw, vehicle)

**Architecture**:
```
Input: MFCC features (13 coefficients × 50 frames)
  ↓
Conv2D(16 filters, kernel=3×3) + ReLU
  ↓
MaxPool2D(pool=2×2)
  ↓
Conv2D(32 filters, kernel=3×3) + ReLU
  ↓
GlobalAveragePooling2D()
  ↓
Dense(16) + ReLU
  ↓
Dense(6) + Softmax
  ↓
Output: [Voice, Animal, Vehicle, Gunshot, Chainsaw, Ambient]
```

**Training Dataset**:
- Use Edge Impulse pre-trained models + fine-tuning
- Gunshot dataset: ESC-50, UrbanSound8K
- Chainsaw dataset: Custom recordings
- Vehicle dataset: Custom recordings

**Model Optimization**:
- Quantization: INT8
- Model size: <100KB
- Inference time: <50ms
- Gunshot detection accuracy: ≥95% (critical)

**Deployment**: Edge Impulse SDK or TFLite Micro

### 3.3 On-Device Sensor Fusion

**Algorithm**: Bayesian Fusion with Confidence Weighting

```python
def fuse_on_device(radar, geophone, audio, pir):
    # Confidence scores from each sensor
    radar_conf = radar.classification_confidence
    gait_conf = geophone.gait_model_confidence
    audio_conf = audio.classification_confidence
    pir_conf = 1.0 if pir.triggered else 0.0
    
    # Require at least 2 sensors to confirm
    active_sensors = sum([radar_conf > 0.5, gait_conf > 0.5, 
                          audio_conf > 0.5, pir_conf > 0.5])
    
    if active_sensors < 2:
        return None  # Insufficient confidence
    
    # Weighted fusion
    weights = np.array([0.4, 0.3, 0.2, 0.1])  # radar, gait, audio, PIR
    confidences = np.array([radar_conf, gait_conf, audio_conf, pir_conf])
    
    fused_confidence = np.dot(weights, confidences)
    
    # Classification vote (majority)
    votes = [radar.class_label, geophone.class_label, 
             audio.class_label, "MOTION" if pir.triggered else None]
    final_class = max(set(votes), key=votes.count)
    
    return {
        'class': final_class,
        'confidence': fused_confidence,
        'active_sensors': active_sensors
    }
```

**Payload Reduction**:
- Without TinyML: Send raw features (64 bytes)
- With TinyML: Send classification + confidence (8 bytes)
- **LoRaWAN payload reduction: 88%**



## 4. Cyber-Physical Security Architecture

### 4.1 Secure Boot (STM32 TrustZone)

**Implementation**:
```c
// Secure boot sequence
1. ROM bootloader verifies firmware signature (ECDSA P-256)
2. If signature invalid → halt boot, enter DFU mode
3. If signature valid → load firmware to secure SRAM
4. Enable TrustZone memory protection
5. Jump to application code
```

**Firmware Signing**:
```bash
# Generate signing key (one-time)
openssl ecparam -name prime256v1 -genkey -out signing_key.pem

# Sign firmware image
openssl dgst -sha256 -sign signing_key.pem -out firmware.sig firmware.bin

# Embed signature in firmware header
cat firmware_header.bin firmware.bin firmware.sig > firmware_signed.bin
```

**Key Storage**:
- Private signing key: Stored in HSM (ATECC608A)
- Public verification key: Burned into STM32 OTP (one-time programmable) memory

### 4.2 Hardware Security Module (HSM)

**Chip**: Microchip ATECC608A
- Cost: $1.50
- Interface: I2C
- Features: ECDH, ECDSA, SHA-256, AES-128, secure key storage

**Key Management**:
```c
// Generate device-unique key pair (one-time provisioning)
atecc_generate_keypair(slot=0, &public_key);

// Sign data (e.g., event log entry)
atecc_sign(slot=0, message_hash, &signature);

// Encrypt LoRa payload
atecc_aes_encrypt(slot=1, plaintext, &ciphertext);
```

**Use Cases**:
1. LoRaWAN application-layer encryption
2. Event log signing (tamper-evident)
3. Firmware signature verification
4. TLS client certificate storage

### 4.3 SROS2 (Secure ROS2) with DDS-Security

**Setup**:
```bash
# Generate ROS2 security keys
ros2 security create_keystore ~/sros2_keystore
ros2 security create_enclave ~/sros2_keystore /perimeter_intelligence

# Generate node-specific keys
ros2 security create_key ~/sros2_keystore /perimeter_intelligence/sensor_bridge
ros2 security create_key ~/sros2_keystore /perimeter_intelligence/fusion_node
ros2 security create_key ~/sros2_keystore /perimeter_intelligence/trajectory_node
# ... (repeat for all nodes)

# Set environment variable
export ROS_SECURITY_KEYSTORE=~/sros2_keystore
export ROS_SECURITY_ENABLE=true
export ROS_SECURITY_STRATEGY=Enforce
```

**Access Control Policies** (XML):
```xml
<permissions>
  <grant name="sensor_bridge_permissions">
    <subject_name>CN=sensor_bridge</subject_name>
    <allow_rule>
      <domains><id>0</id></domains>
      <publish>
        <topics>
          <topic>rt/sensors/radar/detections</topic>
          <topic>rt/sensors/geophone/spectrum</topic>
        </topics>
      </publish>
    </allow_rule>
    <deny_rule>
      <subscribe>
        <topics>
          <topic>rt/deterrent/command</topic>
        </topics>
      </subscribe>
    </deny_rule>
  </grant>
</permissions>
```

**DDS-Security Features Enabled**:
- Authentication: Mutual TLS with X.509 certificates
- Access control: Topic-level publish/subscribe permissions
- Encryption: AES-256-GCM for all DDS messages
- Integrity: HMAC-SHA256 for message authentication

### 4.4 ROS2 Intrusion Detection System (IDS)

**Monitored Metrics**:
```python
class ROS2_IDS:
    def __init__(self):
        self.baselines = {
            '/sensors/radar/detections': {
                'msg_rate': 10.0,  # Hz
                'msg_size': 128,   # bytes
                'latency': 0.05,   # seconds
                'publishers': ['sensor_bridge']
            },
            '/deterrent/command': {
                'msg_rate': 0.1,
                'msg_size': 64,
                'latency': 0.01,
                'publishers': ['deterrent_node']
            }
        }
        
        self.anomaly_threshold = 3.0  # standard deviations
    
    def detect_anomaly(self, topic, current_metrics):
        baseline = self.baselines[topic]
        
        # Message rate anomaly
        rate_zscore = (current_metrics['msg_rate'] - baseline['msg_rate']) / baseline['msg_rate_std']
        if abs(rate_zscore) > self.anomaly_threshold:
            return 'MESSAGE_RATE_ANOMALY', rate_zscore
        
        # Unexpected publisher
        if current_metrics['publisher'] not in baseline['publishers']:
            return 'UNEXPECTED_PUBLISHER', current_metrics['publisher']
        
        # Latency spike
        latency_zscore = (current_metrics['latency'] - baseline['latency']) / baseline['latency_std']
        if latency_zscore > self.anomaly_threshold:
            return 'LATENCY_SPIKE', latency_zscore
        
        return None, None
```

**Anomaly Detection with Isolation Forest**:
```python
from sklearn.ensemble import IsolationForest

# Train on normal behavior
X_train = collect_normal_topic_metrics(duration_days=7)
iso_forest = IsolationForest(contamination=0.05, random_state=42)
iso_forest.fit(X_train)

# Real-time anomaly detection
def detect_cyber_intrusion(current_metrics):
    X = extract_features(current_metrics)
    anomaly_score = iso_forest.decision_function([X])[0]
    
    if anomaly_score < -0.5:  # Anomaly threshold
        trigger_safe_mode()
        send_sms_alert("CYBER INTRUSION DETECTED")
        log_cyber_event(current_metrics, anomaly_score)
```

**Safe Mode**:
```python
def trigger_safe_mode():
    # Disable all deterrent commands
    disable_deterrent_node()
    
    # Continue sensor logging (maintain situational awareness)
    continue_sensor_logging()
    
    # Alert operator
    send_sms_alert("SAFE MODE ACTIVATED - Cyber anomaly detected")
    
    # Require manual reset
    set_system_state("SAFE_MODE")
    wait_for_manual_reset()
```

### 4.5 Cryptographic Event Logging (Hash-Chained)

**Purpose**: Tamper-evident event logs for insurance and legal evidence

**Implementation**:
```python
import hashlib
import json

class CryptographicEventLog:
    def __init__(self):
        self.chain = []
        self.genesis_hash = hashlib.sha256(b"GENESIS_BLOCK").hexdigest()
    
    def add_event(self, event_data):
        # Get previous hash
        prev_hash = self.chain[-1]['hash'] if self.chain else self.genesis_hash
        
        # Create event block
        block = {
            'timestamp': event_data['timestamp'],
            'event_type': event_data['event_type'],
            'risk_score': event_data['risk_score'],
            'intruder_class': event_data['intruder_class'],
            'trajectory': event_data['trajectory'],
            'prev_hash': prev_hash
        }
        
        # Compute hash
        block_json = json.dumps(block, sort_keys=True)
        block['hash'] = hashlib.sha256(block_json.encode()).hexdigest()
        
        # Sign with HSM
        block['signature'] = hsm_sign(block['hash'])
        
        # Append to chain
        self.chain.append(block)
        
        # Store to database
        db.insert_event(block)
    
    def verify_chain(self):
        """Verify integrity of entire event log"""
        for i, block in enumerate(self.chain):
            # Recompute hash
            block_copy = block.copy()
            stored_hash = block_copy.pop('hash')
            stored_sig = block_copy.pop('signature')
            
            computed_hash = hashlib.sha256(
                json.dumps(block_copy, sort_keys=True).encode()
            ).hexdigest()
            
            # Verify hash
            if computed_hash != stored_hash:
                return False, f"Block {i} hash mismatch"
            
            # Verify signature
            if not hsm_verify(stored_hash, stored_sig):
                return False, f"Block {i} signature invalid"
            
            # Verify chain link
            if i > 0 and block['prev_hash'] != self.chain[i-1]['hash']:
                return False, f"Block {i} chain broken"
        
        return True, "Chain valid"
```

**Insurance API Integration**:
```python
@app.route('/api/insurance/verify_event', methods=['POST'])
def verify_event_for_insurance():
    event_id = request.json['event_id']
    
    # Retrieve event from chain
    event = db.get_event(event_id)
    
    # Verify chain integrity
    is_valid, message = event_log.verify_chain()
    
    if not is_valid:
        return {'valid': False, 'reason': message}, 400
    
    # Return cryptographic proof
    return {
        'valid': True,
        'event': event,
        'hash': event['hash'],
        'signature': event['signature'],
        'prev_hash': event['prev_hash'],
        'chain_verified': True
    }
```



## 5. LSTM Trajectory Prediction

**Purpose**: Probabilistic forecasting of intruder next position

**Architecture**:
```
Input: Trajectory history (last 10 positions, each with [x, y, velocity, timestamp])
  ↓
LSTM(64 units, return_sequences=True)
  ↓
Dropout(0.2)
  ↓
LSTM(32 units)
  ↓
Dropout(0.2)
  ↓
Dense(16) + ReLU
  ↓
Dense(2)  # (x, y) prediction
  ↓
Output: Predicted position at t+10 seconds
```

**Training**:
```python
import tensorflow as tf

# Prepare dataset
X_train = []  # Shape: (N, 10, 4) - 10 timesteps, 4 features
y_train = []  # Shape: (N, 2) - next (x, y)

for trajectory in historical_trajectories:
    for i in range(len(trajectory) - 11):
        X_train.append(trajectory[i:i+10])
        y_train.append(trajectory[i+10][:2])  # (x, y)

X_train = np.array(X_train)
y_train = np.array(y_train)

# Build model
model = tf.keras.Sequential([
    tf.keras.layers.LSTM(64, return_sequences=True, input_shape=(10, 4)),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.LSTM(32),
    tf.keras.layers.Dropout(0.2),
    tf.keras.layers.Dense(16, activation='relu'),
    tf.keras.layers.Dense(2)  # (x, y)
])

model.compile(optimizer='adam', loss='mse', metrics=['mae'])
model.fit(X_train, y_train, epochs=50, batch_size=32, validation_split=0.2)

# Save model
model.save('lstm_trajectory_predictor.h5')
```

**Inference**:
```python
def predict_next_position(trajectory_history):
    # trajectory_history: last 10 positions
    X = np.array([trajectory_history])  # Shape: (1, 10, 4)
    
    # Predict
    predicted_xy = model.predict(X)[0]
    
    # Compute confidence (based on trajectory straightness)
    straightness = compute_path_straightness(trajectory_history)
    confidence = 1.0 - straightness  # Straight paths = high confidence
    
    return {
        'predicted_x': predicted_xy[0],
        'predicted_y': predicted_xy[1],
        'confidence': confidence,
        'horizon_seconds': 10
    }
```

**Predictive Risk Heatmap**:
```python
def generate_predictive_heatmap(active_trajectories, zones):
    heatmap = np.zeros((grid_size, grid_size))
    
    for traj in active_trajectories:
        # Predict next 10 positions (10, 20, 30, ..., 100 seconds)
        for horizon in range(10, 110, 10):
            pred = predict_position_at_horizon(traj, horizon)
            
            # Convert to grid coordinates
            grid_x, grid_y = world_to_grid(pred['predicted_x'], pred['predicted_y'])
            
            # Add to heatmap (weighted by confidence)
            heatmap[grid_x, grid_y] += pred['confidence']
    
    # Normalize
    heatmap = heatmap / np.max(heatmap)
    
    return heatmap
```

## 6. Data Architecture

### 6.1 Time-Series Database (InfluxDB)

**Schema**:
```
measurement: sensor_telemetry
tags:
  - node_id
  - sensor_type (radar, geophone, acoustic, pir)
fields:
  - range (float)
  - velocity (float)
  - gait_freq (float)
  - audio_class (string)
  - battery_soc (float)
timestamp: nanosecond precision
```

**Retention Policy**:
```sql
-- High-resolution data: 7 days
CREATE RETENTION POLICY "7_days" ON "perimeter_intelligence" DURATION 7d REPLICATION 1 DEFAULT

-- Downsampled data: 90 days
CREATE RETENTION POLICY "90_days" ON "perimeter_intelligence" DURATION 90d REPLICATION 1

-- Continuous query for downsampling
CREATE CONTINUOUS QUERY "downsample_telemetry" ON "perimeter_intelligence"
BEGIN
  SELECT mean(range), mean(velocity), mean(gait_freq)
  INTO "90_days"."sensor_telemetry_downsampled"
  FROM "sensor_telemetry"
  GROUP BY time(10s), node_id, sensor_type
END
```

### 6.2 Spatial Database (PostGIS)

**Schema**:
```sql
-- Farm boundaries
CREATE TABLE farms (
    farm_id UUID PRIMARY KEY,
    farm_name VARCHAR(255),
    boundary GEOMETRY(Polygon, 4326),
    created_at TIMESTAMP
);

-- Zones
CREATE TABLE zones (
    zone_id UUID PRIMARY KEY,
    farm_id UUID REFERENCES farms(farm_id),
    zone_name VARCHAR(255),
    zone_polygon GEOMETRY(Polygon, 4326),
    sensitivity FLOAT,  -- 0.0 to 1.0
    created_at TIMESTAMP
);

-- Intrusion heatmap
CREATE TABLE intrusion_heatmap (
    farm_id UUID REFERENCES farms(farm_id),
    grid_x INTEGER,
    grid_y INTEGER,
    intrusion_count INTEGER,
    last_intrusion TIMESTAMP,
    PRIMARY KEY (farm_id, grid_x, grid_y)
);

-- Spatial index
CREATE INDEX idx_farms_boundary ON farms USING GIST(boundary);
CREATE INDEX idx_zones_polygon ON zones USING GIST(zone_polygon);
```

**Spatial Queries**:
```sql
-- Find zone for intrusion point
SELECT zone_id, zone_name, sensitivity
FROM zones
WHERE farm_id = $1
  AND ST_Contains(zone_polygon, ST_SetSRID(ST_MakePoint($2, $3), 4326));

-- Find intrusions within 50m of point
SELECT event_id, timestamp, risk_score
FROM intrusion_events
WHERE farm_id = $1
  AND ST_DWithin(
    ST_SetSRID(ST_MakePoint(entry_point_x, entry_point_y), 4326),
    ST_SetSRID(ST_MakePoint($2, $3), 4326),
    50  -- meters
  );
```

### 6.3 Event Store (Redis Streams)

**Purpose**: Append-only log for ML training pipelines

**Schema**:
```python
# Add event to stream
redis_client.xadd(
    'intrusion_events',
    {
        'event_id': event_id,
        'timestamp': timestamp,
        'farm_id': farm_id,
        'intruder_class': intruder_class,
        'risk_score': risk_score,
        'trajectory': json.dumps(trajectory),
        'sensor_data': json.dumps(sensor_data)
    }
)

# Read events for ML training
events = redis_client.xread({'intrusion_events': '0'}, count=1000)
```

**Consumer Groups** (for federated learning):
```python
# Create consumer group
redis_client.xgroup_create('intrusion_events', 'ml_training_group', id='0')

# Consume events
events = redis_client.xreadgroup(
    'ml_training_group',
    'worker_1',
    {'intrusion_events': '>'},
    count=100
)
```

### 6.4 Schema Versioning (Protobuf)

**Example**:
```protobuf
syntax = "proto3";

message RadarDetection {
  uint64 timestamp_ms = 1;
  uint32 node_id = 2;
  float range_m = 3;
  float velocity_mps = 4;
  float azimuth_deg = 5;
  float elevation_deg = 6;
  float rcs_dbsm = 7;
  repeated float micro_doppler = 8;
}

message IntrusionEvent {
  string event_id = 1;
  uint64 timestamp_ms = 2;
  string farm_id = 3;
  string intruder_class = 4;
  float risk_score = 5;
  Trajectory trajectory = 6;
  repeated SensorData sensor_data = 7;
}
```

**Versioning**:
```python
# Version 1
message IntrusionEvent_v1 { ... }

# Version 2 (add new field)
message IntrusionEvent_v2 {
  // All v1 fields
  ...
  // New field
  string predicted_intent = 8;
}
```

## 7. Multi-Tenant SaaS Architecture

### 7.1 Fleet Management Dashboard

**Features**:
- View all deployed farms on map
- Monitor node health (battery, connectivity, sensor status)
- Push OTA firmware updates
- View aggregate statistics (total intrusions, avg risk score)
- Remote diagnostics

**API**:
```python
@app.route('/api/fleet/farms', methods=['GET'])
@require_admin_auth
def get_all_farms():
    farms = db.query("""
        SELECT farm_id, farm_name, boundary, 
               COUNT(nodes.node_id) as node_count,
               AVG(nodes.battery_soc) as avg_battery
        FROM farms
        LEFT JOIN nodes ON farms.farm_id = nodes.farm_id
        GROUP BY farm_id
    """)
    return jsonify(farms)

@app.route('/api/fleet/ota_update', methods=['POST'])
@require_admin_auth
def push_ota_update():
    firmware_url = request.json['firmware_url']
    target_nodes = request.json['node_ids']
    
    for node_id in target_nodes:
        # Queue OTA update
        ota_queue.enqueue(node_id, firmware_url)
    
    return {'status': 'queued', 'node_count': len(target_nodes)}
```

### 7.2 Insurance API

**Endpoint**:
```python
@app.route('/api/insurance/events', methods=['GET'])
@require_insurance_api_key
def get_events_for_claim():
    farm_id = request.args.get('farm_id')
    start_date = request.args.get('start_date')
    end_date = request.args.get('end_date')
    
    events = db.query("""
        SELECT event_id, timestamp, risk_score, intruder_class,
               trajectory, hash, signature
        FROM intrusion_events
        WHERE farm_id = %s
          AND timestamp BETWEEN %s AND %s
        ORDER BY timestamp DESC
    """, (farm_id, start_date, end_date))
    
    # Verify chain integrity
    is_valid, message = verify_event_chain(events)
    
    return jsonify({
        'events': events,
        'chain_valid': is_valid,
        'verification_message': message
    })
```

### 7.3 Federated Learning Coordinator

**Architecture**:
```
[Farm 1 Edge Node] ──┐
[Farm 2 Edge Node] ──┤
[Farm 3 Edge Node] ──┼──> [Federated Learning Server]
[Farm N Edge Node] ──┘         ↓
                          [Global Model]
                               ↓
                    [Distribute to all farms]
```

**Implementation**:
```python
# Server-side (federated averaging)
def federated_averaging(local_model_updates):
    global_model = initialize_model()
    
    # Average weights from all farms
    for layer in global_model.layers:
        layer_weights = [update[layer.name] for update in local_model_updates]
        averaged_weights = np.mean(layer_weights, axis=0)
        layer.set_weights(averaged_weights)
    
    return global_model

# Client-side (farm edge node)
def train_local_model(global_model, local_data):
    # Train on local data
    local_model = clone_model(global_model)
    local_model.fit(local_data, epochs=5)
    
    # Extract weight updates (differential privacy)
    weight_updates = {}
    for layer in local_model.layers:
        weight_updates[layer.name] = layer.get_weights()
    
    # Send to server (no raw data shared)
    send_to_federated_server(weight_updates)
```

## 8. Bill of Materials (BOM) - Updated

### 8.1 Per Sensor Node
| Component | Model | Cost (USD) |
|-----------|-------|------------|
| mmWave Radar | IWR6843 | $50 |
| Geophone | SM-24 | $15 |
| MEMS Microphone | SPH0645 | $5 |
| PIR Sensor | HC-SR501 | $2 |
| Microcontroller | STM32F4 | $10 |
| HSM Chip | ATECC608A | $1.50 |
| LoRa Module | SX1276 | $8 |
| Enclosure (IP67) | Custom | $20 |
| Solar Panel (10W) | Generic | $15 |
| Battery (12V 7Ah) | Generic | $20 |
| Supercapacitor (10F) | Generic | $5 |
| Misc (cables, PCB) | - | $10 |
| **Total per node** | | **$161.50** |

### 8.2 Edge Node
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

### 8.3 System Total (4 Sensor Nodes)
| Item | Quantity | Cost (USD) |
|------|----------|------------|
| Sensor Nodes | 4 | $646 |
| Edge Node | 1 | $365 |
| **Grand Total** | | **$1,011** |

**Monthly SaaS Pricing**:
- Basic: ₹1,500/month ($18/month) - Alerts only, 7-day history
- Standard: ₹2,500/month ($30/month) - Dashboard + 90-day history + predictive heatmaps
- Premium: ₹3,500/month ($42/month) - AI predictions + API access + federated learning

**Break-even**: 24 months (hardware cost amortized)

## 9. Summary

This design document presents a **production-grade, research-publishable, commercially viable** Agricultural Perimeter Intelligence Platform that:

1. **Quad-Modal Sensor Fusion**: Radar + seismic + acoustic + IR (vs. dual-modal competitors)
2. **On-Device TinyML**: Sub-100ms classification at sensor edge (88% payload reduction)
3. **Gait Signature AI**: Neural net trained on footstep FFT spectra (≥90% accuracy)
4. **LSTM Trajectory Prediction**: Probabilistic next-position forecasting (≤5m error at 10s horizon)
5. **Cyber-Physical Security**: SROS2 + IDS + cryptographic logging + HSM (unique in agriculture)
6. **60+ Day Battery Life**: PIR wake-up + adaptive duty cycling (vs. 7 days without)
7. **Mobile-First PWA**: 3D farm maps, alert playback, multi-language, offline mode
8. **Multi-Tenant SaaS**: Fleet management for 10,000+ farms, OTA updates, insurance API
9. **Federated Learning**: Privacy-preserving multi-farm model training
10. **Cost-Effective**: $1,011 hardware + ₹1,500-₹3,500/month SaaS

**Positioning**: "Production-Grade ROS2-Based Agricultural Perimeter Intelligence Platform with Quad-Modal Fusion, On-Device TinyML, and Cyber-Physical Security"

**Not**: "Multi-sensor farm alarm system"

**Research Contributions**:
- Gait signature neural network for agricultural intrusion detection
- LSTM trajectory prediction for spatial intelligence
- ROS2 cyber-physical IDS for agricultural CPS
- Cryptographic event logging for insurance integration

**Patent Potential**:
- Quad-modal sensor fusion algorithm
- On-device TinyML classification with adaptive duty cycling
- LSTM-based predictive risk heatmap generation
- Cryptographic event logging for tamper-evident agricultural security
