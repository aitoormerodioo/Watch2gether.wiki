# Watch2gether Wiki

Welcome to the Watch2gether Wiki! Here, you'll find all the necessary information to understand, install, and use this IoT project effectively. Explore the sections below for detailed guidance.

---

## **1. Introduction**
Watch2gether is an IoT system designed to mitigate loneliness and promote health by enabling physical activities with a friend or family member remotely. Using sensors, MQTT communication, and real-time visualization, Watch2gether connects users and encourages collaboration during exercise sessions.

### Key Features:
- Real-time heart rate monitoring.
- Accelerometer-based performance comparison.
- Double-tap notification system.
- LED visual indicators for performance feedback.
- Weather integration for activity planning.

---

## **2. Installation Guide**

### Raspberry Pi Setup:
1. **Hardware Setup:**
   - Connect the heart rate sensor, accelerometer, and touch sensor to the Raspberry Pi GPIO pins.
2. **Software Installation:**
   - Install Python and required libraries:
     ```bash
     sudo apt update
     sudo apt install python3-pip
     pip install paho-mqtt influxdb
     ```
3. **Scripts to Run:**
   - `sensors_data.py`: Captures sensor data and publishes it via MQTT.
   - `weather_api_data.py`: Publishes weather data to MQTT (configure in crontab).
   - `led_sub.py`: Subscribes to accelerometer data and controls LEDs.

### MQTT Server Setup:
1. Install Mosquitto:
   ```bash
   sudo apt install mosquitto mosquitto-clients
   ```
2. Start the MQTT broker:
   ```bash
   mosquitto
   ```

### InfluxDB and Grafana Setup:
1. Install InfluxDB and Grafana following their respective guides.
2. Configure InfluxDB to store data received from `servidor.py`.
3. Connect Grafana to InfluxDB for advanced visualization.

### Flask Server Setup:
1. Install Flask:
   ```bash
   pip install flask
   ```
2. Run the Flask app:
   ```bash
   python app.py
   ```
3. Access the web interface to monitor heart rate data.

---

## **3. Usage Guide**

### Running the System:
- **On the Raspberry Pi:**
  - Run all three scripts: `sensors_data.py`, `weather_api_data.py`, and `led_sub.py`.
  - Ensure `weather_api_data.py` is scheduled in crontab for periodic execution.
- **On the Server:**
  - Start Mosquitto and InfluxDB.
  - Run `servidor.py` to process MQTT messages and store data in InfluxDB.
- **Visualization:**
  - Open Grafana to view detailed metrics.
  - Use the Flask web interface for heart rate monitoring.

### Example Workflow:
1. Start all Raspberry Pi scripts.
2. Start the MQTT server and InfluxDB.
3. Open the Flask interface to monitor real-time data.
4. Analyze historical performance on Grafana.

---

## **4. System Architecture**

### Components:
1. **Raspberry Pi:**
   - Collects data from sensors and publishes it to MQTT.
2. **MQTT Server:**
   - Acts as the communication backbone.
3. **InfluxDB:**
   - Stores sensor data efficiently.
4. **Grafana:**
   - Provides advanced visualization.
5. **Flask Server:**
   - Displays real-time heart rate data.

### Data Flow:
1. Sensor data → MQTT → InfluxDB → Flask/Grafana.
2. Accelerometer data → MQTT → LED control.

---

## **5. Sensors and Features**

### Sensors Used:
- **Heart Rate Sensor:** Monitors heart rate in real-time.
- **Accelerometer:** Tracks motion and compares user performance.
- **Touch Sensor:** Enables double-tap notifications.

### Features:
- LED feedback for performance levels.
- Real-time weather updates via an API.
- Data visualization with Flask and Grafana.

---

## **6. FAQ (Frequently Asked Questions)**

### Troubleshooting:
- **Why is MQTT not working?**
  - Ensure Mosquitto is running and configured correctly.
- **Why can't I see data in Grafana?**
  - Verify InfluxDB is receiving data from `servidor.py`.
- **Why isn't the LED responding?**
  - Check the MQTT topic subscription in `led_sub.py`.

---



## **8. Reflection and Future Work**

### Learnings:
This project provided hands-on experience with:
- IoT systems and sensor integration.
- MQTT communication.
- Real-time data visualization.

### Future Enhancements:
- Adding more sensors (e.g., GPS).
- Developing a mobile app for easier access.
- Improving the synchronization and notification system.

---

## **9. Resources**

- [Flask Documentation](https://flask.palletsprojects.com/)
- [MQTT Protocol](https://mqtt.org/)
- [InfluxDB Documentation](https://docs.influxdata.com/)
- [Grafana Tutorials](https://grafana.com/docs/)

---



