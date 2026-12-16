# RFID Card System

## About the Project
This project is an RFID card attendance system where you scan your card, and the system senses the card and marks you as attended.

## Components of the RFID Card System
1. RFID card
2. Metro board
3. Jumper wires
4. buzzer
5. LEDs (blue and red)
6. RC522 RFID reader
7. bread board 
8. ESP 32

## Why I Chose This Project
I chose this project because these days students are skipping classes when teachers are not taking attendance. I made this system so no one can skip class. Another reason is that teachers use paper to take attendance. This project helps prevent paper waste and helps teachers take attendance even if they forget to bring the attendance sheet.

This was my 3D design for my RFID card

![](https://drive.google.com/thumbnail?id=1FvnhXxItUgZsj58V0E3B7ai387Y6Ho2T&sz=w400)
 
 With a help of a friend (ahawash) calculated the design to fit the component of the RFID smart card

 Where Did I Get The Idea Of The Design.

 I got this idea from sir anith design,he was also using RFID card for his project.

![](https://drive.google.com/thumbnail?id=1j7COj3jJWpaBcBdpS779ELBhpKhkU2D0&sz=w400)
 
 we maesured the component fitting so there would be no mistake.

 ![](https://drive.google.com/thumbnail?id=1LId-miIzHKJAx5OmiZdq0riV1_GiMzoh&sz=w400)

 THE CODE SIMULATION
 -

 How Does The Code Work?
 
 step by step peoccess:
 -

 step 1. = The RFID reader scan the RFID card.

 step 2. = Tells the ESP32 which pins the RFID reader, Blue LED, Red LED, and buzzer are plugged into.

 step 3. = Keeps a saved list of allowed card IDs(to add your own cards, scan them first, copy the ID shown on your screen, and paste it into this list).

 step 4. = After getting the information it creates a spreadsheet file to store the data.

 step 5. = Compares the scanned card ID against your approved list

attended(turn on the blue led to show you are attended)
Not attended(turn on the red led to show you are not attended)

This Is The Code For The RFID System
-

````
#include <SPI.h>
#include <MFRC522.h>
#include <FS.h>
#include <LittleFS.h>

// Pin Definitions
#define SS_PIN    5   // SDA pin on RC522
#define RST_PIN   22  // RST pin on RC522
#define BLUE_LED  2   // Access Granted LED
#define RED_LED   4   // Access Denied LED
#define BUZZER    15  // Buzzer pin

MFRC522 mfrc522(SS_PIN, RST_PIN);

// List of authorized card UIDs (Replace these with your actual card UIDs)
String authorizedCards[] = {
  "A1 B2 C3 D4",
  "12 34 56 78"
};
int totalAuthorized = 2; // Number of cards in the list above

void setup() {
  Serial.begin(115200);
  SPI.begin();
  mfrc522.PCD_Init(); // Initialize RC522 reader

  // Set LED and Buzzer pins as outputs
  pinMode(BLUE_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);
  pinMode(BUZZER, OUTPUT);

  // Initialize internal flash storage (LittleFS)
  if (!LittleFS.begin(true)) {
    Serial.println("Storage Mount Failed!");
    return;
  }

  // Create the attendance CSV file with headers if it doesn't exist yet
  if (!LittleFS.exists("/attendance.csv")) {
    File file = LittleFS.open("/attendance.csv", FILE_WRITE);
    if (file) {
      file.println("Card_UID,Status,Time_Since_Boot_Seconds");
      file.close();
    }
  }

  Serial.println("System Ready. Scan your RFID card...");
}

void loop() {
  // 1. Check if a new card is near the reader
  if (!mfrc522.PICC_IsNewCardPresent() || !mfrc522.PICC_ReadCardSerial()) {
    return;
  }

  // 2. Read and format the card's Unique ID (UID)
  String scannedUID = "";
  for (byte i = 0; i < mfrc522.uid.size; i++) {
    if (mfrc522.uid.uidByte[i] < 0x10) scannedUID += "0";
    scannedUID += String(mfrc522.uid.uidByte[i], HEX);
    if (i < mfrc522.uid.size - 1) scannedUID += " ";
  }
  scannedUID.toUpperCase();

  Serial.print("Card Scanned: ");
  Serial.println(scannedUID);

  // 3. Check if the scanned UID is in the authorized list
  bool isAuthorized = false;
  for (int i = 0; i < totalAuthorized; i++) {
    if (scannedUID == authorizedCards[i]) {
      isAuthorized = true;
      break;
    }
  }

  // 4. Grant or Deny Access and Log Data
  if (isAuthorized) {
    grantAccess(scannedUID);
  } else {
    denyAccess(scannedUID);
  }

  // Halt the card so it doesn't read repeatedly in a split second
  mfrc522.PICC_HaltA();
  mfrc522.PCD_StopCrypto1();
  delay(1500);
}

// Function for Authorized Cards
void grantAccess(String uid) {
  Serial.println("STATUS: Access Granted!");
  logAttendance(uid, "GRANTED");

  digitalWrite(BLUE_LED, HIGH);
  tone(BUZZER, 2000, 200); // Short high beep
  delay(1000);
  digitalWrite(BLUE_LED, LOW);
}

// Function for Unauthorized Cards
void denyAccess(String uid) {
  Serial.println("STATUS: Access Denied!");
  logAttendance(uid, "DENIED");

  digitalWrite(RED_LED, HIGH);
  tone(BUZZER, 500, 800); // Long low warning buzz
  delay(1000);
  digitalWrite(RED_LED, LOW);
}

// Function to save data into ESP32 internal memory
void logAttendance(String uid, String status) {
  File file = LittleFS.open("/attendance.csv", FILE_APPEND);
  if (file) {
    unsigned long seconds = millis() / 1000;
    file.println(uid + "," + status + "," + String(seconds));
    file.close();
    Serial.println("Saved to memory.");
  } else {
    Serial.println("Failed to save data.");
  }
}


