# Agricultural Perimeter Intelligence Platform - Requirements

## 1. Overview

### 1.1 Purpose
The Agricultural Perimeter Intelligence Platform is a production-grade, ROS2-based spatial intrusion intelligence system that:
- Detects and tracks intruders using quad-modal sensor fusion (radar + seismic + acoustic + IR)
- Performs on-device TinyML classification at the sensor edge
- Models intrusion behavior through trajectory analysis and LSTM prediction
- Predicts intrusion risk using AI-driven spatial intelligence
- Executes risk-scored deterrent escalation strategies
- Monitors both physical and cyber intrusion vectors with SROS2 security
- Provides real-time spatial intelligence via mobile-first PWA dashboard
- Operates reliably in rural outdoor environments with 60+ day battery life
- Scales to multi-tenant cloud deployment with fleet management

### 1.2 Scope
The system encompasses:
- **Sensor Layer**: Quad-modal field nodes (mmWave radar + geophone + acoustic + PIR)
- **Edge Intelligence**: On-device TinyML inference (TensorFlow Lite Micro)
- **Microcontroller Layer**: Secure sensor nodes (STM32 TrustZone + Zephyr RTOS)
- **Edge Processing**: ROS2 Humble with SROS2 security and DDS-Security
- **AI/ML Layer**: Gait signature models, LSTM trajectory prediction, anomaly detection
- **Data Layer**: Time-series (InfluxDB), spatial (PostGIS), event store (Redis Streams)
- **Cyber-Physical Security**: IDS for ROS2, cryptographic event logging, HSM key storage
- **Dashboard**: Mobile-first PWA with 3D farm maps, alert playback, predictive heatmaps
- **Communication**: LoRaWAN (regional compliance), GSM, WhatsApp/Telegram integration
- **Business Layer**: Multi-tenant SaaS, insurance API, OTA fleet management

### 1.3 Differentiation from Prior Art
This platform differs from existing farm intrusion systems by:
- **Quad-Modal Sensor Fusion**: Radar + seismic + acoustic + IR (vs. dual-modal competitors)
- **On-Device TinyML**: Classification at sensor edge (sub-100ms latency)
- **Gait Signature AI**: Neural net trained on footstep FFT spectra (publishable research)
- **LSTM Trajectory Prediction**: Probabilistic next-position forecasting
- **Cyber-Physical Security**: SROS2 + IDS + cryptographic logging (unique in agriculture)
- **Spatial Intelligence**: Predictive risk heatmaps, not just historical
- **60+ Day Battery Life**: PIR wake-up + adaptive duty cycling
- **Multi-Tenant SaaS**: Fleet management for thousands of farms
- **Insurance Integration**: Direct API for claim adjudication


## 2. User Stories

### 2.1 Farmer - Spatial Intelligence
**As a** farmer  
**I want to** view predictive risk heatmaps showing where intrusions are likely tonight  
**So that** I can proactively patrol high-risk zones before incidents occur

### 2.2 Farmer - Mobile-First Access
**As a** farmer  
**I want to** receive WhatsApp alerts and view the dashboard on my Android phone  
**So that** I can monitor my farm from anywhere without a computer

### 2.3 Farmer - Event Playback
**As a** farmer  
**I want to** replay past intrusion events as animated trajectory trails  
**So that** I can understand intruder behavior and file insurance claims with evidence

### 2.4 Farmer - Multi-Language Support
**As a** farmer in India/Brazil/Kenya  
**I want the** dashboard in Hindi/Portuguese/Swahili  
**So that** I can use the system in my native language

### 2.5 Farmer - Affordable Access
**As a** smallholder farmer  
**I want to** lease the system monthly (₹1,500-₹3,000/month)  
**So that** I can afford it without large upfront capital expenditure

### 2.6 Insurance Company - Data Integration
**As an** agricultural insurance provider  
**I want to** access intrusion event logs via API  
**So that** I can automate claim adjudication and reduce fraud

### 2.7 Agri-Cooperative - Fleet Management
**As an** agricultural cooperative manager  
**I want to** monitor 100+ farms from a single dashboard  
**So that** I can provide security services to member farmers

### 2.8 System Administrator - OTA Updates
**As a** system administrator  
**I want to** push firmware updates to all deployed nodes remotely  
**So that** I can fix bugs and add features without physical site visits

