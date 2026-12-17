#Fable (Helper of the Fab Lab)

#About It
Fable is a voice-activated bot that helps students in the Fab Lab quickly find the tools and components they need while working on their projects.

#How the System Works
To enable Fable  to talk and listen to students, the following hardware requaried are: 

1.ESP32

![](https://drive.google.com/thumbnail?id=1ULNIRPLs2VAWW6Fv3NCG2bZajJD6hm6P=w400)

2.Full-Size Breadboard

![](https://drive.google.com/thumbnail?id=1OBUDY50hQ7r4CZHIHxLGvmsgK4wkKnCc=w400)

3.INMP441

![](https://drive.google.com/thumbnail?id=1bz_oJUdu0o4eYPeTH6vgKrMdyQLWf2Ub/view?usp=w400)

4.Pushbutton

![](https://drive.google.com/thumbnail?id=1hBzzqWV2MhUbLZg6aD9Ga-ktSXDlbSDT/view?usp=w400)

5.1× 0.96" I2C OLED

![](https://drive.google.com/thumbnail?id=1UsO4mJ-xJxVzSmp8dI2MnB5ixxTCGebP/view?usp=w400)

6.Jumper Wires

![](https://drive.google.com/thumbnail?id=1G52_qu-vW_x-6E1kQpFLteXxPUt-AXDp/view?usp=w400)

#The Use of Each Component

1.ESP32:Runs your code, listens to the button and microphone, and connects to WI-FI so, it can be stroed.

2.Breadboard:It lets you plug in all your parts and connect them with wires. No soldering required and students can easily test or fix mistakes.

3.INMP441:Picks up a student's voice when they ask a question and turns the sound into a clean digital signal so the ESP32 can read.

4.Pushbutton:Tells Fable exactly when to start listening. This prevents the bot from accidentally reacting to normal classroom noise or power tools running in the background.

5.0.96" I2C OLED Display: displays the answer—such as the tool's zone;,location of the component.

6.Jumper Wires:connect the component together to function.

#Where I Got This Idea
I came up with this idea after looking around the Fab Lab.I notice this issue of not finding things in the fab lab when needed the most.

#How It Will Help Fab Lab Students

Creating Fable will help students save time by not having to search around the lab for tools and components, allowing them to focus more on their projects.

#How do I put more tool names in the code?

Sience I am using ESP32 which store the data in a google spread sheet.The spread sheet is connected to the system so, I can directly put the tool name in the sheet.

#Connecting of the component

![](https://drive.google.com/thumbnail?id=15vbUWEW4dvchKURinrigRVZ62XeitVxMeJER3v8OwE8=w400)

The 3D design for the fable bot.

![](https://drive.google.com/thumbnail?id=1eaARKqucnywhC2O-AyVwqdX5rqYJf8bR=w400)

This is the inside of the design that I made it in a paper.

![](https://drive.google.com/thumbnail?id=1TQr0DaeDFYgjxZrCPKrscvgF1LZcCtjM/view?usp=w400) 
#Why Did I Choose This kind of design.

 choose this kind of design because my fable is a AI like gemini and chatgpt so,I design it like a robot.

#The Circuit

![](https://drive.google.com/thumbnail?id=1IL2U6SWxwD-CEmHpeoCuUgQ0zbC3e3_R/view?usp=w400)
 
The Code.

```

#include <WiFi.h>
#include <HTTPClient.h>
#include <ArduinoJson.h>
#include <Wire.h>
#include <Adafruit_GFX.h>
#include <Adafruit_SSD1306.h>

// ---------------- 1. FILL IN YOUR DETAILS ----------------
const char* WIFI_SSID     = "YOUR_WIFI_NAME";
const char* WIFI_PASSWORD = "YOUR_WIFI_PASSWORD";
const char* GEMINI_API_KEY = "YOUR_GEMINI_API_KEY";

// ---------------- 2. PIN DEFINITIONS ----------------
#define BUTTON_PIN   4   // Push-to-Talk button (connected to GPIO 4 & GND)
#define SCREEN_WIDTH 128 // OLED display width, in pixels
#define SCREEN_HEIGHT 64 // OLED display height, in pixels
#define OLED_RESET   -1
#define SCREEN_ADDRESS 0x3C

Adafruit_SSD1306 display(SCREEN_WIDTH, SCREEN_HEIGHT, &Wire, OLED_RESET);

// ---------------- 3. YOUR FAB LAB INVENTORY ----------------
const char* LAB_INVENTORY =
  "- Prusa 3D Printer: Zone A - North table Station 1 (PLA filament only)\n"
  "- PLA Filament: Zone A - Blue shelf Row 2 (Sorted by color)\n"
  "- Laser Cutter: Zone C - Back room (Ask instructor first)\n"
  "- 3mm Plywood: Zone C - Vertical wooden rack left side\n"
  "- Soldering Iron: Zone B - Center workbench (Turn off after use)\n"
  "- ESP32 & Breadboards: Zone B - Clear bin #5 on yellow shelf\n"
  "- Screwdrivers & Pliers: Zone D - South wall pegboard";

// Helper function to print text neatly on the OLED screen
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

// Send a question to Gemini API
String askFable(String question) {
  if (WiFi.status() != WL_CONNECTED) {
    return "No Wi-Fi connection.";
  }

  HTTPClient http;
  String url = "https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent?key=" + String(GEMINI_API_KEY);
  http.begin(url);
  http.addHeader("Content-Type", "application/json");

  String prompt =
    "You are Fable, a friendly Fab Lab robot assistant. "
    "Answer in ONE very short sentence (max 80 characters) so it fits on a tiny OLED screen. "
    "Use ONLY this inventory:\n" + String(LAB_INVENTORY) +
    "\n\nStudent question: " + question;

  // Build JSON payload
  JsonDocument doc;
  doc["contents"][0]["parts"][0]["text"] = prompt;

  String requestBody;
  serializeJson(doc, requestBody);

  int httpResponseCode = http.POST(requestBody);
  String reply = "Error: " + String(httpResponseCode);

  if (httpResponseCode == 200) {
    String response = http.getString();
    JsonDocument resDoc;
    DeserializationError err = deserializeJson(resDoc, response);
    if (!err) {
      reply = resDoc["candidates"][0]["content"]["parts"][0]["text"].as<String>();
      reply.trim();
    } else {
      reply = "JSON parse error.";
    }
  }

  http.end();
  return reply;
}

void setup() {
  Serial.begin(115200);
  pinMode(BUTTON_PIN, INPUT_PULLUP); // Button connects GPIO 4 to GND

  // Start OLED Display (SDA=GPIO 21, SCL=GPIO 22)
  Wire.begin(21, 22);
  if (!display.begin(SSD1306_SWITCHCAPVCC, SCREEN_ADDRESS)) {
    Serial.println("OLED failed! Check wiring (VCC, GND, SDA 21, SCL 22).");
    while (true);
  }

  showMessage("FABLE BOT", "Connecting to Wi-Fi...");

  // Connect to Wi-Fi
  WiFi.begin(WIFI_SSID, WIFI_PASSWORD);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  Serial.println("\nWi-Fi connected!");
  showMessage("FABLE READY!", "Press button or type in Serial Monitor.");
}

void loop() {
  // Option A: Test using the Push-to-Talk button on the breadboard
  if (digitalRead(BUTTON_PIN) == LOW) {
    showMessage("LISTENING...", "Checking inventory...");
    // Sample test question when button is pressed
    String answer = askFable("Where is the PLA filament?");
    Serial.println("Fable: " + answer);
    showMessage("FABLE SAYS:", answer);
    delay(1000); // Prevent double-presses
  }

  // Option B: Type any question in the Arduino Serial Monitor
  if (Serial.available() > 0) {
    String studentQuestion = Serial.readStringUntil('\n');
    studentQuestion.trim();
    if (studentQuestion.length() > 0) {
      showMessage("THINKING...", studentQuestion);
      String answer = askFable(studentQuestion);
      Serial.println("Fable: " + answer);
      showMessage("FABLE SAYS:", answer);
    }
  }
}

