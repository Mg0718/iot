# Agricultural Perimeter Intelligence Platform - Requirements

## 1. Overview

### 1.1 Purpose
The Agricultural Perimeter Intelligence Platform is a ROS2-based spatial intrusion intelligence system that:
- Detects and tracks intruder movement using radar-geophone fusion
- Models intrusion behavior through trajectory analysis and pattern recognition
- Predicts intrusion risk using spatial intelligence and historical patterns
- Executes risk-scored deterrent escalation strategies
- Monitors both physical and cyber intrusion vectors in the ROS2 CPS
- Provides real-time spatial intelligence via web dashboard
- Operates reliably in rural outdoor environments with 24/7 capability

### 1.2 Scope
The system encompasses:
- Field-deployed sensor nodes (mmWave radar + geophone)
- Microcontroller-based sensor nodes running Zephyr RTOS
- Edge processing unit running ROS2 Humble with cyber-physical monitoring
- Trajectory modeling and risk scoring engine
- Spatial intelligence dashboard with heatmap analytics
- Behavior-aware deterrence subsystem
- LoRaWAN/GSM communication infrastructure

### 1.3 Differentiation from Prior Art
This platform differs from existing farm intrusion systems by:
- **Spatial Intelligence Focus**: Trajectory-based risk modeling vs. simple detection
- **Minimal Sensor Efficiency**: Radar + geophone fusion (no camera/LiDAR dependency)
- **Behavior Modeling**: Path analysis, pause detection, repeated pattern recognition
- **Cyber-Physical Fusion**: ROS2 anomaly detection integrated with physical intrusion
- **Risk-Scored Deterrence**: Dynamic escalation based on behavior, not fixed triggers

## 2. User Stories

### 2.1 Spatial Intelligence Monitoring
**As a** farmer  
**I want to** understand intrusion patterns and behavior (not just detect presence)  
**So that** I can identify vulnerable zones and predict future intrusions

### 2.2 Behavior-Based Risk Assessment
**As a** farmer  
**I want the** system to assess intrusion risk based on trajectory, speed, and historical patterns  
**So that** I receive alerts proportional to actual threat level (not false alarms)

### 2.3 Trajectory and Pattern Analysis
**As a** farmer  
**I want to** see intrusion vectors, pause locations, and repeated routes  
**So that** I can understand intruder intent (passing through vs. targeting crops)

### 2.4 Intelligent Deterrence
**As a** farmer  
**I want** deterrent actions to escalate based on risk score  
**So that** low-risk events are logged silently while high-risk events trigger immediate response

### 2.5 Spatial Intelligence Dashboard
**As a** farmer  
**I want to** view intrusion heatmaps, trajectory trails, and zone risk scores  
**So that** I can make data-driven decisions about perimeter defense

## 3. Acceptance Criteria

### 3.1 Motion Detection and Ranging
- **AC 3.1.1**: System shall detect moving objects within 100 meter range using mmWave radar
- **AC 3.1.2**: System shall extract range, velocity, and micro-Doppler signature from radar data
- **AC 3.1.3**: System shall operate in complete darkness and adverse weather (rain, fog, dust)
- **AC 3.1.4**: System shall achieve ≥95% detection rate for human-sized objects
- **AC 3.1.5**: System shall achieve ≤5% false positive rate

### 3.2 Ground Vibration Sensing
- **AC 3.2.1**: System shall detect footstep vibrations using geophone sensors
- **AC 3.2.2**: System shall extract gait frequency and mass inference from vibration spectrum
- **AC 3.2.3**: System shall filter out baseline noise (wind, tractor, irrigation)
- **AC 3.2.4**: System shall correlate vibration events with radar detections within 2 seconds

### 3.3 Sensor Fusion
- **AC 3.3.1**: System shall fuse radar and geophone data to classify intruder type
- **AC 3.3.2**: Classification categories shall include: Human, Large Animal, Small Animal, Vehicle, Unknown
- **AC 3.3.3**: System shall extract composite features: mass estimate, velocity, gait pattern
- **AC 3.3.4**: Fusion decision shall be made within 2 seconds of detection