### 2.9 Security Analyst - Cyber Monitoring
**As a** security analyst  
**I want to** detect ROS2 topic injection and anomalous message patterns  
**So that** I can prevent cyber attacks on the agricultural CPS

### 2.10 Researcher - Federated Learning
**As a** machine learning researcher  
**I want to** train models across multiple farms without sharing raw data  
**So that** I can improve detection accuracy while preserving privacy


## 3. Acceptance Criteria

### 3.1 Quad-Modal Sensor Detection

#### 3.1.1 mmWave Radar
- **AC 3.1.1.1**: System shall detect moving objects within 100m range using 60-64 GHz mmWave radar
- **AC 3.1.1.2**: System shall extract range, velocity, azimuth, elevation, RCS, and micro-Doppler signature
- **AC 3.1.1.3**: Radar shall operate in complete darkness and adverse weather (rain, fog, dust)
- **AC 3.1.1.4**: Radar shall enter sleep mode when PIR inactive (adaptive duty cycling)

#### 3.1.2 Geophone (Seismic)
- **AC 3.1.2.1**: System shall detect footstep vibrations using geophone sensors buried 10cm underground
- **AC 3.1.2.2**: System shall extract gait frequency (0.5-10 Hz) and spectral energy from vibration spectrum
- **AC 3.1.2.3**: System shall filter out baseline noise (wind, irrigation, tractor) using adaptive thresholds
- **AC 3.1.2.4**: System shall correlate vibration events with radar detections within 2 seconds

#### 3.1.3 Acoustic Sensor
- **AC 3.1.3.1**: System shall capture audio using MEMS microphone (0-8 kHz range)
- **AC 3.1.3.2**: System shall classify audio events: human voice, animal sounds, vehicle engine, gunshot, chainsaw
- **AC 3.1.3.3**: System shall extract MFCC features for audio classification
- **AC 3.1.3.4**: System shall run audio classification on-device using TinyML model

#### 3.1.4 PIR (Passive Infrared)
- **AC 3.1.4.1**: System shall use PIR as ultra-low-power wake-up trigger
- **AC 3.1.4.2**: PIR detection shall activate radar, geophone, and acoustic sensors within 200ms
- **AC 3.1.4.3**: PIR shall consume <5mW in standby mode
- **AC 3.1.4.4**: PIR false wake-up rate shall be <2% (ignore wind-blown vegetation)

#### 3.1.5 Optional: Magnetometer
- **AC 3.1.5.1**: System shall detect vehicle approach via magnetic signature (optional sensor)
- **AC 3.1.5.2**: System shall detect buried metal objects (fence-cutting tools) within 5m range

#### 3.1.6 Optional: Soil Moisture Sensor
- **AC 3.1.6.1**: System shall correlate intrusion patterns with crop cycles and irrigation events
- **AC 3.1.6.2**: System shall provide agri-specific context for risk scoring

### 3.2 On-Device TinyML Intelligence

#### 3.2.1 Edge Inference
- **AC 3.2.1.1**: System shall run TensorFlow Lite Micro models on STM32/ESP32 sensor nodes
- **AC 3.2.1.2**: On-device classification latency shall be <100ms
- **AC 3.2.1.3**: On-device model shall classify: Human, Large Animal, Small Animal, Vehicle, Unknown
- **AC 3.2.1.4**: On-device inference shall reduce LoRaWAN payload by 80% (send classification, not raw features)

#### 3.2.2 Gait Signature Model
- **AC 3.2.2.1**: System shall train neural network on footstep FFT spectra dataset (≥1000 samples per class)
- **AC 3.2.2.2**: Gait model shall distinguish human gait (1-2 Hz) from animal gait (2-8 Hz) with ≥90% accuracy
- **AC 3.2.2.3**: Gait model shall be quantized to INT8 for TFLite Micro deployment
- **AC 3.2.2.4**: Gait model shall run at <50ms inference time on STM32F4

#### 3.2.3 Audio Classification Model
- **AC 3.2.3.1**: System shall train audio classification model on environmental sounds dataset
- **AC 3.2.3.2**: Audio model shall detect gunshots with ≥95% accuracy (critical for security)
- **AC 3.2.3.3**: Audio model shall detect chainsaw sounds with ≥90% accuracy (illegal logging detection)
- **AC 3.2.3.4**: Audio model shall be deployed using Edge Impulse or TFLite Micro

### 3.3 Quad-Modal Sensor Fusion

