# industrial-fault-classifier
AI-based Industrial Machine Fault Detection
Intelligent Industrial Fault Classifier

Overview

This project detects and classifies faults in industrial machines using sensors and AI algorithms.

Features

- Detects overcurrent faults
- Detects overheating
- Detects vibration faults
- Automatic shutdown using relay
- Real-time monitoring

Hardware Used

- Arduino Mega
- Current sensor
- Temperature sensor
- Vibration sensor
- LCD display

Applications

- Industrial automation
- Predictive maintenance
- Smart factories

Author

Joseph Mbui – Electrical Engineering
┌──────────────────────┐
        │   Industrial Motor   │
        └─────────┬────────────┘
                  │
        ┌─────────▼───────────┐
        │     Sensors Layer    │
        │----------------------│
        │ Current Sensor       │
        │ Voltage Sensor       │
        │ Temperature Sensor   │
        │ Vibration Sensor     │
        └─────────┬───────────┘
                  │
        ┌─────────▼───────────┐
        │ Signal Conditioning  │
        │ (Filters, Scaling)   │
        └─────────┬───────────┘
                  │
        ┌─────────▼───────────┐
        │ Microcontroller /    │
        │ PLC (Processing Unit)│
        └─────────┬───────────┘
                  │
        ┌─────────▼───────────┐
        │ Fault Classifier     │
        │ (Rules / AI Model)   │
        └─────────┬───────────┘
                  │
     ┌────────────┼─────────────┐
     │            │             │
┌────▼────┐  ┌────▼────┐  ┌────▼────┐
│  LCD    │  │  Alarm  │  │  Relay  │
│ Display │  │ Buzzer  │  │ Shutdown│
└─────────┘  └─────────┘  └─────────┘