### 3.4 Trajectory Modeling
- **AC 3.4.1**: System shall track intruder position at minimum 2Hz update rate
- **AC 3.4.2**: System shall compute intrusion vector (entry angle, direction, speed profile)
- **AC 3.4.3**: System shall detect pause behavior (stationary periods > 3 seconds)
- **AC 3.4.4**: System shall identify repeated routes (same path within 5m tolerance)
- **AC 3.4.5**: System shall predict likely next direction based on trajectory history

### 3.5 Risk Scoring Engine
- **AC 3.5.1**: System shall compute risk score based on: mass, velocity, path history, time of day, zone sensitivity
- **AC 3.5.2**: Risk score shall be normalized to range [0.0, 1.0]
- **AC 3.5.3**: System shall classify risk levels: Silent (0.0-0.3), Low (0.3-0.5), Medium (0.5-0.7), High (0.7-0.9), Critical (0.9-1.0)
- **AC 3.5.4**: Risk score shall update in real-time as trajectory evolves

### 3.6 Spatial Intelligence
- **AC 3.6.1**: System shall maintain intrusion heatmap with 5m grid resolution
- **AC 3.6.2**: System shall store historical intrusion data for minimum 90 days
- **AC 3.6.3**: System shall identify high-risk zones (>10 intrusions per week)
- **AC 3.6.4**: System shall detect pattern changes (new routes, time shifts)

### 3.7 Behavior-Aware Deterrence
- **AC 3.7.1**: System shall execute deterrent actions based on risk score (not fixed triggers)
- **AC 3.7.2**: Silent risk (0.0-0.3): Log only, no deterrent
- **AC 3.7.3**: Low risk (0.3-0.5): Directional light sweep
- **AC 3.7.4**: Medium risk (0.5-0.7): Light + brief siren pulse
- **AC 3.7.5**: High risk (0.7-0.9): Continuous siren + SMS alert
- **AC 3.7.6**: Critical risk (0.9-1.0): Full deterrent + community alert
- **AC 3.7.7**: Deterrent activation shall occur within 500ms of risk score update

### 3.8 Alerting System
- **AC 3.8.1**: System shall send SMS alert within 5 seconds for high/critical risk events
- **AC 3.8.2**: Alert messages shall include: timestamp, risk score, intruder type, location, trajectory vector
- **AC 3.8.3**: System shall log all intrusion events with full trajectory data
- **AC 3.8.4**: System shall support GSM SMS as backup when network unavailable

### 3.9 Dashboard Visualization
- **AC 3.9.1**: Dashboard shall display intrusion heatmap with color-coded risk zones
- **AC 3.9.2**: Dashboard shall show real-time trajectory trails with velocity vectors
- **AC 3.9.3**: Dashboard shall render intrusion vector (entry angle, direction)
- **AC 3.9.4**: Dashboard shall display current risk score and level
- **AC 3.9.5**: Dashboard shall show event log with filtering by risk level, type, date
- **AC 3.9.6**: Dashboard shall display system status (sensor health, battery, connectivity, cyber status)

### 3.10 ROS2 Cyber-Physical Monitoring
- **AC 3.10.1**: System shall monitor ROS2 topic activity for anomalies (flooding, spoofing, latency spikes)
- **AC 3.10.2**: System shall detect unusual patterns in /radar/detections, /geophone/spectrum, /deterrent/command topics
- **AC 3.10.3**: System shall enter safe mode if cyber anomaly detected (disable deterrents, continue logging)
- **AC 3.10.4**: System shall alert operator of cyber intrusion attempts via SMS

### 3.11 Environmental Operation
- **AC 3.11.1**: System shall operate in temperature range -5°C to 50°C
- **AC 3.11.2**: Sensor enclosures shall meet IP66/IP67 weatherproof rating
- **AC 3.11.3**: System shall operate on solar + battery with 24h uptime target
- **AC 3.11.4**: System shall handle dust, rain, fog, and wind conditions without degradation