- **AC 3.3.1**: System shall fuse radar + geophone + acoustic + PIR data using Bayesian fusion
- **AC 3.3.2**: Fusion shall require ≥2 sensor modalities to confirm detection (reduce false positives)
- **AC 3.3.3**: Fusion confidence score shall be in range [0.0, 1.0]
- **AC 3.3.4**: Fusion decision shall be made within 2 seconds of initial detection
- **AC 3.3.5**: System shall achieve ≥95% detection rate for human intruders
- **AC 3.3.6**: System shall achieve ≤5% false positive rate

### 3.4 LSTM Trajectory Prediction

- **AC 3.4.1**: System shall track intruder position at minimum 2Hz update rate
- **AC 3.4.2**: System shall train LSTM model on historical trajectory dataset (≥500 trajectories)
- **AC 3.4.3**: LSTM shall predict next position (x, y) with ≤5m error at 10-second horizon
- **AC 3.4.4**: LSTM shall output probabilistic prediction with confidence intervals
- **AC 3.4.5**: System shall detect pause behavior (stationary >3 seconds)
- **AC 3.4.6**: System shall compute path straightness metric [0.0, 1.0]
- **AC 3.4.7**: System shall infer intent: PASSING_THROUGH, TARGETING, EXPLORING

### 3.5 AI-Driven Risk Scoring

- **AC 3.5.1**: System shall compute risk score using trained ML model (Random Forest or XGBoost)
- **AC 3.5.2**: Risk model shall incorporate: mass, velocity, pause count, path straightness, time, zone, historical patterns
- **AC 3.5.3**: Risk score shall be normalized to [0.0, 1.0]
- **AC 3.5.4**: Risk levels: SILENT (0.0-0.3), LOW (0.3-0.5), MEDIUM (0.5-0.7), HIGH (0.7-0.9), CRITICAL (0.9-1.0)
- **AC 3.5.5**: System shall generate predictive risk heatmap for next 12 hours
- **AC 3.5.6**: Predictive heatmap shall be updated every 1 hour

### 3.6 Anomaly Detection (Cyber Layer)

- **AC 3.6.1**: System shall run Isolation Forest or Autoencoder on ROS2 topic activity
- **AC 3.6.2**: Anomaly detection shall identify: message rate spikes, unexpected publishers, latency anomalies
- **AC 3.6.3**: Anomaly score threshold shall be configurable (default: 3 standard deviations)
- **AC 3.6.4**: System shall enter safe mode on cyber anomaly detection

### 3.7 Behavior-Aware Deterrence

- **AC 3.7.1**: System shall execute deterrent actions based on risk score (not fixed triggers)
- **AC 3.7.2**: SILENT (0.0-0.3): Log only, no deterrent
- **AC 3.7.3**: LOW (0.3-0.5): Directional light sweep
- **AC 3.7.4**: MEDIUM (0.5-0.7): Light + brief siren pulse
- **AC 3.7.5**: HIGH (0.7-0.9): Continuous siren + WhatsApp/SMS alert
- **AC 3.7.6**: CRITICAL (0.9-1.0): Full deterrent + community alert
- **AC 3.7.7**: Deterrent activation shall occur within 500ms of risk score update

### 3.8 Multi-Channel Alerting

- **AC 3.8.1**: System shall send WhatsApp alerts via WhatsApp Business API
- **AC 3.8.2**: System shall send Telegram alerts via Telegram Bot API
- **AC 3.8.3**: System shall send SMS alerts via GSM module (fallback)
- **AC 3.8.4**: Alert delivery time shall be <5 seconds for HIGH/CRITICAL events
- **AC 3.8.5**: Alert messages shall include: timestamp, risk score, intruder type, location, trajectory preview image
- **AC 3.8.6**: System shall support multi-language alerts (English, Hindi, Portuguese, Swahili)

### 3.9 Mobile-First PWA Dashboard

#### 3.9.1 Core Features
- **AC 3.9.1.1**: Dashboard shall be a Progressive Web App (PWA) installable on Android/iOS
- **AC 3.9.1.2**: Dashboard shall work offline with cached data
- **AC 3.9.1.3**: Dashboard shall display 3D farm map with GPS-referenced zone boundaries
- **AC 3.9.1.4**: Dashboard shall support satellite image overlay upload

