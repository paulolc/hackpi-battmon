# hackpi-battmon

`hackpi-battmon` is a lightweight battery status monitoring and logging tool for the Hackberry Pi (or other Linux-based systems) using the MAX17048 I2C fuel gauge sensor.

## Features

-   **Real-time Logging:** Monitors battery voltage and state of charge (SOC) and logs them to a CSV file.
-   **Terminal Visualization:** Includes a script to visualize battery charge history directly in your terminal with an ASCII-art area chart.
-   **Background Service:** Systemd service configuration for automatic logging on boot.
-   **Log Management:** Includes logrotate configuration to prevent log files from growing indefinitely.

## Hardware Requirements

-   **MAX17048 Fuel Gauge:** Connected via I2C.
-   **Hackberry Pi:** Or any compatible single-board computer with I2C support (default bus: `13`, address: `0x36`).

## Software Requirements

-   Python 3
-   `smbus2` Python library

### Installing Dependencies

```bash
pip3 install smbus2
```

## Installation

### 1. Copy Scripts
Copy the monitoring scripts to `/usr/local/bin` and make them executable:

```bash
sudo cp battmon battmon-plot /usr/local/bin/
sudo chmod +x /usr/local/bin/battmon /usr/local/bin/battmon-plot
```

### 2. Configure Logging
The default log location is `/var/log/battery-status.log`. Ensure the directory exists or adjust the scripts accordingly.

### 3. Set Up Systemd Service
To run the logger as a background service:

```bash
sudo cp service/battmon.service /etc/systemd/system/
sudo cp service/default/battmon.conf /etc/default/battmon
sudo systemctl daemon-reload
sudo systemctl enable battmon.service
sudo systemctl start battmon.service
```

### 4. Set Up Logrotate
To manage log file size:

```bash
sudo cp service/logrotate.d/battmon /etc/logrotate.d/
```

## Usage

### Logging (`battmon`)
The `battmon` script runs the logger. By default, it logs to `/var/log/battery-status.log` every 5 seconds.

If running as a service, check status with:
```bash
systemctl status battmon.service
```

### Visualizing (`battmon-plot`)
Visualize the battery history from the log file at /var/log/battery-status.log

```bash
battmon-plot
```

## Configuration

-   **Log File:** Hardcoded to /var/log/battery-status.log in `battmon`.
-   **I2C Bus/Address:** Currently hardcoded in `battmon` (Bus 13, Address 0x36).
-   **Log Interval:** Hardcoded to 5 seconds in `battmon`.

## Future
-   **Service Config:** `/etc/default/battmon` contains environment variables that can be used for future customization.
