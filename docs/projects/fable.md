# FABLE – Helper of the Fab Lab

## About It

Fable is a voice-activated bot that helps students in the Fab Lab quickly find the tools and components they need while working on their projects.

## How the System Works

To enable Fable to listen and respond to students, the following hardware components are required:

### 1. ESP32

![ESP32](https://drive.google.com/thumbnail?id=1ULNIRPLs2VAWW6Fv3NCG2bZajJD6hm6P&sz=w800)

### 2. Full-Size Breadboard

![Breadboard](https://drive.google.com/thumbnail?id=1OBUDY50hQ7r4CZHIHxLGvmsgK4wkKnCc&sz=w800)

### 3. INMP441 Microphone

![INMP441](https://drive.google.com/thumbnail?id=1bz_oJUdu0o4eYPeTH6vgKrMdyQLWf2Ub&sz=w800)

### 4. Pushbutton

![Pushbutton](https://drive.google.com/thumbnail?id=1hBzzqWV2MhUbLZg6aD9Ga-ktSXDlbSDT&sz=w800)

### 5. 0.96" I2C OLED Display

![OLED Display](https://drive.google.com/thumbnail?id=1UsO4mJ-xJxVzSmp8dI2MnB5ixxTCGebP&sz=w800)

### 6. Jumper Wires

![Jumper Wires](https://drive.google.com/thumbnail?id=1G52_qu-vW_x-6E1kQpFLteXxPUt-AXDp&sz=w800)

## The Use of Each Component

1. **ESP32:** Runs the program, reads inputs from the button and microphone, and connects to Wi-Fi so Fable can access online services.

2. **Breadboard:** Allows all the electronic components to be connected without soldering. Students can easily test the circuit and fix mistakes.

3. **INMP441 Microphone:** Captures a student's voice and converts the sound into a digital signal that the ESP32 can process.

4. **Pushbutton:** Tells Fable when to start listening. This prevents the bot from accidentally reacting to normal classroom noise or machines running in the background.

5. **0.96" I2C OLED Display:** Displays Fable's answers, such as the tool's zone and the location of a component.

6. **Jumper Wires:** Connect the different electronic components so that they can work together.

## Where I Got This Idea

I came up with this idea after looking around the Fab Lab. I noticed that students sometimes struggle to find the tools and components they need. This inspired me to create Fable to make finding equipment easier and faster.

## How It Will Help Fab Lab Students

Creating Fable will help students save time by reducing the need to search around the lab for tools and components. This will allow them to focus more on their projects and improve their productivity.

## How Do I Add More Tool Names to the Code?

Since I am using an ESP32, the system connects to a Google Spreadsheet that stores the Fab Lab inventory.

This allows me to add more tool names and their locations directly to the spreadsheet without having to edit the main code every time.

## Connecting the Components

![Component Connections](https://drive.google.com/thumbnail?id=15vbUWEW4dvchKURinrigRVZ62XeitVxMeJER3v8OwE8&sz=w800)

## The 3D Design for Fable

![Fable 3D Design](https://drive.google.com/thumbnail?id=1eaARKqucnywhC2O-AyVwqdX5rqYJf8bR&sz=w800)

## Inside the Design

This is the inside layout of the design that I first planned on paper.

![Inside Design](https://drive.google.com/thumbnail?id=1TQr0DaeDFYgjxZrCPKrscvgF1LZcCtjM&sz=w800)

## How It Works.

From the outside of the design there is a cylinder shape button,when you press the shape,the cylinder press the pushbutton.we have to keep pressig the button to use the  INMP441 Microphone so,it recoard our voice and than it takes it back to the ESP32 and decides what to show in the OLED.  

## Why Did I Choose This Kind of Design?

I chose this design because Fable is an AI assistant, similar to Gemini and ChatGPT. Therefore, I wanted to give it a robot-like appearance to make it look friendly, modern, and intelligent.

## The Circuit

![Fable Circuit Diagram](https://drive.google.com/thumbnail?id=1IL2U6SWxwD-CEmHpeoCuUgQ0zbC3e3_R&sz=w800)

## The Code

The following Arduino code is used to control Fable. It connects the ESP32 to Wi-Fi, communicates with the Gemini API, and displays answers on the OLED screen.

```cpp
#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// 1. Wi-Fi and API details
const char* WIFI_SSID = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* GEMINI_API_KEY = "YOUR_GEMINI_API_KEY";

// 2. Pin definitions
#define BUTTON_PIN 4
#define SCREEN_WIDTH 128
#define SCREEN_HEIGHT 64
#define OLED_RESET -1
#define SCREEN_ADDRESS 0x3C

Adafruit_SSD1306 display(
  SCREEN_WIDTH,
  SCREEN_HEIGHT,
  &Wire,
  OLED_RESET
);

// 3. Fab Lab inventory
const char* LAB_INVENTORY =
  "- Prusa 3D Printer: Zone A - North table Station 1 (PLA filament only)\n"
  "- PLA Filament: Zone A - Blue shelf Row 2 (Sorted by color)\n"
  "- Laser Cutter: Zone C - Back room (Ask instructor first)\n"
  "- 3mm Plywood: Zone C - Vertical wooden rack left side\n"
  "- Soldering Iron: Zone B - Center workbench (Turn off after use)\n"
  "- ESP32 & Breadboards: Zone B - Clear bin #5 on yellow shelf\n"
  "- Screwdrivers & Pliers: Zone D - South wall pegboard";

// Display messages on OLED
void showMessage(String title, String body) {
  display.clearDisplay();
  display.setTextSize(1);
  display.setTextColor(SSD1306_WHITE);
  display.setCursor(0, 0);
  display.println(title);
  display.drawLine(0, 10, 128, 10, SSD1306_WHITE);
  display.setCursor(0, 16);
  display.println(body);
  display.display();
}

// Send questions to Gemini
String askFable(String question) {
  if (WiFi.status() != WL_CONNECTED) {
    return "No Wi-Fi connection.";
  }

  HTTPClient http;

  String url =
    "https://generativelanguage.googleapis.com/v1beta/models/"
    "gemini-2.5-flash:generateContent?key="
    + String(GEMINI_API_KEY);

  http.begin(url);
  http.addHeader("Content-Type", "application/json");

  String prompt =
    "You are Fable, a friendly Fab Lab robot assistant. "
    "Answer in ONE very short sentence (max 80 characters) "
    "so it fits on a tiny OLED screen. "
    "Use ONLY this inventory:\n"
    + String(LAB_INVENTORY)
    + "\n\nStudent question: " + question;

  JsonDocument doc;
  doc["contents"][0]["parts"][0]["text"] = prompt;

  String requestBody;
  serializeJson(doc, requestBody);

  int httpResponseCode = http.POST(requestBody);
  String reply = "Error: " + String(httpResponseCode);

  if (httpResponseCode == 200) {
    String response = http.getString();

    JsonDocument resDoc;
    DeserializationError err =
      deserialize