#### 3.9.2 Visualization
- **AC 3.9.2.1**: Dashboard shall display real-time trajectory trails with velocity vectors
- **AC 3.9.2.2**: Dashboard shall display intrusion heatmap (historical + predictive)
- **AC 3.9.2.3**: Dashboard shall display current risk score and level
- **AC 3.9.2.4**: Dashboard shall render pause markers and entry/exit points

#### 3.9.3 Alert Playback
- **AC 3.9.3.1**: Dashboard shall support DVR-style playback of past intrusion events
- **AC 3.9.3.2**: Playback shall animate trajectory trail with timestamp scrubbing
- **AC 3.9.3.3**: Playback shall display sensor data (radar, geophone, audio) synchronized with trajectory

#### 3.9.4 Multi-Language
- **AC 3.9.4.1**: Dashboard shall support English, Hindi, Portuguese, Swahili
- **AC 3.9.4.2**: Language selection shall persist across sessions

#### 3.9.5 System Status
- **AC 3.9.5.1**: Dashboard shall display sensor health (radar, geophone, acoustic, PIR)
- **AC 3.9.5.2**: Dashboard shall display battery SoC (State of Charge) and SoH (State of Health)
- **AC 3.9.5.3**: Dashboard shall display solar charging status
- **AC 3.9.5.4**: Dashboard shall display network connectivity (LoRa, GSM, WiFi)
- **AC 3.9.5.5**: Dashboard shall display cyber status (normal / safe mode)

### 3.10 Cyber-Physical Security

#### 3.10.1 Secure Boot
- **AC 3.10.1.1**: All STM32 nodes shall use TrustZone secure boot
- **AC 3.10.1.2**: Firmware images shall be cryptographically signed
- **AC 3.10.1.3**: Unsigned firmware shall be rejected at boot

#### 3.10.2 SROS2 Security
- **AC 3.10.2.1**: ROS2 edge node shall enable SROS2 with DDS-Security
- **AC 3.10.2.2**: All ROS2 topics shall use encrypted DDS communication
- **AC 3.10.2.3**: ROS2 nodes shall authenticate using X.509 certificates
- **AC 3.10.2.4**: Access control policies shall restrict topic publish/subscribe permissions

