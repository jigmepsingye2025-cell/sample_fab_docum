# Water Level Alarm

## What Does It Do?

This alarm system is designed to detect the water level in a plant pot, garden, water container, or agricultural field. It alerts users when the water reaches a certain level using a buzzer and an LED.

## Components of the System

### 1. 9V Battery

![9V Battery](https://drive.google.com/thumbnail?id=1AqFYZW0XfxcRtG9VncIQYObad3kcArtP&sz=w800)

### 2. Active Buzzer

![Active Buzzer](https://drive.google.com/thumbnail?id=1Pm7bsQ2WZQk0zW4bZRakjtp7WBWO3mwX&sz=w800)

### 3. LED

![LED](https://drive.google.com/thumbnail?id=1oQ8_ynDadZMqZo58MVzkFKlsQhNoiSny&sz=w800)

### 4. NPN Transistor

![NPN Transistor](https://drive.google.com/thumbnail?id=1beXJf1Kkl8aETgomRneUedSh8Kw9KIek&sz=w800)

### 5. 1kΩ Resistor

![1k Ohm Resistor](https://drive.google.com/thumbnail?id=162Ng-Q4yKjt1CU62Jt6J3T_Tsyy0wkhp&sz=w800)

### 6. Pieces of Insulated Copper Wire

![Copper Wires](https://drive.google.com/thumbnail?id=1dzhjNvet2-CKwh_-XrD1DC1r_QGFXIBx&sz=w800)

### 7. Breadboard

![Breadboard](https://drive.google.com/thumbnail?id=1OBUDY50hQ7r4CZHIHxLGvmsgK4wkKnCc&sz=w800)

## Use of Each Component

1. **Breadboard:** Holds all the components in place and connects them using tiny metal tracks inside. No glue, tape, or soldering is required.

2. **9V Battery:** Provides the electrical power needed to make the whole circuit work.

3. **Two Wire Probes:** Sit inside the water container and act as sensors. When water touches both metal tips, it allows a small electrical signal to pass through.

4. **NPN Transistor:** Acts like an automatic switch. When it receives a small signal from the water probes, it switches on and allows current to flow through the buzzer.

5. **1kΩ Resistor:** Limits the electrical current going into the transistor to help protect it.

6. **Active Buzzer:** Produces a beeping sound to warn users when the water reaches the sensor wires.

7. **LED:** Lights up at the same time as the buzzer so users can also see the alarm. A suitable current-limiting resistor, such as 330Ω, should be used with the LED.

## Component Connections

![Water Level Alarm Circuit Connections](https://drive.google.com/thumbnail?id=1BUGf2x4xq1XCl2ku5P6-NqJFF7BfKTfGa3aGjueaThg&sz=w800)

## How It Works

Tap water can conduct a small amount of electricity because it contains dissolved minerals.

When the water touches both wire probes, a small electrical signal passes through the water and reaches the transistor.

The transistor acts like an automatic switch. When it turns on, it allows current to flow through the buzzer and LED.

As a result, the buzzer makes a sound and the LED lights up, warning the user that the water has reached the sensor level.

## Why Did I Choose This Project?

I chose this project because farmers and people who take care of plants sometimes make mistakes by giving their plants too much or too little water. This can affect plant growth and may even cause plants to die.

My project aims to help people monitor water levels and know when the water reaches a certain level. This can make watering plants and managing water easier.

## The Code

The following Arduino code controls the water level alarm. It reads the signal from the water sensor and activates the buzzer and LED when water is detected.

```cpp
// Pin connections
const int waterSensorPin = 2; // Water probe signal connected to pin 2
const int buzzerPin = 8;      // Buzzer connected to pin 8
const int ledPin = 9;         // LED connected to pin 9

void setup() {
  pinMode(waterSensorPin, INPUT);
  pinMode(buzzerPin, OUTPUT);
  pinMode(ledPin, OUTPUT);
}

void loop() {
  int waterDetected = digitalRead(waterSensorPin);

  if (waterDetected == HIGH) {
    // Water detected: turn alarm ON
    digitalWrite(buzzerPin, HIGH);
    digitalWrite(ledPin, HIGH);
  } 
  else {
    // No water detected: turn alarm OFF
    digitalWrite(buzzerPin, LOW);
    digitalWrite(ledPin, LOW);
  }
}
```

## Conclusion

This water level alarm is a simple and useful project that can help people monitor water levels. It uses basic electronic components to detect water and provide both sound and visual warnings..
