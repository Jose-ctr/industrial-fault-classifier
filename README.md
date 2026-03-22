# industrial-fault-classifier
AI-based Industrial Machine Fault Detection
Intelligent Industrial Fault Classifier

Overview

This project detects and classifies faults in industrial machines using sensors and AI algorithms.
Project Folder Structure
intelligent-industrial-fault-classifier/
│
├── README.md
├── .gitignore
│
├── hardware/
│   ├── circuit-diagram.png
│   ├── block-diagram.png
│   └── wiring-description.md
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
│
├── software/
│   ├── arduino/
│   │   └── fault_classifier.ino
int currentPin = A0;
int tempPin = A1;
int vibrationPin = 2;
int relayPin = 8;
int buzzerPin = 9;

void setup() {
  Serial.begin(9600);
  pinMode(vibrationPin, INPUT);
  pinMode(relayPin, OUTPUT);
  pinMode(buzzerPin, OUTPUT);
}

void loop() {
  float current = analogRead(currentPin);
  float temp = analogRead(tempPin);
  int vibration = digitalRead(vibrationPin);

  if (current > 800) {
    Serial.println("Overload Fault");
    digitalWrite(relayPin, LOW);
    digitalWrite(buzzerPin, HIGH);
  }
  else if (temp > 150) {
    Serial.println("Overheating Fault");
    digitalWrite(buzzerPin, HIGH);
  }
  else if (vibration == HIGH) {
    Serial.println("Bearing Fault");
    digitalWrite(buzzerPin, HIGH);
  }
  else {
    Serial.println("Normal");
    digitalWrite(relayPin, HIGH);
    digitalWrite(buzzerPin, LOW);
  }

  delay(1000);
}
│   │
│   └── ai-model/
│       ├── fault_classifier.py
│       ├── dataset.csv
│       └── requirements.txt
import pandas as pd
from sklearn.tree import DecisionTreeClassifier

data = {
    'Current': [10,18,9,11,8],
    'Voltage': [415,410,420,415,300],
    'Temp': [45,50,85,50,40],
    'Vibration': [1.2,1.5,1.0,6.5,1.0],
    'Fault': ['Normal','Overload','Overheating','Bearing','Phase Loss']
}

df = pd.DataFrame(data)

X = df[['Current','Voltage','Temp','Vibration']]
y = df['Fault']

model = DecisionTreeClassifier()
model.fit(X, y)

print(model.predict([[12, 415, 90, 1.2]]))
│
├── docs/
│   └── project-report.pdf
│
└── images
system photo 
<img width="1536" height="1024" alt="file_0000000008f0722f8be2cd111b0964ef" src="https://github.com/user-attachments/assets/22819b4a-a3db-445e-bbae-cd90360765f4" />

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

AuthorJoseph Mbui Electrical Engineering 