#### 3.10.3 Mutual TLS
- **AC 3.10.3.1**: LoRaWAN shall use AES-128 at network layer + application-layer encryption
- **AC 3.10.3.2**: WebSocket shall use TLS 1.3 (wss://)
- **AC 3.10.3.3**: Dashboard authentication shall use JWT tokens with 1-hour expiry

#### 3.10.4 ROS2 Intrusion Detection System (IDS)
- **AC 3.10.4.1**: IDS shall monitor message frequency on all critical topics
- **AC 3.10.4.2**: IDS shall detect unexpected publisher nodes
- **AC 3.10.4.3**: IDS shall detect topic injection attempts
- **AC 3.10.4.4**: IDS shall measure latency baseline deviations (>5x baseline = anomaly)
- **AC 3.10.4.5**: IDS shall trigger safe mode on confirmed cyber intrusion

#### 3.10.5 Cryptographic Event Logging
- **AC 3.10.5.1**: All intrusion events shall be hash-chained (Merkle tree structure)
- **AC 3.10.5.2**: Event logs shall be tamper-evident (any modification breaks hash chain)
- **AC 3.10.5.3**: Event logs shall be suitable for legal evidence and insurance claims

#### 3.10.6 Hardware Security Module (HSM)
- **AC 3.10.6.1**: Each sensor node shall include ATECC608A HSM chip
- **AC 3.10.6.2**: Private keys shall be stored in HSM (never in flash memory)
- **AC 3.10.6.3**: HSM shall perform cryptographic operations (signing, encryption)

### 3.11 Data Architecture

#### 3.11.1 Time-Series Database
- **AC 3.11.1.1**: System shall use InfluxDB or TimescaleDB for sensor telemetry
- **AC 3.11.1.2**: Time-series data shall be downsampled after 7 days (1Hz → 0.1Hz)
- **AC 3.11.1.3**: Time-series data shall be retained for 90 days

#### 3.11.2 Spatial Database
- **AC 3.11.2.1**: System shall use PostGIS for intrusion heatmaps and zone polygons
- **AC 3.11.2.2**: Spatial queries shall support: point-in-polygon, distance calculations, geofencing

#### 3.11.3 Event Store
- **AC 3.11.3.1**: System shall use Redis Streams or Kafka for append-only event log
- **AC 3.11.3.2**: Event store shall support replay for ML training pipelines

#### 3.11.4 Data Schema Versioning
- **AC 3.11.4.1**: All ROS2 messages shall use Protobuf or Avro schemas
- **AC 3.11.4.2**: Schema versions shall be tracked from Day 1
- **AC 3.11.4.3**: Schema evolution shall be backward-compatible

#### 3.11.5 Edge-to-Cloud Sync
- **AC 3.11.5.1**: System shall sync high-priority events to cloud within 10 seconds (when connected)
- **AC 3.11.5.2**: System shall sync low-priority telemetry in batches every 1 hour
- **AC 3.11.5.3**: System shall deduplicate events before cloud sync
- **AC 3.11.5.4**: System shall queue events for sync when offline (up to 7 days)

#### 3.11.6 GDPR/Data Privacy
- **AC 3.11.6.1**: System shall anonymize trajectory data (remove farm GPS coordinates) for ML training
- **AC 3.11.6.2**: System shall support data deletion requests (GDPR Article 17)
- **AC 3.11.6.3**: System shall retain data for maximum 90 days (configurable)
- **AC 3.11.6.4**: System shall not record audio continuously (only on-demand for classification)

### 3.12 Power Management

#### 3.12.1 Power Budget
- **AC 3.12.1.1**: PIR standby: <5mW
- **AC 3.12.1.2**: Radar active: <2W (duty cycled)
- **AC 3.12.1.3**: Geophone active: <100mW
- **AC 3.12.1.4**: Acoustic active: <50mW
- **AC 3.12.1.5**: MCU active: <500mW
- **AC 3.12.1.6**: LoRa TX: <500mW (burst)
- **AC 3.12.1.7**: Total average: <200mW (with adaptive duty cycling)

#### 3.12.2 Adaptive Duty Cycling
- **AC 3.12.2.1**: Radar shall sleep when PIR inactive (99% sleep, 1% active)
- **AC 3.12.2.2**: Geophone shall sample continuously (low power)
- **AC 3.12.2.3**: Acoustic shall activate only on PIR trigger
- **AC 3.12.2.4**: System shall extend battery life to 60+ days without solar

#### 3.12.3 Battery Health Monitoring
- **AC 3.12.3.1**: System shall report battery SoC (State of Charge) every 1 hour
- **AC 3.12.3.2**: System shall report battery SoH (State of Health) every 24 hours
- **AC 3.12.3.3**: System shall alert when SoC <20%

#### 3.12.4 Supercapacitor Buffer
- **AC 3.12.4.1**: System shall include supercapacitor for siren/floodlight surge current
- **AC 3.12.4.2**: Supercapacitor shall prevent MCU brownout during deterrent activation

#### 3.12.5 Low-Power Alert Mode
- **AC 3.12.5.1**: When SoC <20%, system shall disable floodlight
- **AC 3.12.5.2**: When SoC <10%, system shall disable siren (SMS alerts only)
- **AC 3.12.5.3**: System shall never fully shut down (maintain alerting capability)

### 3.13 Standards & Compliance

#### 3.13.1 Regulatory Certification
- **AC 3.13.1.1**: mmWave radar shall comply with CE/FCC for 60-64 GHz band
- **AC 3.13.1.2**: LoRaWAN shall support regional frequencies: EU868, US915, IN865, AS923
- **AC 3.13.1.3**: Sensor enclosures shall be IP67 certified (tested per IEC 60529)

#### 3.13.2 Wildlife Protection
- **AC 3.13.2.1**: Deterrent frequencies shall comply with Wildlife Protection Act (India)
- **AC 3.13.2.2**: Deterrent intensities shall comply with EU Habitats Directive
- **AC 3.13.2.3**: System shall not use lethal or harmful deterrents

#### 3.13.3 Export Control
- **AC 3.13.3.1**: System shall be reviewed for dual-use export regulations (EAR/ITAR/SCOMET)
- **AC 3.13.3.2**: Radar specifications shall be documented for export compliance

#### 3.13.4 ISO 27001 Alignment
- **AC 3.13.4.1**: Cyber-physical monitoring shall align with ISO 27001 controls
- **AC 3.13.4.2**: System shall support audit logging for compliance

### 3.14 Multi-Tenant SaaS & Fleet Management

#### 3.14.1 Multi-Tenant Cloud Backend
- **AC 3.14.1.1**: Cloud backend shall support 10,000+ farms on single instance
- **AC 3.14.1.2**: Data isolation shall be enforced at database level (tenant_id)
- **AC 3.14.1.3**: Each farm shall have isolated dashboard access

#### 3.14.2 OTA Firmware Updates
- **AC 3.14.2.1**: System shall support OTA firmware updates via LoRaWAN
- **AC 3.14.2.2**: OTA updates shall be cryptographically signed
- **AC 3.14.2.3**: OTA updates shall support rollback on failure
- **AC 3.14.2.4**: System shall report update status to fleet dashboard

#### 3.14.3 Fleet Management Dashboard
- **AC 3.14.3.1**: Fleet dashboard shall display health of all deployed nodes
- **AC 3.14.3.2**: Fleet dashboard shall support remote diagnostics
- **AC 3.14.3.3**: Fleet dashboard shall display aggregate statistics (total intrusions, avg risk score)

#### 3.14.4 API-First Design
- **AC 3.14.4.1**: System shall expose REST API for third-party integrations
- **AC 3.14.4.2**: System shall expose WebSocket API for real-time data streaming
- **AC 3.14.4.3**: API shall support OAuth 2.0 authentication
- **AC 3.14.4.4**: API rate limiting: 1000 requests/hour per tenant

### 3.15 Business Model Integration

#### 3.15.1 Insurance API
- **AC 3.15.1.1**: System shall expose insurance API for event log access
- **AC 3.15.1.2**: Insurance API shall provide cryptographic proof of event authenticity
- **AC 3.15.1.3**: Insurance API shall support claim adjudication workflow

#### 3.15.2 Tiered SaaS Pricing
- **AC 3.15.2.1**: Basic tier: Alerts only, 7-day history
- **AC 3.15.2.2**: Standard tier: Dashboard + 90-day history + predictive heatmaps
- **AC 3.15.2.3**: Premium tier: AI predictions + community alerts + API access + federated learning

#### 3.15.3 Node-as-a-Service Leasing
- **AC 3.15.3.1**: System shall support monthly rental model (₹1,500-₹3,000/month)
- **AC 3.15.3.2**: Leasing shall include hardware, software, and maintenance
- **AC 3.15.3.3**: Leasing contract shall be managed via cloud backend

### 3.16 Federated Learning Readiness

- **AC 3.16.1**: Data schema shall support federated learning from Day 1
- **AC 3.16.2**: Model versioning shall track global model + local model deltas
- **AC 3.16.3**: System shall support differential privacy for model updates
- **AC 3.16.4**: Federated learning shall not share raw sensor data between farms

### 3.17 Performance Requirements

#### 3.17.1 Detection Performance
- **AC 3.17.1.1**: Human detection rate: ≥95%
- **AC 3.17.1.2**: False positive rate: ≤5%
- **AC 3.17.1.3**: Detection range: 100m (radar)
- **AC 3.17.1.4**: Vibration detection range: 20m (geophone)
- **AC 3.17.1.5**: Audio detection range: 50m (acoustic)
- **AC 3.17.1.6**: PIR detection range: 10m

#### 3.17.2 Latency Requirements
- **AC 3.17.2.1**: On-device TinyML inference: <100ms
- **AC 3.17.2.2**: Sensor fusion: <1 second
- **AC 3.17.2.3**: Risk scoring: <1 second
- **AC 3.17.2.4**: Deterrent activation: <500ms
- **AC 3.17.2.5**: Alert delivery: <5 seconds
- **AC 3.17.2.6**: Dashboard update rate: 2Hz (active), 0.5Hz (idle)

#### 3.17.3 Reliability Requirements
- **AC 3.17.3.1**: System uptime: ≥99.5% (24/7 operation)
- **AC 3.17.3.2**: Sensor node battery life: ≥60 days (no solar)
- **AC 3.17.3.3**: Edge node battery life: ≥24 hours (no solar)
- **AC 3.17.3.4**: LoRa packet delivery rate: ≥95%
- **AC 3.17.3.5**: WhatsApp/SMS delivery rate: ≥98%

#### 3.17.4 Scalability Requirements
- **AC 3.17.4.1**: Support up to 16 sensor nodes per edge node
- **AC 3.17.4.2**: Handle up to 10 simultaneous intrusions
- **AC 3.17.4.3**: Store ≥90 days of historical data
- **AC 3.17.4.4**: Support 10,000+ farms on cloud backend

## 4. Constraints

### 4.1 Technical Constraints
- Must use ROS2 Humble with SROS2 security
- Must support offline operation with SMS/WhatsApp fallback
- Must operate on limited power budget (solar + battery)
- Must handle rural network connectivity limitations
- Must avoid patent-crowded spaces (ultrasonic deterrents, drone-based systems)

### 4.2 Safety Constraints
- No lethal deterrent mechanisms permitted
- Must comply with wildlife protection regulations
- Must not cause harm to animals or humans
- Deterrents must be non-invasive and reversible

### 4.3 Environmental Constraints
- Must withstand outdoor agricultural environment
- Must operate in temperature range -5°C to 50°C
- Must resist dust, moisture, and UV exposure
- Must function in zero-visibility conditions (fog, darkness)

### 4.4 Regulatory Constraints
- Must comply with CE/FCC for mmWave radar
- Must comply with LoRaWAN regional frequency regulations
- Must comply with wildlife protection laws
- Must comply with export control regulations (EAR/ITAR/SCOMET)
- Must align with ISO 27001 for cyber-physical security

### 4.5 Business Constraints
- Hardware cost per node: <$200 (target)
- Monthly SaaS pricing: ₹1,500-₹3,000 for smallholder farmers
- OTA update bandwidth: <1MB per node
- Cloud hosting cost: <$0.50 per farm per month

## 5. Dependencies

### 5.1 Hardware Dependencies
- mmWave radar module (IWR6843 or equivalent)
- Geophone vibration sensor (SM-24 or equivalent)
- MEMS microphone (SPH0645 or equivalent)
- PIR motion sensor (HC-SR501 or equivalent)
- STM32F4 microcontroller with TrustZone
- ATECC608A HSM chip
- Raspberry Pi 4 (4GB minimum)
- GSM module (SIM800L or equivalent)
- LoRa transceiver (SX1276 or equivalent)
- Solar panel (50W) and battery (12V 100Ah)
- Supercapacitor (10F, 2.7V)
- Deterrent hardware (siren, LED floodlight, servo-mounted directional light)

### 5.2 Software Dependencies
- Zephyr RTOS for sensor nodes
- TensorFlow Lite Micro for on-device inference
- ROS2 Humble with SROS2 and DDS-Security
- InfluxDB or TimescaleDB for time-series data
- PostGIS for spatial data
- Redis Streams or Kafka for event store
- WebSocket server with TLS 1.3
- React + TypeScript for PWA dashboard
- WhatsApp Business API
- Telegram Bot API
- Protobuf or Avro for schema versioning

### 5.3 ML/AI Dependencies
- TensorFlow or PyTorch for model training
- Edge Impulse for audio classification
- scikit-learn for Isolation Forest anomaly detection
- XGBoost or Random Forest for risk scoring
- LSTM implementation (TensorFlow/PyTorch)

## 6. Future Enhancements

### 6.1 Phase 2 Features
- Thermal camera integration for heat signature validation
- Drone-based patrol integration (design around ADPS patent)
- Carbon credit integration (Verra/Gold Standard)
- White-label B2B2B partnerships (telecom, agri-input suppliers)
- Digital twin of farm perimeter for simulation

### 6.2 Phase 3 Features
- Edge AI optimization with TensorRT (Jetson Nano)
- Mesh network topology (multi-hop LoRa)
- Precision agriculture integration (crop health correlation)
- Autonomous response (sprinkler activation)
- Advanced deterrents (directional acoustic beams)

## 7. Success Metrics

### 7.1 Technical Metrics
- Detection rate: ≥95%
- False positive rate: ≤5%
- End-to-end latency: <3 seconds
- Battery life: ≥60 days
- System uptime: ≥99.5%

### 7.2 Business Metrics
- Customer acquisition cost: <₹5,000 per farm
- Monthly recurring revenue: ≥₹2,000 per farm
- Churn rate: <10% annually
- Net Promoter Score: ≥50

### 7.3 Research Metrics
- Publishable papers: ≥2 (gait signature model, cyber-physical IDS)
- Patent applications: ≥3 (quad-modal fusion, LSTM trajectory prediction, cryptographic logging)
- Open-source contributions: ROS2 security tools, TinyML models
