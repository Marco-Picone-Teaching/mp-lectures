<!-- omit in toc -->
# End-2-End Architecture Design (MQTT, HTTP, CoAP, SenML)

<!-- omit in toc -->
## Lecture Information

| **Lecture Title**   | End-2-End Architecture Design                                           |
|---------------------|----------------------------------------------------------------------------------|
| **Author**          | Prof. Marco Picone (marco.picone@unimore.it)                                     |
| **License**         | [Creative Commons Attribution 4.0](https://creativecommons.org/licenses/by/4.0/) | 


<!-- omit in toc -->
# Table of Contents

- [A. Scenario 1 - Personal Health Device \& Monitoring System](#a-scenario-1---personal-health-device--monitoring-system)
  - [A.1 - High-Level Architecture \& Main Components](#a1---high-level-architecture--main-components)
  - [A.2 - Data Models](#a2---data-models)
  - [A.3 Protocols \& Communication](#a3-protocols--communication)
    - [A.3.1 MQTT Topics \& Data](#a31-mqtt-topics--data)
    - [A.3.2 MQTT Topics \& Service Mapping](#a32-mqtt-topics--service-mapping)
- [B. Scenario 2 - Health \& Sport](#b-scenario-2---health--sport)
  - [B.1 High-Level Architecture \& Main Components](#b1-high-level-architecture--main-components)
  - [B.2 Interactions \& Data Flows](#b2-interactions--data-flows)
  - [B.3 Data Models](#b3-data-models)
  - [B.4 Protocols \& Communication](#b4-protocols--communication)
    - [B.4.1 MQTT Topics \& Data](#b41-mqtt-topics--data)
    - [B.4.2 MQTT \& Service Mapping](#b42-mqtt--service-mapping)
    - [B.4.3 HTTP RESTful APIs](#b43-http-restful-apis)
- [C. Scenario 3 - Industrial Remote Telemetry](#c-scenario-3---industrial-remote-telemetry)
  - [C.1 High-Level Architecture \& Main Components](#c1-high-level-architecture--main-components)
  - [C.2 Data Models](#c2-data-models)
  - [C.3 Protocols \& Communication](#c3-protocols--communication)
    - [C.3.1 MQTT Topics \& Data](#c31-mqtt-topics--data)
    - [C.3.2 MQTT Topics \& Service Mapping](#c32-mqtt-topics--service-mapping)
  - [C.4 Dual-Broker Architecture](#c4-dual-broker-architecture)
- [D. Scenario 4 - Smart Home Thermostat \& HVAC](#d-scenario-4---smart-home-thermostat--hvac)
  - [D.1 High-Level Architecture \& Main Components](#d1-high-level-architecture--main-components)
  - [D.2 Interactions \& Data Flows](#d2-interactions--data-flows)
  - [D.3 Data Models](#d3-data-models)
  - [D.4 Protocols \& Communication](#d4-protocols--communication)
    - [D.4.1 CoAP Resources \& Data](#d41-coap-resources--data)
    - [D.4.2 CoAP Interactions \& Service Mapping](#d42-coap-interactions--service-mapping)
    - [D.4.3 Resource Discovery](#d43-resource-discovery)

---

# A. Scenario 1 - Personal Health Device & Monitoring System

![](images/scenario_1_a.png)

**Figure 1:** Schematic representation of a Personal Health Device & Monitoring System with high-level components and interactions.

A distributed IoT health monitoring solution for continuous personal health tracking. Wearable devices capture biometric and contextual data (heart rate, body temperature, environmental temperature, GPS, battery), relay them via a smartphone to cloud microservices for ingestion, processing, storage, analytics, and real-time notifications. The design supports reliability, security, and scalability across multiple users and devices.

---

## A.1 - High-Level Architecture & Main Components

- **Edge Layer (Wearable IoT Device)**
  - Sensors:
    - **GPS**: user location for activity and emergency context
    - **Heart Rate**: cardiovascular monitoring and anomaly detection
    - **Body Temperature**: thermal health status
    - **Environmental Temperature**: ambient context enrichment
    - **Battery Level**: device health and lifecycle

- **Connectivity Layer (Smartphone + Network)**
  - **BLE** link to wearable
  - **Wi‑Fi/Mobile data** uplink to cloud

- **Cloud Layer**
  - **GeoSpatial Service**: GPS ingestion, map-matching, geofencing, activity context
  - **Health Service**: biometric processing, anomaly detection, trends, alerts
  - **Device Monitoring Service**: fleet management, OTA updates, device health
  - **Notification Service**: push messages and alerts to mobile apps (e.g., through platform specific services like Android or iOS push notification services)


## A.2 - Data Models

Each sensor reading is modeled as an independent entity, optimized for the specific microservice that will process it.
In this advanced design, **all telemetry data models are represented using SenML** (Sensor Measurement Lists, RFC 8428) in its JSON
serialization (`application/senml+json`), with **units taken from the IANA "SenML Units" registry**. In this way, every consumer
can interpret names, units and timestamps without knowing a custom, application-specific schema.

The following conventions are adopted for all the telemetry data models of the three scenarios:

- **Name**: the Base Name (`bn`) carries the globally unique device identifier as a URN terminated by `:` (e.g., `urn:dev:org:32473-wearable-0001:`), while the Name (`n`) identifies the specific measurement (e.g., `heart-rate`). Their concatenation is a globally unique identifier of the measured quantity (e.g., `urn:dev:org:32473-wearable-0001:heart-rate`).
  The device URNs follow the `org` format of RFC 9039 (`urn:dev:org:{PEN}-{device-id}`), where the IANA Private Enterprise Number (PEN) identifies the organization that assigns the identifiers and makes them globally unique, while the device identifier is chosen by the organization itself (and can therefore be human-readable). In the examples the PEN `32473`, reserved by IANA for documentation purposes (RFC 5612), is used together with the identifiers `wearable-0001`, `treadmill-0001` and `robot-0001`.
- **Unit** (`u`): only **registered SenML units** are used. Units marked as **NOT RECOMMENDED** in the registry (e.g., `beat/min`, `1/min`, `deg`, `%`) are not produced, and **primary units** are preferred over the secondary units of RFC 8798 (e.g., `m/s` instead of `km/h`, `J` instead of `kWh`, `Pa` instead of `hPa`), since a generic consumer is required to understand only the former.
- **Time** (`bt` / `t`): SenML times are expressed in **seconds** since the Unix epoch (not milliseconds!). Floating-point values can be used to keep millisecond precision (e.g., `1727535600.250`). The Base Time (`bt`) is used when a Pack contains multiple Records sampled at the same instant.
- **Value**: numeric measurements use `v`, cumulative quantities use the Sum field `s`.

The presence of the time information in each data model is crucial for enabling time-series analysis, trend detection, and correlation of events across different sensor types.
Furthermore, including the time allows the system to handle out-of-order (or duplicated) data arrivals, which is common in distributed systems, by providing a temporal context for each reading.

In the following tables, each row describes a **SenML Record** of the Pack, with its Name (`n`), its Unit (`u`) and the field carrying the value.

**GPS Data Model**

Designed for the **GeoSpatial Service** to handle location tracking, geofencing, and activity mapping. The three coordinates are sampled together and therefore share the same Base Time (`bt`).

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `latitude` | `lat` | `v` | Latitude in degrees (WGS84) |
| `longitude` | `lon` | `v` | Longitude in degrees (WGS84) |
| `altitude` | `m` | `v` | Elevation above sea level in meters |


**Heart-rate Data Model**

Designed for the **Health Service** to monitor cardiovascular health and detect anomalies.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `heart-rate` | `1/s` | `v` | Heart rate as event rate (beats per second) |

> **Note:** the registry also contains `beat/min` (and `1/min`), but both are marked as **NOT RECOMMENDED** for new implementations.
> The heart rate is therefore expressed with the event rate unit `1/s`: a value of 72 bpm is published as `1.2` (72 / 60).
> The conversion to bpm is a presentation concern of the consumer (e.g., the mobile app or the doctor's dashboard).

**Body Temperature Data Model**

Designed for the **Health Service** to detect fever, hypothermia, and health trends.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `body-temperature` | `Cel` | `v` | Body temperature in degrees Celsius |


**Environmental Temperature Data Model**

Designed for **contextual enrichment** in both GeoSpatial and Health Services.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `environmental-temperature` | `Cel` | `v` | Ambient temperature in degrees Celsius |

> **Note:** Celsius is `Cel`, not `C` (coulomb) nor `°C` or `Celsius`. Fahrenheit is not a registered unit: a device measuring in Fahrenheit must convert the value before publishing it.

**Battery Data Model**

Designed for the **Device Monitoring Service** to manage device health and lifecycle.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `battery` | `%EL` | `v` | Remaining battery energy level (0-100%) |

> **Note:** the specific unit `%EL` is used instead of the generic `%`, which is NOT RECOMMENDED and represents a ratio (a synonym of `/`).

**Device Info Data Model**

Designed as **metadata** for all microservices to trace device and user context.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `id` | String | Unique device identifier (UUID) |
| `user_id` | String | Unique user identifier (UUID) |
| `software_version` | String | Firmware/software version (e.g., "1.2.3") |

The Device Info is **descriptive metadata** and not a measurement: it does not have units nor a time dimension, and therefore it keeps a plain JSON representation.

---

## A.3 Protocols & Communication

![](images/scenario_1_b.png)

**Figure 2:** Mapping of the MQTT protocol on the target scenario with the broker and the main data flows.

The target scenario in mainly associated to the concept of **Telemetry Data Ingestion** from edge devices to cloud services with a few messages coming from the cloud to the edge associated to 
**notification** messages. In this context, the MQTT protocol is a perfect fit due to its lightweight nature, publish-subscribe model, and efficiency in handling intermittent connectivity common in IoT environments.

The Figure 2 shows how the MQTT protocol can be mapped on the target scenario with the broker and the main data flows. In this case, the MQTT broker can be hosted in the cloud since the main data flows are from the edge to the cloud and edge devices are connected via smartphone with internet access and the broker can be reached without problems. A deployment where the broker is hosted on the edge could be considered in scenarios where edge devices are connected via local network without internet access or with limited connectivity.

The same scenario can be also implemented with other protocols such a request/response solution (e.g., HTTP or CoAP) depending on specific requirements and constraints. 
However, MQTT is configuration associated mainly to a pub/sub interaction and a telemetry driven application scenario and the need of decoupling between data producers (edge devices) and data consumers (cloud services) makes MQTT a more suitable choice.

### A.3.1 MQTT Topics & Data

In this section, the MQTT topics and the associated data payloads for each sensor type are defined. The topics are structured to facilitate easy subscription and filtering by the respective microservices in the cloud.

All telemetry payloads are **SenML Packs** following the conventions defined in the Data Models section. The example wearable is identified by the Base Name `urn:dev:org:32473-wearable-0001:`.
With MQTT v5 the payload format can be explicitly declared through the `Content Type` property (`application/senml+json`), while with MQTT v3.1.1 it is an agreement between publishers and subscribers associated to the topic.

**Device Info Topic**

- **Topic**: `devices/{device_id}/info`
- **Payload**:
  ```json
  {
    "id": "string",
    "user_id": "string",
    "software_version": "string"
  }
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical metadata)
- **Retain Flag**: true (to keep the latest device info available for new subscribers)

With this setup, each microservice can subscribe to the relevant topics to receive real-time data from the wearable devices, enabling efficient processing and analysis tailored to their specific functions. Furthermore, the usage of a retain flag for the device info topic ensures that new microservices or instances can quickly obtain the latest device metadata without waiting for the next update from the edge device.

**GPS Data Topic**

- **Topic**: `devices/{device_id}/telemetry/gps`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-wearable-0001:", "bt": 1727535600.250, "n": "latitude", "u": "lat", "v": 44.6290},
    {"n": "longitude", "u": "lon", "v": 10.9480},
    {"n": "altitude", "u": "m", "v": 34.5}
  ]
  ```
- **QoS Level**: 1 (ensures at least once delivery for location data)
- **Retain Flag**: false (location data is time-sensitive and should not be retained

This topic configuration allows the GeoSpatial Service to efficiently receive and process GPS data for real-time location tracking and geofencing.
The QoS level of 1 balances reliability with performance, ensuring that location updates are delivered without overwhelming the network.
In case of an higher frequency data generation, a QoS level of 0 could be considered to further reduce network load, accepting the possibility of occasional data loss.
With QoS level 1, duplicate messages may be received, so the interested Services should implement idempotent processing to handle potential duplicates.
The retain flag is set to false to prevent outdated location data from being sent to subscribers.

**Heart-rate Data Topic**

- **Topic**: `devices/{device_id}/telemetry/heart_rate`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-wearable-0001:", "n": "heart-rate", "u": "1/s", "v": 1.2, "t": 1727535600.250}
  ]
  ```
- **QoS Level**: 1 (ensures at least once delivery for health data)
- **Retain Flag**: false (heart rate data is time-sensitive and should not be retained)

This topic configuration allows the Health Service to efficiently receive and process heart rate data for real-time health monitoring and anomaly detection.
The QoS level of 1 balances reliability with performance, ensuring that heart rate updates are delivered without overwhelming the network.
In case of an higher frequency data generation, a QoS level of 0 could be considered to further reduce network load, accepting the possibility of occasional data loss.
With QoS level 1, duplicate messages may be received, so the interested Services should implement idempotent processing to handle potential duplicates.
The retain flag is set to false to prevent outdated health data from being sent to subscribers.

**Body Temperature Data Topic**

- **Topic**: `devices/{device_id}/telemetry/body_temperature`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-wearable-0001:", "n": "body-temperature", "u": "Cel", "v": 36.7, "t": 1727535600.250}
  ]
  ```
- **QoS Level**: 1 (ensures at least once delivery for health data)
- **Retain Flag**: false (body temperature data is time-sensitive and should not be retained)

This topic configuration allows the Health Service to efficiently receive and process body temperature data for real-time health monitoring.
The QoS level of 1 balances reliability with performance, ensuring that body temperature updates are delivered without overwhelming the network.
In case of an higher frequency of body temperature data generation, a QoS level of 0 could be considered to further reduce network load, accepting the possibility of occasional data loss.
With QoS level 1, duplicate messages may be received, so the interested Services should implement idempotent processing to handle potential duplicates.
The retain flag is set to false to prevent outdated health data from being sent to subscribers.

**Environmental Temperature Data Topic**

- **Topic**: `devices/{device_id}/telemetry/environmental_temperature`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-wearable-0001:", "n": "environmental-temperature", "u": "Cel", "v": 21.5, "t": 1727535600.250}
  ]
  ```
- **QoS Level**: 1 (ensures at least once delivery for contextual data)
- **Retain Flag**: false (environmental temperature data is time-sensitive and should not be retained)

This topic configuration allows both the GeoSpatial and Health Services to efficiently receive and process environmental temperature data for contextual enrichment.
The QoS level of 1 balances reliability with performance, ensuring that environmental temperature updates are delivered without overwhelming the network.
In case of an higher frequency data generation, a QoS level of 0 could be considered to further reduce network load, accepting the possibility of occasional data loss.
With QoS level 1, duplicate messages may be received, so the interested Services should implement idempotent processing to handle potential duplicates.
The retain flag is set to false to prevent outdated contextual data from being sent to subscribers.

**Battery Data Topic**

- **Topic**: `devices/{device_id}/telemetry/battery`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-wearable-0001:", "n": "battery", "u": "%EL", "v": 87, "t": 1727535600.250}
  ]
  ```
- **QoS Level**: 1 (ensures at least once delivery for device health data)
- **Retain Flag**: true (the last known battery level is useful for new subscribers, e.g., a newly started Device Monitoring instance)

This topic configuration allows the Device Monitoring Service to track the battery level of each wearable and to trigger maintenance alerts.
Since the battery level changes slowly and its last value is meaningful also after some time, the retain flag can be set to true. The time `t` in the SenML Record allows subscribers to understand how old the retained value is.

**Notification Topic**

- **Topic**: `devices/{device_id}/notification`
- **Payload**:
  ```json
  {
    "message": "string",
    "timestamp": long
  }
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical notifications)
- **Retain Flag**: false (notifications are time-sensitive and should not be retained)

This topic configuration allows the Notification Service to efficiently send real-time alerts and messages to the wearable devices via the smartphone.
The QoS level of 2 ensures that critical notifications are delivered exactly once, preventing duplicates that could confuse users.
The retain flag is set to false to ensure that notifications are only delivered when they are relevant and timely.

---

### A.3.2 MQTT Topics & Service Mapping

![](images/scenario_1_c.png)

**Figure 3:** Association of the different MQTT topics with the corresponding services in the target scenario.

Once the MQTT topics and their configurations are defined, they can be mapped to the respective microservices in the cloud architecture as shown in Figure 3.
This mapping is strategic for the scenario design, as it ensures that each microservice subscribes only to the topics relevant to its functionality, optimizing resource usage and processing efficiency.

In particular we have the mapping described and summarized below:


| Topic / Pattern                     | Purpose                               | Publisher                       | Subscriber(s)                 | Notes |
|-------------------------------------|---------------------------------------|---------------------------------|--------------------------------|-------|
| `device/+/info`                     | Device metadata (id, user, sw)        | Edge device (wearable/phone)    | Health, Device Monitoring      | Retained for late subscribers |
| `device/<id>/telemetry/#`           | All telemetry from a device           | Edge device (wearable/phone)    | Health (generic ingest)        | Use when a service wants all signals |
| `device/<id>/telemetry/gps`         | GPS location stream                   | Edge device (wearable/phone)    | GeoSpatial Service             | High-frequency; QoS 1 |
| `device/<id>/telemetry/heart_rate`  | Heart-rate stream                     | Edge device (wearable/phone)    | Health Service                 | QoS 1; idempotent processing |
| `device/<id>/telemetry/body_temperature` | Body temperature stream          | Edge device (wearable/phone)    | Health Service                 | QoS 1 |
| `device/<id>/telemetry/environmental_temperature` | Ambient temp stream          | Edge device (wearable/phone)    | Health, GeoSpatial             | Context enrichment |
| `device/<id>/telemetry/battery`     | Battery level                         | Edge device (wearable/phone)    | Device Monitoring              | Drives alerts/maintenance |
| `device/<id>/notification`          | Downlink app/wearable notifications   | Notification Service            | Mobile app / wearable client   | QoS 2 for critical alerts |
| `notification` (service→service)    | Cloud notification requests/events    | Health, GeoSpatial, Device Monitoring | Notification Service      | Internal fan-in/fan-out via broker |

In particular it is important to highlight the following aspects:

- The use of wildcards (`+` and `#`) in topics allows for flexible subscription patterns, enabling services to subscribe to multiple related topics without needing to specify each one individually.
- The QoS levels are chosen based on the criticality and frequency of the data, balancing reliability with network efficiency.
- The retain flag is used judiciously to ensure that only relevant and timely data is delivered to subscribers, preventing outdated information from causing confusion or errors.
- The notification topic is designed for downlink communication from the cloud to the edge devices, ensuring that users receive timely alerts and messages.
- The Notification Service acts as a centralized hub for sending notifications, receiving requests from multiple services and dispatching them to the appropriate devices.

---

# B. Scenario 2 - Health & Sport

![](images/scenario_2_a.png)

**Figure 4:** Schematic representation of a Health & Sport monitoring system with high-level components and interactions.

In this second scenario an IoT helth and monitoring for testing sports athletes is considered. 
This scenario depicts an **IoT-enabled fitness ecosystem** that integrates smart exercise equipment with cloud-based health analytics and medical record management. 
The system enables real-time monitoring of workout performance, integration with patient medical profiles, and long-term health trend analysis.

---

## B.1 High-Level Architecture & Main Components

The main components of the target scenario are:

- **Edge Layer (Smart Exercise Equipment)**

  - **Treadmill** with the following sensors, actuators and device information:
    - **Sensors:**
      - Speed Sensor: measures the speed of the treadmill belt
      - Incline Sensor: measures the incline angle of the treadmill
      - Heart Rate Monitor: tracks the user's heart rate during exercise
      - Distance Sensor: measures the distance covered during the workout
      - Training Time: tracks the duration of the workout session
    - **Actuators:**
      - Speed Control: adjusts the speed of the treadmill belt
      - Incline Control: adjusts the incline angle of the treadmill
    - **Device Info:**
      - Device ID: unique identifier for the treadmill
      - Software Version: firmware/software version of the treadmill
  - **Doctor's Computer** to access patient medical records, receive telemetry data, and send test results to the cloud services. Available information about the patient are:
    - Patient ID: unique identifier for the patient
    - Gender: Gender of the patient
    - Age: Age of the patient
  - **Local Network Connectivity**: connects the treadmill and doctor's computer to the cloud services via Wi-Fi or Ethernet.

- **Cloud Layer**
  - **Patient Database Service**: manages patient profiles, medical history, and demographics.
  - **Results Database Service**: stores workout results, health metrics, and test outcomes.

---

## B.2 Interactions & Data Flows

![](images/scenario_2_b.png)

**Figure 5:** Local interaction between the treadmill and the doctor's computer with the main associated actions.

The figure illustrates the synchronous and real-time interaction between the connected treadmill and the doctor's computer within a localized WiFi network environment. 
The treadmill continuously streams telemetry data to the doctor's computer that is subscribed to receive and process this data in real-time. 
The doctor can monitor the patient's performance metrics, such as speed, incline, heart rate, distance. Furthermore the doctor through the computer can send commands to the treadmill to adjust workout parameters based on the patient's performance and health status.

![](images/scenario_2_c.png)

**Figure 6:** Detailed interaction between the treadmill and the doctor's computer and also the cloud services.

As illustrated in the previous figure, in this scenario we can have two main interaction patterns: 

- **Publish/Subscribe Interaction**:
  - Treadmill → Doctor's Computer:
    - Start a new test session
    - Stop the current test session
    - Adjust treadmill settings (speed, incline etc ..) in order to adapt the workout to the patient's condition
  - Treadmill → Doctor's Computer:
    - Telemetry Data Stream: continuous streaming of workout metrics (speed, incline, heart rate, distance, training time)
- **Request/Response Interaction**:
  - Doctor's Computer → Cloud Services:
    - Send patient information to the Patient Database Service
    - Send test results to the Results Database Service

---

## B.3 Data Models

Telemetry data models follow the same **SenML conventions** introduced in Scenario 1 (registered units, primary units preferred, time in seconds).
In the examples the treadmill is identified by the Base Name `urn:dev:org:32473-treadmill-0001:`.

**Heart Rate Data Model**

Captures real-time cardiovascular response during exercise sessions. 
Used by the doctor's computer for immediate supervision and by cloud services for long-term health trend analysis.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `heart-rate` | `1/s` | `v` | Heart rate as event rate (beats per second, e.g., 150 bpm = `2.5`) |

**Speed Data Model**

Represents the treadmill belt speed during exercise. 
Critical for workout intensity assessment and correlation with cardiovascular response.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `speed` | `m/s` | `v` | Treadmill belt speed in meters per second (e.g., 10 km/h = `2.78`) |

> **Note:** `km/h` is available only as a **secondary unit** (RFC 8798, scale `1/3.6` with respect to `m/s`), while `mph` is not registered at all.
> The primary unit `m/s` is used so that any SenML consumer can interpret the value.

**Incline Data Model**

Captures the treadmill slope during exercise. Used to calculate exercise intensity and resistance level.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `incline` | `/` | `v` | Treadmill grade as a ratio between rise and run (e.g., 5% = `0.05`) |

> **Note:** treadmill incline is usually expressed as a **grade** (percentage), which in SenML is a ratio with unit `/` (the unit `%` is NOT RECOMMENDED and is itself a synonym of `/`, not a percentage).
> If the device measures an angle instead, the unit to be used is `rad` (`deg` is registered but NOT RECOMMENDED).

**Training Info Data Model**

Aggregates session-level workout information. Provides a summary of the exercise session for medical assessment and historical record-keeping.
The Base Time (`bt`) corresponds to the **end** of the session, while the session start can be derived as `bt - duration`.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `distance` | `m` | `v` | Total distance covered during the session in meters |
| `duration` | `s` | `v` | Total duration of the session in seconds |

Derived Metrics:
- Session start time: `bt - duration`
- Average speed (`m/s`): `distance / duration`
- Workout intensity profile: correlation with heart rate trends


**Device Info Data Model**

Contains metadata about the treadmill device. Used for device fleet management, troubleshooting, and compatibility tracking.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `id` | String | Unique device identifier (UUID) for the treadmill |
| `software_version` | String | Firmware/software version (e.g., "2.1.5") |
| `manufacturer` | String | Device manufacturer name (e.g., "TechnoGym", "Life Fitness") |
| `device_type` | String | Type of exercise equipment (e.g., "treadmill", "elliptical") |

As in Scenario 1, Device Info and Patient Info are descriptive metadata and keep a plain JSON representation.

**Patient Info Data Model**

Stores demographic and clinical information about the patient undergoing the exercise test. Used to contextualize workout data and apply age/gender-specific health guidelines.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `id` | String | Unique patient identifier (UUID) |
| `gender` | String | Patient gender (e.g., "Male", "Female", "Other") |
| `age` | Integer | Patient age in years |

**Test Result Data Model**

Aggregates and summarizes the complete exercise test session. Generated by the doctor's computer and stored in the cloud Results Database Service for long-term medical record-keeping and trend analysis.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `id` | String | Unique test result identifier (UUID) |
| `timestamp` | Long | Unix epoch timestamp (ms) of test completion |
| `avg_hr` | Double | Average heart rate throughout the session (bpm) |
| `is_success` | Boolean | Indicator of whether the test was completed successfully |
| `hr_graph_data` | SenML Pack | Time-series of heart rate readings (`heart-rate`, `1/s`) for graphical visualization |
| `conf_data` | SenML Pack | Configuration data time-series (`speed` in `m/s`, `incline` in `/`) describing the applied test protocol |

---

## B.4 Protocols & Communication

![](images/scenario_2_d.png)

**Figure 7:** Identifed protocols and communication patterns in the target scenario through HTTP and MQTT.

Since the target scenario involves both synchronous request/response interactions and real-time telemetry streaming, a hybrid communication approach is adopted using HTTP and MQTT protocols.

In particular:

- **HTTP** is used for request/response interactions between the doctor's computer and cloud services. This includes sending patient information to the Patient Database Service and submitting test results to the Results Database Service. HTTP is well-suited for these operations due to its widespread adoption, ease of use, and support for structured data formats like JSON.
- **MQTT** is employed for real-time telemetry data streaming from the treadmill to the doctor's computer. The publish/subscribe model of MQTT allows for efficient, low-latency transmission of continuous data streams such as heart rate, speed, and incline metrics. This is crucial for real-time monitoring during exercise sessions. The same protocol can be also used for sending control commands from the doctor's computer to the treadmill to start/stop sessions and adjust settings.

### B.4.1 MQTT Topics & Data

In this section, the MQTT topics and the associated data payloads for each telemetry type and control command are defined. The topics are structured to facilitate easy subscription and filtering by the doctor's computer.
Both telemetry data and control commands are represented as **SenML Packs** (`application/senml+json`).

**Heart Rate Data Topic**

- **Topic**: `treadmill/{device_id}/telemetry/heart_rate`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "n": "heart-rate", "u": "1/s", "v": 2.5, "t": 1727535600.500}
  ]
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical health data, we want to avoid duplicates and data loss)
- **Retain Flag**: false (heart rate data is time-sensitive and should not be retained)

With this setup, the doctor's computer can subscribe to the heart rate topic to receive real-time updates during the exercise session.
The QoS level of 2 ensures that each heart rate reading is delivered exactly once, which is crucial for accurate health monitoring and analysis.
The retain flag is set to false to prevent outdated heart rate data from being sent to the doctor's computer.

**Speed Data Topic**

- **Topic**: `treadmill/{device_id}/telemetry/speed`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "n": "speed", "u": "m/s", "v": 2.78, "t": 1727535600.500}
  ]
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical speed data, we want to avoid duplicates and data loss)
- **Retain Flag**: false (speed data is time-sensitive and should not be retained)

This topic configuration allows the doctor's computer to efficiently receive and process speed data for real-time monitoring of the workout session.
The QoS level of 2 ensures that each speed reading is delivered exactly once, which is crucial for accurate performance assessment.
The retain flag is set to false to prevent outdated speed data from being sent to the doctor's computer

**Incline Data Topic**
- **Topic**: `treadmill/{device_id}/telemetry/incline`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "n": "incline", "u": "/", "v": 0.05, "t": 1727535600.500}
  ]
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical incline data, we want to avoid duplicates and data loss)
- **Retain Flag**: false (incline data is time-sensitive and should not be retained)

This topic configuration allows the doctor's computer to efficiently receive and process incline data for real-time monitoring of the workout session.
The QoS level of 2 ensures that each incline reading is delivered exactly once, which is crucial for accurate performance assessment.
The retain flag is set to false to prevent outdated incline data from being sent to the doctor's computer.

**Device Info Topic**

- **Topic**: `treadmill/{device_id}/info`
- **Payload**:
  ```json
  {
    "id": "string",
    "software_version": "string",
    "manufacturer": "string",
    "device_type": "string"
  }
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical metadata)
- **Retain Flag**: true (to keep the latest device info available for new subscribers)

With this setup, the doctor's computer can subscribe to the device info topic to obtain metadata about the treadmill.
The QoS level of 2 ensures that the device information is delivered exactly once, which is crucial for accurate device identification and management.
The retain flag is set to true to ensure that the latest device information is always available to the doctor's computer even if it subscribes after the initial publication or a device or applications reboot.

**Control Command Topic (Speed & Incline)**

- **Topic**: `treadmill/{device_id}/speed` or `treadmill/{device_id}/incline`
- **Payload** (`application/senml+json`), e.g., set the speed to 12 km/h:
  ```json
  [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "n": "speed", "u": "m/s", "v": 3.33, "t": 1727535900.000}
  ]
  ```

  and set the incline to 3%:

  ```json
  [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "n": "incline", "u": "/", "v": 0.03, "t": 1727535900.000}
  ]
  ```

  The SenML Record carries the **target value** of the actuator using the same name and unit of the corresponding telemetry. The time `t` reports when the command was issued by the doctor's computer: it allows the treadmill to discard **stale or out-of-order commands** (e.g., a command older than the last one applied) and keeps a consistent temporal history of the actions together with the telemetry.
- **QoS Level**: 2 (ensures exactly once delivery for control commands)
- **Retain Flag**: false (commands are time-sensitive and should not be retained)

These topics allow the doctor's computer to send control commands to the treadmill to adjust speed and incline settings during the workout session.
The QoS level of 2 ensures that each command is delivered exactly once, preventing duplicate adjustments that could confuse the user or disrupt the workout.
The retain flag is set to false to ensure that commands are only executed when they are relevant and timely.

---

### B.4.2 MQTT & Service Mapping

Once the MQTT topics and their configurations are defined, they can be mapped to the respective microservices in the cloud architecture as shown in Figure 3.
This mapping is strategic for the scenario design, as it ensures that each microservice subscribes only to the topics relevant to its functionality, optimizing resource usage and processing efficiency.

In particular we have the mapping described and summarized below:

| Topic / Pattern                             | Purpose                               | Publisher                       | Subscriber(s)                 | Notes |
|---------------------------------------------|---------------------------------------|---------------------------------|--------------------------------|-------|
| `treadmill/+/info`                         | Device metadata (id, sw, manufacturer) | Treadmill                       | Doctor's Computer             | Retained for late subscribers |
| `treadmill/<id>/telemetry/#`               | All telemetry from a treadmill           | Treadmill                       | Doctor's Computer              | Use when a service wants all signals |
| `treadmill/<id>/telemetry/heart_rate`      | Heart-rate stream                     | Treadmill                       | Doctor's Computer              | QoS 2; idempotent processing |
| `treadmill/<id>/telemetry/speed`           | Speed stream                         | | Treadmill                       | Doctor's Computer              | QoS 2; idempotent processing |
| `treadmill/<id>/telemetry/incline`         | Incline stream                       | Treadmill                       | Doctor's Computer              | QoS 2; idempotent processing |
| `treadmill/<id>/speed`                      | Speed control command                 | Doctor's Computer              | Treadmill                      | QoS 2 for critical commands |
| `treadmill/<id>/incline`                    | Incline control command               | | Doctor's Computer              | Treadmill                      | QoS 2 for critical commands |

---

### B.4.3 HTTP RESTful APIs 

In this section, the RESTful APIs for interacting with the Patient Database Service and Results Database Service are defined.

**Base URL:** /sporthealth/api

**Patient APIs**

- GET /patient
  - Description: Retrieve the list of all patients.
  - Response: 200 OK, array of Patient Info objects.
- POST /patient
  - Description: Create a new patient profile.
  - Request: Patient Info payload.
  - Response: 201 Created, created Patient Info object.

- GET /patient/{patient_id}
  - Description: Get detailed data for a specific patient.
  - Response: 200 OK, Patient Info object; 404 Not Found if missing.
- PUT /patient/{patient_id}
  - Description: Update an existing patient profile.
  - Request: Patient Info payload (full or partial).
  - Response: 200 OK, updated Patient Info object; 404 Not Found if missing.
- DELETE /patient/{patient_id}
  - Description: Remove an existing patient.
  - Response: 204 No Content; 404 Not Found if missing.

An example of a Patient Info object:

```json
{
  "patient_id": "0001",
  "name": "Marco", 
  "surname": "Rossi", 
  "age": 35
}
```

**Test Result APIs**

- GET /patient/{patient_id}/results
  - Description: Retrieve all completed test results for a patient.
  - Response: 200 OK, array of Test Result objects.
- POST /patient/{patient_id}/results
  - Description: Create a new test result for a patient.
  - Request: Test Result payload.
  - Response: 201 Created, created Test Result object.

- GET /patient/{patient_id}/results/{result_id}
  - Description: Load detailed data for a specific result.
  - Response: 200 OK, Test Result object; 404 Not Found if missing.
- PUT /patient/{patient_id}/results/{result_id}
  - Description: Update data for a specific result.
  - Request: Test Result payload (full or partial).
  - Response: 200 OK, updated Test Result object; 404 Not Found if missing.
- DELETE /patient/{patient_id}/results/{result_id}
  - Description: Remove a specific result.
  - Response: 204 No Content; 404 Not Found if missing.

An example of a Test Result object keeping the information about heart rate graph data and configuration data can be:

```json
{
  "patient_id": "0001",
  "timestamp": 1578210921,
  "doctor_id": "d0001", 
  "device_id": "treadmill-id-00001",
  "is_success": true,
  "avg_hr": 160,
  "hr_graph_data": [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "bt": 1572121902, "n": "heart-rate", "u": "1/s", "v": 2.333, "t": 0},
    {"n": "heart-rate", "u": "1/s", "v": 2.35, "t": 10},
    {"n": "heart-rate", "u": "1/s", "v": 2.367, "t": 20}
  ],
  "conf_data": [
    {"bn": "urn:dev:org:32473-treadmill-0001:", "bt": 1572121902, "n": "speed", "u": "m/s", "v": 2.22, "t": 0},
    {"n": "incline", "u": "/", "v": 0, "t": 0},
    {"n": "speed", "u": "m/s", "v": 3.89, "t": 20000},
    {"n": "incline", "u": "/", "v": 0.03, "t": 20000}
  ]
}
```

The time series embedded in the Test Result (`hr_graph_data` and `conf_data`) reuse the **same SenML representation** adopted for the MQTT telemetry: the doctor's computer can store the received Records without any transformation, and Base Name and Base Time (`bn`, `bt`) avoid repeating the device identifier and the absolute time in each Record (`t` is relative to `bt`, in seconds).
The summary field `avg_hr` is an application-level value of the Test Result resource (expressed in bpm for the medical report) and not a SenML measurement.
---

# C. Scenario 3 - Industrial Remote Telemetry

![](images/scenario_3_a.png)

**Figure 8:** Schematic representation of an Industrial Remote Telemetry system with high-level components and interactions.

In this third scenario, an industrial remote telemetry system is considered. 
This scenario depicts an **IoT-enabled industrial monitoring ecosystem** that integrates smart sensors and devices with cloud-based analytics and control systems. 
The system enables real-time monitoring of industrial equipment, integration with maintenance and operational data, and long-term performance analysis.

---

## C.1 High-Level Architecture & Main Components

![](images/scenario_3_b.png)

**Figure 9:** Main data categories and flows in the Industrial Remote Telemetry system.

The Figure illustrates an Industrial Remote Telemetry scenario within an IoT architecture. It depicts a connected industrial robot that communicates with multiple cloud-based services over the Internet. These services include anomaly detection, energy consumption monitoring, and device monitoring. 

**- Edge/Local Layer (Industrial Robot)**
  **- Sensors:**
    - Temperature (thermal conditions)
    - Pressure (fluid/gas systems)
    - Electric motor (rotation, direction)
    - Vibration (mechanical health)
    - Energy consumption (power usage)

**- Connectivity Layer**
  - Remote communication between the industrial robot and cloud services via Internet.

**- Analytics & Services**
  - Anomaly Detection Service (real-time alerts) for example based on sensors trends
  - Energy Monitoring Service (usage profiling, efficiency KPIs) to monitor power consumption and optimize energy usage
  - Device Monitoring Service (status, health) to track the overall device health 
  - Notification Service (alerts, maintenance reminders) to send notifications based on analytics results

In this scenario the interactions are similar to the first scenario with publish/subscribe interactions for telemetry data with a unidirectional flow from edge to cloud in 
order to feed the different services with data coming from the industrial robot.

---

## C.2 Data Models

Telemetry data models follow the same **SenML conventions** introduced in Scenario 1 (registered units, primary units preferred, time in seconds).
In the examples the industrial robot is identified by the Base Name `urn:dev:org:32473-robot-0001:`.

**Electric Motor Sensor Data Model**

Captures real-time operational characteristics of the electric motor driving the industrial robot. Used by the Device Monitoring Service for health assessment and by the Anomaly Detection Service for predictive maintenance.
The two quantities are sampled together and share the same Base Time (`bt`).

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `motor-speed` | `1/s` | `v` | Rotational speed of the motor in revolutions per second (e.g., 1500 RPM = `25`) |
| `motor-rotation` | `rad` | `v` | Current rotation angle (position) of the motor shaft in radians |

> **Note:** RPM corresponds to the registered unit `1/min`, which is however NOT RECOMMENDED, while `rad/s` is not registered.
> The speed is therefore published with the event rate unit `1/s` (revolutions per second). Similarly, the angle uses the SI unit `rad`, since `deg` is NOT RECOMMENDED.

**Pressure Sensor Data Model**

Monitors fluid or gas pressure in industrial systems (hydraulic circuits, pneumatic lines, pressurized chambers). Critical for safety and efficiency in manufacturing and process control.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `pressure` | `Pa` | `v` | Pressure in pascal (e.g., 6 bar = `600000`) |

> **Note:** `bar` and `PSI` are not registered SenML units, while `hPa` is only a secondary unit (RFC 8798). The primary unit `Pa` is used.

**Temperature Sensor Data Model**

Monitors thermal conditions of equipment, bearings, motors, and control systems. Essential for preventing overheating failures and optimizing thermal efficiency.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `temperature` | `Cel` | `v` | Temperature in degrees Celsius |

> **Note:** both `Cel` and `K` (kelvin) are registered primary units, while Fahrenheit is not registered.

**Vibration Sensor Data Model**

Captures mechanical vibration characteristics indicating equipment health and operational quality. Vibration analysis is a leading indicator of mechanical failures.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `vibration` | `m/s2` | `v` | Vibration amplitude as acceleration in meters per square second |

> **Note:** the unit depends on the measured quantity: acceleration `m/s2` (note the SenML symbol, not `m/s²`), velocity `m/s` or displacement `m`.
> `mm` is a secondary unit and `mm/s` is not registered, so primary units are used.

**Energy Consumption Sensor Data Model**

Tracks electrical power consumption and energy usage of the industrial robot and associated systems. Used by the Energy Monitoring Service for efficiency profiling, cost tracking, and demand management.

| **Name (`n`)** | **Unit (`u`)** | **Value Field** | **Description** |
|----------------|----------------|-----------------|-----------------|
| `power` | `W` | `v` | Instantaneous electrical power in watt |
| `energy` | `J` | `s` | Cumulative energy consumption in joule (integrated over time) |

> **Note:** the cumulative energy is carried in the SenML **Sum** field (`s`), designed for integrated values over time, while the instantaneous power uses the value field (`v`).
> `kWh` and `Wh` are secondary units (1 kWh = 3,600,000 `J`): the primary unit `J` is used in the telemetry, and the conversion to kWh is left to the Energy Monitoring Service (e.g., for billing reports).

**Device Info Data Model**

Contains metadata about the industrial robot and associated equipment. Used for device fleet management, software updates, warranty tracking, and asset identification.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `id` | String | Unique device identifier (UUID or serial number) for the industrial robot |
| `software_version` | String | Firmware/software version (e.g., "3.2.1-industrial") |
| `manufacturer` | String | Equipment manufacturer name (e.g., "FANUC", "ABB", "Siemens") |
| `manufacturer_device_type` | String | Device model and type (e.g., "CRB-6-90-GiD", "M-710ic/50") |

As in the previous scenarios, the Device Info is descriptive metadata and keeps a plain JSON representation.

---

## C.3 Protocols & Communication

![](images/scenario_3_c.png)

**Figure 9:** Mapping of the MQTT protocol on the target scenario with the broker and the main data flows.

The target scenario in mainly associated to the concept of **Telemetry Data Ingestion** from edge devices to cloud services with a few messages coming from the cloud to the edge associated to 
**notification** messages. In this context, the MQTT protocol is a perfect fit due to its lightweight nature, publish-subscribe model, and efficiency in handling intermittent connectivity common in IoT environments.

The Figure 9 shows how the MQTT protocol can be mapped on the target scenario with the broker and the main data flows. In this case, the MQTT broker can be hosted in the cloud since the main data flows are from the edge to the cloud and edge devices are connected with internet access and the broker can be reached without problems. A deployment where the broker is hosted on the edge could be considered in scenarios where edge devices are connected via local network without internet access or with limited connectivity.

Other protocols could be considered for this scenario such as CoAP or AMQP but MQTT is the most adopted protocol in the IoT industry for telemetry data ingestion scenarios where resource-constrained devices and unreliable networks are common and also data are mainly used for monitoring and analytics purposes by remote cloud services.

---

### C.3.1 MQTT Topics & Data

In this section, the MQTT topics and the associated data payloads for each telemetry type and notification messages are defined. The topics are structured to facilitate easy subscription and filtering by the cloud services.
All telemetry payloads are **SenML Packs** (`application/senml+json`).

**Device Info Topic**

- **Topic**: `device/{device_id}/info`
- **Payload**:
  ```json
  {
    "id": "string",
    "software_version": "string",
    "manufacturer": "string",
    "manufacturer_device_type": "string"
  }
  ``` 
- **QoS Level**: 2 (ensures exactly once delivery for critical metadata)
- **Retain Flag**: true (to keep the latest device info available for new subscribers

This setup allows cloud services to subscribe to the device info topic to obtain metadata about the industrial robot.
The QoS level of 2 ensures that the device information is delivered exactly once, which is crucial for accurate device identification and management.
The retain flag is set to true to ensure that the latest device information is always available to cloud services even if they subscribe after the initial publication or a device reboot or application restart.

**Electric Motor Data Topic**

- **Topic**: `device/{device_id}/telemetry/electric_motor`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-robot-0001:", "bt": 1727535600.120, "n": "motor-speed", "u": "1/s", "v": 25.0},
    {"n": "motor-rotation", "u": "rad", "v": 1.5708}
  ]
  ```
- **QoS Level**: 0 (high-frequency data where occasional loss is acceptable)
- **Retain Flag**: false (electric motor data is time-sensitive and should not be retained)

This topic configuration allows cloud services to efficiently receive and process electric motor data for real-time monitoring of the industrial robot.
The QoS level of 0 ensures that each electric motor reading is delivered at most once, which is sufficient for high-frequency telemetry data where occasional data loss is acceptable. 
The retain flag is set to false to prevent outdated electric motor data from being sent to cloud services.

**Pressure Data Topic**

- **Topic**: `device/{device_id}/telemetry/pressure`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-robot-0001:", "n": "pressure", "u": "Pa", "v": 600000, "t": 1727535600.120}
  ]
  ```
- **QoS Level**: 1 (balances reliability with performance for high-frequency data)
- **Retain Flag**: false (pressure data is time-sensitive and should not be retained)

This topic configuration allows cloud services to efficiently receive and process pressure data for real-time monitoring of the industrial robot.
The QoS level of 1 ensures that each pressure reading is delivered at least once, which is sufficient for high-frequency telemetry data where occasional duplicates can be handled by idempotent processing. The retain flag is set to false to prevent outdated pressure data from being sent to cloud services. 

**Vibration Data Topic**

- **Topic**: `device/{device_id}/telemetry/vibration`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-robot-0001:", "n": "vibration", "u": "m/s2", "v": 0.42, "t": 1727535600.120}
  ]
  ```
- **QoS Level**: 0 (high-frequency data where occasional loss is acceptable)
- **Retain Flag**: false (vibration data is time-sensitive and should not be retained)

This topic configuration allows cloud services to efficiently receive and process vibration data for real-time monitoring of the industrial robot.
The QoS level of 0 ensures that each vibration reading is delivered at most once, which is sufficient for high-frequency telemetry data where occasional data loss is acceptable. 
The retain flag is set to false to prevent outdated vibration data from being sent to cloud services.

**Temperature Data Topic**

- **Topic**: `device/{device_id}/telemetry/temperature`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-robot-0001:", "n": "temperature", "u": "Cel", "v": 58.3, "t": 1727535600.120}
  ]
  ```
- **QoS Level**: 1 (balances reliability with performance for high-frequency data)
- **Retain Flag**: false (temperature data is time-sensitive and should not be retained

This topic configuration allows cloud services to efficiently receive and process temperature data for real-time monitoring of the industrial robot.
The QoS level of 1 ensures that each temperature reading is delivered at least once, which is sufficient for high-frequency telemetry data where occasional duplicates can be handled by idempotent processing. The retain flag is set to false to prevent outdated temperature data from being sent to cloud services.

**Energy Consumption Data Topic**

- **Topic**: `device/{device_id}/telemetry/energy_consumption`
- **Payload** (`application/senml+json`):
  ```json
  [
    {"bn": "urn:dev:org:32473-robot-0001:", "bt": 1727535600.120, "n": "power", "u": "W", "v": 1250.5},
    {"n": "energy", "u": "J", "s": 45810000}
  ]
  ```
- **QoS Level**: 1 (balances reliability with performance for high-frequency data)
- **Retain Flag**: false (energy consumption data is time-sensitive and should not be retained)

This topic configuration allows cloud services to efficiently receive and process energy consumption data for real-time monitoring of the industrial robot.
The QoS level of 1 ensures that each energy consumption reading is delivered at least once, which is sufficient for high-frequency telemetry data where occasional duplicates can be handled by idempotent processing. The retain flag is set to false to prevent outdated energy consumption data from being sent to cloud services.

**Notification Topic**

- **Topic**: `/notification`
- **Payload**:
  ```json
  {
    "message": "string",
    "timestamp": long
  }
  ```
- **QoS Level**: 2 (ensures exactly once delivery for critical notifications)
- **Retain Flag**: false (notifications are time-sensitive and should not be retained)

This topic allows cloud services to send notification messages related to the industrial robot or associated systems and/or any interested subscribers about critical events, maintenance reminders, or alerts.
The QoS level of 2 ensures that each notification message is delivered exactly once, which is crucial for critical alerts that require guaranteed delivery. 
The retain flag is set to false to ensure that notifications are only delivered when they are relevant and

---

### C.3.2 MQTT Topics & Service Mapping

![](images/scenario_3_d.png)

**Figure 10:** Association of the different MQTT topics with the corresponding services in the target scenario.

Once the MQTT topics and their configurations are defined, they can be mapped to the respective microservices in the cloud architecture as shown in Figure 10.
This mapping is strategic for the scenario design, as it ensures that each microservice subscribes only to the topics relevant to its functionality, optimizing resource usage and processing efficiency.

In particular we have the mapping described and summarized below.

| Topic / Pattern                     | Purpose                               | Publisher                       | Subscriber(s)                 | Notes |
|-------------------------------------|---------------------------------------|---------------------------------|--------------------------------|-------|
| `device/+/info`                     | Device metadata (id, sw, manufacturer) | | Industrial Robot                  | Device Monitoring Service       | Retained for late subscribers |
| `device/<id>/telemetry/#`           | All telemetry from a device            | | Industrial Robot                  | Anomaly Detection, Energy Monitoring, Device Monitoring Services | Use when a service wants all signals |
| `device/<id>/telemetry/electric_motor` | Electric motor data stream            | | Industrial Robot                  | Device Monitoring Service, Anomaly Detection Service | QoS 0; idempotent processing |
| `device/<id>/telemetry/pressure`    | Pressure data stream                  | | Industrial Robot                  | Device Monitoring Service, Anomaly Detection Service | QoS 1; idempotent processing |
| `device/<id>/telemetry/vibration`   | Vibration data stream                 | | | Industrial Robot                  | Device Monitoring Service, Anomaly Detection Service | QoS 0; idempotent processing |
| `device/<id>/telemetry/temperature` | Temperature data stream               | | Industrial Robot                  | Device Monitoring Service, Anomaly Detection Service | QoS 1; idempotent processing |
| `device/<id>/telemetry/energy_consumption` | Energy consumption data stream     | | Industrial Robot                  | Energy Monitoring Service        | QoS 1; idempotent processing |
| `/notification`                     | Notification messages                 | Cloud Services                  | Any interested subscribers | QoS 2 for critical notifications |

---

## C.4 Dual-Broker Architecture

![](images/scenario_3_e.png)

**Figure 11:** The same Industrial Remote Telemetry system with a dual-broker architecture for enhanced reliability and scalability and local processing capabilities.

The same Industrial Remote Telemetry system can be designed with a dual-broker architecture for enhanced reliability and scalability and local processing capabilities as shown in Figure 11.
In this architecture, two MQTT brokers are deployed: one on the edge (local broker) and one in the cloud (cloud broker).
The local broker handles communication between the industrial robot and edge-based applications or services, while the cloud broker manages communication with cloud-based services.
This setup allows for local processing of telemetry data, reducing latency and bandwidth usage, while still enabling cloud-based analytics and storage.

The dual-broker architecture also enhances reliability by providing redundancy in case of network disruptions or broker failures.
If the connection to the cloud broker is lost, the local broker can continue to operate and store telemetry data until the connection is restored.

The two brokers can be synchronized using MQTT bridge mode of existing broker solutions or other synchronization mechanisms to ensure that data is consistently shared between the edge and cloud environments. The synchronization can be configured based on specific topics or data types, allowing for selective data sharing and processing. In this scenario topics that can be used for the synchronization can be for example `device/+/info` and `device/+/telemetry/#` allowing the cloud broker to receive all the telemetry data from the edge devices.

---

# D. Scenario 4 - Smart Home Thermostat & HVAC

![](images/scenario_4_a.jpg)

**Figure 12:** Schematic representation of the Smart Home scenario: a thermostat with an indoor temperature sensor in each room, an HVAC system composed of an outdoor compressor unit and one indoor unit for each room (each one with an energy consumption sensor), and a Data Fetcher application collecting data from all the devices.

In this fourth scenario a **Smart Home** is considered, where heterogeneous devices (thermostats and HVAC units, possibly from different manufacturers) cooperate to control the temperature of each room, while a monitoring application collects their data to log the behavioural history of the apartment.
All the devices are connected to the **local network** of the apartment, the control of each room has to work **autonomously** (also without Internet connectivity or cloud services), and new devices can be added over time without reconfiguring the existing applications.

---

## D.1 High-Level Architecture & Main Components

- **Edge Layer (Smart Devices)**
  - **Thermostat** (one for each room):
    - **Sensors:** Indoor Temperature Sensor
    - **Actuators:** Thermostat Switch, to enable or disable the automatic control of the room
    - **Parameters:** Target MIN and MAX Temperatures, defining the desired temperature range, and Target HVAC Unit, identifying the HVAC unit to drive and the **operational mode** (Heating, Air Conditioning)
  - **HVAC Compressor Unit** (outdoor):
    - **Sensors:** Energy Consumption Sensor, Outdoor Temperature Sensor
    - **Actuators:** Engine Actuator (On/Off, default On)
  - **HVAC Room Unit** (one for each room):
    - **Sensors:** Energy Consumption Sensor
    - **Actuators:** Engine Actuator with a multiple status: **operational mode** (Heating, Ventilation, Air Conditioning) and **intensity level** (Off, Low, Medium, High)

- **Connectivity Layer**
  - Local IP network of the apartment (e.g., Wi-Fi, Thread or 6LoWPAN) connecting all the devices and the applications.

- **Application Layer**
  - **User Application** (e.g., a mobile app on the home network): reads the room temperature, configures and switches on/off the thermostats.
  - **Data Fetcher**: finds all the devices of the apartment, collects their measurements (temperatures and energy consumption) and logs the behavioural history of the home.

**Thermostat Behaviour**

When the thermostat is switched **on**, at each new indoor temperature value it compares the measurement with the configured MIN and MAX temperatures and computes the **intensity level** of the associated HVAC room unit according to the configured operational mode:

| Indoor Temperature               | Heating Mode | Air Conditioning Mode |
|----------------------------------|--------------|-----------------------|
| Below the MIN temperature        | High         | Off                   |
| Between MIN and MAX (lower half) | Medium       | Low                   |
| Between MIN and MAX (upper half) | Low          | Medium                |
| Above the MAX temperature        | Off          | High                  |

The control logic is **local** to the thermostat: the room keeps working even if the User Application or the Data Fetcher are not available.
To avoid flooding the HVAC unit with commands, the thermostat sends a new command only when the **computed intensity level changes**.

---

## D.2 Interactions & Data Flows

![](images/scenario_4_d.jpg)

**Figure 13:** Example of interaction among the user, the thermostat (with its internal indoor temperature sensor) and the HVAC unit of the room.

The figure shows a complete interaction between the **User Application**, the **Thermostat** (together with its internal temperature sensor) and the **HVAC Room Unit**:

1. The thermostat is initially **off**: the internal sensor notifies new temperature values, and the thermostat only updates its internal temperature value.
2. The user reads the **room temperature**.
3. The user **configures** the thermostat: MIN and MAX temperatures and the operational mode (e.g., Heating).
4. The user **turns on** the thermostat.
5. At the next internal temperature notification, the thermostat (now **on**) updates its value and **evaluates the HVAC trigger**, applying the behaviour described in the previous section.
6. If a change is required, the thermostat sends a command to the **HVAC unit** to change its operational status.

The interaction between the internal sensor and the thermostat logic is **internal** to the device (e.g., a function call or an internal event), while the other interactions go through the network. In particular, we can identify the following interaction patterns:

- **Request/Response Interaction:**
  - User Application → Thermostat: read the current temperature, read and update the configuration parameters, turn on/off the thermostat.
  - Thermostat → HVAC Room Unit: change the operational status of the unit (**device-to-device** interaction, without any intermediary).
- **Monitoring Interaction:**
  - Data Fetcher → All Devices: find the available devices and their sensors, then receive their measurements (temperatures and energy consumption) every time a new value is available.

---

## D.3 Data Models

![](images/scenario_4_b.jpg)

**Figure 14:** Data structure of the HVAC System: the compressor unit and the indoor units (one for each room), with their sensors and actuators.

![](images/scenario_4_c.jpg)

**Figure 15:** Data structure of the Thermostat: a switch, the configuration parameters and the indoor temperature sensor.

**Temperature Data Model**

Shared by the **Indoor Temperature Sensor** of the thermostat and by the **Outdoor Temperature Sensor** of the compressor unit. Used by the thermostat logic, by the User Application and by the Data Fetcher.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `value` | Double | Temperature measurement |
| `unit` | String | Unit of measure (e.g., "Celsius") |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the reading was taken |

**Energy Consumption Data Model**

Shared by the **Energy Consumption Sensors** of the compressor unit and of the room units. Used by the Data Fetcher to log the energy consumption of the apartment.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `value` | Double | Cumulative energy consumed by the unit |
| `unit` | String | Unit of measure (e.g., "kWh") |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the reading was taken |

**Switch Data Model**

Shared by the **Thermostat Switch** and by the **Engine Actuator** of the compressor unit, both characterized by a simple On/Off status.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `status` | Boolean | On (`true`) / Off (`false`) status |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the command was issued |

**HVAC Room Unit Engine Data Model**

Represents the multiple status of the engine of a room unit, composed of two variables.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `mode` | String | Operational mode (`heating`, `ventilation`, `air_conditioning`) |
| `intensity` | String | Intensity level (`off`, `low`, `medium`, `high`) |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the command was issued |

**Temperature Range Parameter Data Model**

Shared by the **Target MIN** and **Target MAX Temperature** parameters of the thermostat.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `value` | Double | Lower (MIN) or upper (MAX) bound of the desired temperature range |
| `unit` | String | Unit of measure (e.g., "Celsius") |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the parameter was set |

**Operational Mode Parameter Data Model**

Operational mode of the thermostat, used to select the behaviour applied to the associated HVAC unit.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `mode` | String | Operational mode (`heating`, `air_conditioning`) |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the parameter was set |

**Target HVAC Unit Parameter Data Model**

Identifies the HVAC unit driven by the thermostat. It is the key element that allows two devices to cooperate **without hardcoding** their relationship: the thermostat of a room is associated with the HVAC unit of the same room simply by configuring this value.

| **Field** | **Type** | **Description** |
|-----------|----------|-----------------|
| `uri` | String | URI of the engine actuator of the HVAC unit to drive |
| `timestamp` | Long | Unix epoch timestamp (ms) indicating when the parameter was set |

> **Note:** the Target HVAC Unit of Figure 15 groups the target unit and the operational mode. They are modeled as two separate data structures since the operational mode is changed by the user independently from the association with the HVAC unit.

---

## D.4 Protocols & Communication

The characteristics of the scenario drive the choice of the communication protocol:

- the devices are **constrained** (thermostats and HVAC controllers) and connected to a **local network**, and the control of each room must work **without any cloud service or intermediary**;
- the interactions are mainly **request/response** operations on the **state** of the devices: reading a measurement, reading and changing a parameter, changing the status of an actuator;
- the devices cooperate **device-to-device**: the thermostat directly drives the HVAC unit configured in its parameters;
- the Data Fetcher must **find the devices and their capabilities** at runtime (including devices added in the future) and must be **notified** of new measurements without continuously polling the devices.

These requirements naturally lead to a **resource-oriented** design based on **CoAP**:

- each device becomes a **Smart Object** acting as a **CoAP server** that exposes its sensors, actuators and parameters as **resources** with a URI, manipulated through the RESTful methods (GET, PUT, ...);
- a Smart Object can at the same time be a **CoAP client** of other Smart Objects (the thermostat driving the HVAC unit), without the need of a broker as in a publish/subscribe solution such as MQTT;
- the **Observe** option allows the User Application and the Data Fetcher to receive updates of the sensors without polling;
- the **CoRE Link Format** (`/.well-known/core`), multicast discovery and the CoRE Resource Directory make the Smart Objects **self-describing and discoverable**;
- compared to HTTP, CoAP runs over UDP with a compact binary header, it is designed for constrained devices and networks and it natively supports observation and multicast.

### D.4.1 CoAP Resources & Data

In this section each data model is mapped onto one or more **CoAP resources**. Each resource is described by its **URI** and by a **profile** using the CoRE Link Format attributes:

- **Resource Type (`rt`)**: the application-specific semantic type of the resource. Resources with the same meaning share the same `rt` regardless of the device hosting them.
- **Interface Description (`if`)**: the interaction model of the resource: `core.s` (**Sensor**, readable and observable), `core.a` (**Actuator**, readable and changeable to act on the physical world), `core.p` (**Parameter**, a configuration value that can be read and changed).
- **Content-Format (`ct`)**: the representation of the resource. **Telemetry** resources (sensors) use **SenML JSON** (`application/senml+json`, Content-Format `110`) following the conventions introduced in Scenario 1 (registered units, primary units preferred, time in seconds), while **actuation and configuration** resources use plain **JSON** (`application/json`, Content-Format `50`) with the structure of the corresponding data model.

For each resource the supported **methods**, the possibility to **observe** it and the CoAP **message type** used for its exchanges (Confirmable `CON` or Non-confirmable `NON`) are also defined.

![](images/scenario_4_i.jpg)

**Figure 16:** CoAP resource profiles of the HVAC System.

![](images/scenario_4_j.jpg)

**Figure 17:** CoAP resource profiles of the Thermostat.

> **Note:** Figures 16 and 17 report the resource types and interfaces of the Smart Objects. With respect to the Content-Formats shown in the figures, in this design SenML is adopted for telemetry resources and plain JSON for actuators and parameters.

In the examples the devices of a room are identified by the Base Names `urn:dev:org:32473-thermostat-room-01:`, `urn:dev:org:32473-hvac-unit-room-01:` and `urn:dev:org:32473-hvac-compressor-01:`, and the room unit is reachable at `hvac-unit-room-01.local`.

#### Thermostat

**Indoor Temperature Sensor**

- **URI**: `/thermostat/temperature`
- **Resource Type (`rt`)**: `iot.demo.sensor.temperature`
- **Interface (`if`)**: `core.s`
- **Content-Format (`ct`)**: `110` (`application/senml+json`)
- **Methods**: GET
- **Observable**: Yes
- **Message Type**: NON for the notifications (periodic measurements, a lost value is replaced by the next one)
- **Payload**:
  ```json
  [
    {"bn": "urn:dev:org:32473-thermostat-room-01:", "n": "temperature", "u": "Cel", "v": 21.4, "t": 1727535600}
  ]
  ```

The indoor temperature is expressed with the registered unit `Cel` and the time `t` in seconds. It is observed by the User Application and by the Data Fetcher, while the thermostat logic uses it internally to evaluate the HVAC trigger.

**Thermostat Switch**

- **URI**: `/thermostat/switch`
- **Resource Type (`rt`)**: `iot.demo.actuator.switch`
- **Interface (`if`)**: `core.a`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: Yes (the User Application can be notified when the thermostat is switched on/off)
- **Message Type**: CON (a command must not be lost)
- **Payload**:
  ```json
  {
    "status": true,
    "timestamp": 1727535900000
  }
  ```

Actuation requests use **PUT** since each request **replaces the state** of the actuator and is **idempotent**: if a response is lost and the request is retransmitted, the final state of the device is the same.
The `timestamp` of the command (Unix epoch in ms, as in the data model) allows the actuator to discard **stale or out-of-order commands** (e.g., a retransmitted old request arriving after a newer one) and to keep a consistent history of the actions applied to the device.

**Target MIN Temperature Parameter**

- **URI**: `/thermostat/temp-min`
- **Resource Type (`rt`)**: `iot.demo.param.mintemp`
- **Interface (`if`)**: `core.p`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: No
- **Message Type**: CON (a configuration change must not be lost)
- **Payload**:
  ```json
  {
    "value": 20.0,
    "unit": "Cel",
    "timestamp": 1727535900000
  }
  ```

The unit of the parameter uses the same registered symbol adopted for the telemetry (`Cel`), so that the thermostat logic can directly compare it with the measured temperature.

**Target MAX Temperature Parameter**

- **URI**: `/thermostat/temp-max`
- **Resource Type (`rt`)**: `iot.demo.param.maxtemp`
- **Interface (`if`)**: `core.p`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: No
- **Message Type**: CON (a configuration change must not be lost)
- **Payload**:
  ```json
  {
    "value": 23.0,
    "unit": "Cel",
    "timestamp": 1727535900000
  }
  ```

MIN and MAX parameters share the same data model but have different `rt` values, since they have a different meaning for the thermostat logic.

**Operational Mode Parameter**

- **URI**: `/thermostat/mode`
- **Resource Type (`rt`)**: `iot.demo.param.mode`
- **Interface (`if`)**: `core.p`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: No
- **Message Type**: CON (a configuration change must not be lost)
- **Payload**:
  ```json
  {
    "mode": "heating",
    "timestamp": 1727535900000
  }
  ```

**Target HVAC Unit Parameter**

- **URI**: `/thermostat/hvac`
- **Resource Type (`rt`)**: `iot.demo.param.hvac.uri`
- **Interface (`if`)**: `core.p`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: No
- **Message Type**: CON (a configuration change must not be lost)
- **Payload**:
  ```json
  {
    "uri": "coap://hvac-unit-room-01.local/hvac-unit/engine",
    "timestamp": 1727535900000
  }
  ```

The value of this parameter is a **CoAP URI** of a resource hosted by another Smart Object: the thermostat uses it as the target of its requests when it acts as a CoAP client.

#### HVAC Compressor Unit

**Compressor Energy Consumption Sensor**

- **URI**: `/compressor/energy`
- **Resource Type (`rt`)**: `iot.demo.sensor.energy`
- **Interface (`if`)**: `core.s`
- **Content-Format (`ct`)**: `110` (`application/senml+json`)
- **Methods**: GET
- **Observable**: Yes
- **Message Type**: NON for the notifications (periodic measurements, a lost value is replaced by the next one)
- **Payload**:
  ```json
  [
    {"bn": "urn:dev:org:32473-hvac-compressor-01:", "n": "energy", "u": "J", "s": 86400000, "t": 1727535600}
  ]
  ```

The cumulative energy is carried in the SenML **Sum** field (`s`) and expressed in joule (`J`), the registered primary unit (`kWh` is a secondary unit, 1 kWh = 3,600,000 `J`).

**Outdoor Temperature Sensor**

- **URI**: `/compressor/temperature`
- **Resource Type (`rt`)**: `iot.demo.sensor.temperature`
- **Interface (`if`)**: `core.s`
- **Content-Format (`ct`)**: `110` (`application/senml+json`)
- **Methods**: GET
- **Observable**: Yes
- **Message Type**: NON for the notifications (periodic measurements, a lost value is replaced by the next one)
- **Payload**:
  ```json
  [
    {"bn": "urn:dev:org:32473-hvac-compressor-01:", "n": "temperature", "u": "Cel", "v": 8.7, "t": 1727535600}
  ]
  ```

The outdoor temperature sensor shares the same `rt` of the indoor temperature sensor of the thermostat, since they measure the same physical quantity: their different role (indoor vs outdoor) is given by the Smart Object and the path hosting them.

**Compressor Engine Actuator**

- **URI**: `/compressor/engine`
- **Resource Type (`rt`)**: `iot.demo.actuator.hvac.engine`
- **Interface (`if`)**: `core.a`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: Yes
- **Message Type**: CON (a command must not be lost)
- **Payload**:
  ```json
  {
    "status": true,
    "timestamp": 1727535900000
  }
  ```

#### HVAC Room Unit

**Room Unit Energy Consumption Sensor**

- **URI**: `/hvac-unit/energy`
- **Resource Type (`rt`)**: `iot.demo.sensor.energy`
- **Interface (`if`)**: `core.s`
- **Content-Format (`ct`)**: `110` (`application/senml+json`)
- **Methods**: GET
- **Observable**: Yes
- **Message Type**: NON for the notifications (periodic measurements, a lost value is replaced by the next one)
- **Payload**:
  ```json
  [
    {"bn": "urn:dev:org:32473-hvac-unit-room-01:", "n": "energy", "u": "J", "s": 12960000, "t": 1727535600}
  ]
  ```

Sharing the same `rt` of the compressor energy sensor, all the energy sensors of the apartment can be found by the Data Fetcher with a single discovery query.

**Room Unit Engine Actuator**

- **URI**: `/hvac-unit/engine`
- **Resource Type (`rt`)**: `iot.demo.actuator.hvac.unit.engine`
- **Interface (`if`)**: `core.a`
- **Content-Format (`ct`)**: `50` (`application/json`)
- **Methods**: GET, PUT
- **Observable**: Yes
- **Message Type**: CON (a command must not be lost)
- **Payload**:
  ```json
  {
    "mode": "heating",
    "intensity": "medium",
    "timestamp": 1727535900000
  }
  ```

The engine of the compressor and the engine of a room unit have **different** `rt` values since they have different semantics (a simple On/Off vs operational mode and intensity level), and a client must not confuse them.

---

### D.4.2 CoAP Interactions & Service Mapping

Once the resources are defined, the interactions of Figure 13 can be mapped onto CoAP requests.

![](images/scenario_4_e.jpg)

**Figure 18:** The "GET Room Temperature Value" interaction mapped onto CoAP.

**Reading the room temperature:** the User Application acts as a CoAP client of the thermostat. To display the temperature continuously, it can **observe** the resource instead of polling it.

```
GET /thermostat/temperature   (Accept: 110)
2.05 Content
[{"bn": "urn:dev:org:32473-thermostat-room-01:", "n": "temperature", "u": "Cel", "v": 21.4, "t": 1727535600}]
```

![](images/scenario_4_f.jpg)

**Figure 19:** The "UPDATE Min & Max Value + Operational Mode" interaction mapped onto CoAP.

**Configuring the thermostat:** each parameter is a distinct resource updated with a PUT request.

```
PUT /thermostat/temp-min   (Content-Format: 50)   {"value": 20.0, "unit": "Cel", "timestamp": 1727535900000}   ->  2.04 Changed
PUT /thermostat/temp-max   (Content-Format: 50)   {"value": 23.0, "unit": "Cel", "timestamp": 1727535901000}   ->  2.04 Changed
PUT /thermostat/mode       (Content-Format: 50)   {"mode": "heating", "timestamp": 1727535902000}              ->  2.04 Changed
```

With fine-grained resources a single user action ("configure the thermostat") requires three requests; on the other hand, each parameter can be read, changed and discovered independently.

![](images/scenario_4_g.jpg)

**Figure 20:** The "Turn On the Room Thermostat" interaction mapped onto CoAP.

**Turning on the thermostat:** from this moment the thermostat evaluates the HVAC trigger at each new temperature value.

```
PUT /thermostat/switch     (Content-Format: 50)   {"status": true, "timestamp": 1727535960000}   ->  2.04 Changed
```

![](images/scenario_4_h.jpg)

**Figure 21:** The "Change Operational Status" interaction: the thermostat acts as a CoAP client of the HVAC unit.

**Driving the HVAC unit:** when the computed intensity level changes, the **thermostat itself becomes a CoAP client** and sends a PUT request to the engine actuator whose URI is stored in its `/thermostat/hvac` parameter.
A Smart Object is therefore **both a CoAP server**, exposing its resources, **and a CoAP client**, consuming the resources of other Smart Objects to implement device-to-device cooperation.

```
PUT coap://hvac-unit-room-01.local/hvac-unit/engine   (Content-Format: 50)
{"mode": "heating", "intensity": "medium", "timestamp": 1727536020000}
2.04 Changed
```

**Monitoring the apartment:** the Data Fetcher discovers the sensors of each Smart Object and **observes** them (GET with the Observe option), receiving a notification every time a new measurement is available.

In particular we have the mapping described and summarized below:

| Client           | Server                 | Request                                         | Response       | Purpose |
|------------------|------------------------|-------------------------------------------------|----------------|---------|
| User App         | Thermostat             | `GET /thermostat/temperature` (Observe)         | `2.05 Content` | Display the room temperature |
| User App         | Thermostat             | `PUT /thermostat/temp-min`                      | `2.04 Changed` | Configure the lower bound |
| User App         | Thermostat             | `PUT /thermostat/temp-max`                      | `2.04 Changed` | Configure the upper bound |
| User App         | Thermostat             | `PUT /thermostat/mode`                          | `2.04 Changed` | Configure the operational mode |
| User App         | Thermostat             | `PUT /thermostat/hvac`                          | `2.04 Changed` | Associate the thermostat with the HVAC unit of the room |
| User App         | Thermostat             | `PUT /thermostat/switch`                        | `2.04 Changed` | Turn on/off the automatic control |
| Thermostat       | HVAC Room Unit         | `PUT /hvac-unit/engine`                         | `2.04 Changed` | Change mode and intensity of the room unit |
| Data Fetcher     | All Smart Objects      | `GET /.well-known/core?if=core.s`               | `2.05 Content` | Discover the sensors to monitor |
| Data Fetcher     | Thermostat             | `GET /thermostat/temperature` (Observe)         | `2.05 Content` | Log the indoor temperature |
| Data Fetcher     | Compressor Unit        | `GET /compressor/temperature` (Observe)         | `2.05 Content` | Log the outdoor temperature |
| Data Fetcher     | Compressor / Room Unit | `GET /compressor/energy`, `GET /hvac-unit/energy` (Observe) | `2.05 Content` | Log the energy consumption |

---

### D.4.3 Resource Discovery

A client that knows nothing about a Smart Object can discover its resources through the standard `/.well-known/core` resource. An example of response of a thermostat is:

```
GET /.well-known/core
2.05 Content (Content-Format: 40, application/link-format)
</thermostat/temperature>;rt="iot.demo.sensor.temperature";if="core.s";ct=110;obs,
</thermostat/switch>;rt="iot.demo.actuator.switch";if="core.a";ct=50;obs,
</thermostat/temp-min>;rt="iot.demo.param.mintemp";if="core.p";ct=50,
</thermostat/temp-max>;rt="iot.demo.param.maxtemp";if="core.p";ct=50,
</thermostat/mode>;rt="iot.demo.param.mode";if="core.p";ct=50,
</thermostat/hvac>;rt="iot.demo.param.hvac.uri";if="core.p";ct=50
```

The Data Fetcher can use query filters to retrieve only the resources it needs, e.g., `GET /.well-known/core?rt=iot.demo.sensor.energy` to find the energy sensors or `GET /.well-known/core?if=core.s` to find all the sensors to observe and log.
To find the Smart Objects themselves, the Data Fetcher can send the discovery request in **multicast** on the local network (e.g., to the "All CoAP Nodes" address `ff02::fd`), or, in a larger deployment, the Smart Objects can register their resources to a **CoRE Resource Directory**, so that all the devices of the apartment can be found with a single lookup.