### 3.12 Communication
- **AC 3.12.1**: Primary communication shall use LoRaWAN for multi-node deployment
- **AC 3.12.2**: System shall support WebSocket for real-time data streaming to dashboard
- **AC 3.12.3**: System shall fall back to GSM SMS when network unavailable
- **AC 3.12.4**: WebSocket shall transmit: RADAR (detections), TRAJ (trajectory), RISK (score), HEATMAP (zone data)

### 3.13 System Architecture
- **AC 3.13.1**: Sensor nodes shall run Zephyr RTOS on STM32/ESP32 platform
- **AC 3.13.2**: Edge node shall run ROS2 Humble on Raspberry Pi 4
- **AC 3.13.3**: System shall support expandable multi-node architecture (up to 16 nodes)
- **AC 3.13.4**: System shall implement distributed trajectory tracking across nodes

## 4. Constraints

### 4.1 Technical Constraints
- Must use ROS2 Humble for edge processing
- Must support offline operation with SMS fallback
- Must operate on limited power budget (solar + battery)
- Must handle rural network connectivity limitations
- Must avoid patent-crowded spaces (ultrasonic deterrents, drone-based systems, camera-only detection)

### 4.2 Safety Constraints
- No lethal deterrent mechanisms permitted
- Must comply with wildlife protection regulations
- Must not cause harm to animals or humans
- Deterrents must be non-invasive and reversible

### 4.3 Environmental Constraints
- Must withstand outdoor agricultural environment
- Must operate in extreme temperature variations
- Must resist dust, moisture, and UV exposure
- Must function in zero-visibility conditions (fog, darkness)

### 4.4 IP and Differentiation Constraints
- Must differentiate from existing multi-sensor perimeter patents
- Must avoid direct overlap with ADPS (drone-centric agricultural detection)
- Must avoid ultrasonic-only deterrent mechanisms (patented)
- Must focus on trajectory intelligence and behavior modeling (white space)

## 5. Dependencies

### 5.1 Hardware Dependencies
- mmWave radar module (IWR6843 or equivalent)
- Geophone vibration sensor (SM-24 or equivalent)
- STM32/ESP32 microcontroller
- Raspberry Pi 4 (4GB minimum)
- GSM module (SIM800L or equivalent)
- LoRa transceiver module (SX1276 or equivalent)
- Solar panel (50W) and battery (12V 100Ah)
- Deterrent hardware (siren, LED floodlight, directional light)

### 5.2 Software Dependencies
- Zephyr RTOS for sensor nodes
- ROS2 Humble for edge processing
- WebSocket server implementation
- Frontend dashboard framework (React + TypeScript)
- Signal processing libraries (FFT, filtering)
- Machine learning library (scikit-learn for risk scoring)

## 6. Performance Targets

### 6.1 Detection Performance
- Human detection rate: ≥95%
- False positive rate: ≤5%
- Detection range: ≥100m (radar)
- Vibration detection range: ≥20m (geophone)

### 6.2 Latency Targets
- Detection to fusion: <1 second
- Fusion to risk score: <1 second
- Risk score to deterrent: <500ms
- Alert to SMS: <5 seconds
- Dashboard update rate: ≥2Hz

### 6.3 Reliability Targets
- System uptime: ≥99% (24h operation)
- Sensor node battery life: ≥7 days (no solar)
- Edge node battery life: ≥24 hours (no solar)
- Data retention: ≥90 days

## 7. Future Enhancements

### 7.1 Planned Features (Phase 2)
- Federated learning across multiple farms
- Cloud-based intrusion analytics and pattern sharing
- Mobile app (iOS/Android) for remote monitoring
- Advanced ML models for behavior prediction
- Integration with government agricultural monitoring APIs

### 7.2 Research Directions (Phase 3)
- Multi-farm collaborative threat intelligence
- Seasonal pattern adaptation algorithms
- Integration with precision agriculture platforms
- Edge AI optimization with TensorRT
- Mesh network topology for large-scale deployments
