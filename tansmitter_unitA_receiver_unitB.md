# vlc_based_smart_emergency_communication_system
#*UNIT A CODING* 

// =====================================================
// VLC-BASED SMART EMERGENCY COMMUNICATION SYSTEM
// UNIT A - TRANSMITTER AND ACK RECEIVER
// =====================================================

// ---------------- PIN CONFIGURATION ----------------

#define TX_LED 25
#define RX_SENSOR 35

#define BUTTON 18

#define GREEN_LED 19
#define YELLOW_LED 21
#define RED_LED 22

// ---------------- COMMUNICATION SETTINGS ----------------

#define BIT_TIME 300
#define LIGHT_THRESHOLD 1750

#define PREAMBLE 0xA5

#define ALERT_TYPE 0x01
#define ACK_TYPE 0x02

#define MAX_ATTEMPTS 4

// ---------------- FUNCTION DECLARATIONS ----------------

void sendByte(byte data);
bool receiveByte(byte &data);
void sendPacket(byte type, byte code);
bool receivePacket(byte expectedType, byte &code);
bool waitForACK(byte alertCode);

bool waitForButtonPress(unsigned long timeout);
int getAlertCode();


// =====================================================
// SETUP
// =====================================================

void setup() {

  Serial.begin(115200);

  pinMode(TX_LED, OUTPUT);
  pinMode(RX_SENSOR, INPUT);

  pinMode(BUTTON, INPUT_PULLUP);

  pinMode(GREEN_LED, OUTPUT);
  pinMode(YELLOW_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);

  digitalWrite(TX_LED, LOW);

  digitalWrite(GREEN_LED, LOW);
  digitalWrite(YELLOW_LED, LOW);
  digitalWrite(RED_LED, LOW);

  Serial.println();
  Serial.println("UNIT A READY");
  Serial.println("Waiting for emergency button...");
}


// =====================================================
// SEND ONE BYTE THROUGH VLC
// =====================================================

void sendByte(byte data) {

  // Start bit: LED ON
  digitalWrite(TX_LED, HIGH);
  delay(BIT_TIME);

  // Send 8 data bits (MSB first)
  for (int i = 7; i >= 0; i--) {

    if (data & (1 << i)) {
      digitalWrite(TX_LED, HIGH);
    }
    else {
      digitalWrite(TX_LED, LOW);
    }

    delay(BIT_TIME);
  }

  // Stop bit: LED OFF
  digitalWrite(TX_LED, LOW);
  delay(BIT_TIME);

  // Gap between bytes
  delay(BIT_TIME);
}


// =====================================================
// RECEIVE ONE BYTE THROUGH VLC
// =====================================================

bool receiveByte(byte &data) {

  unsigned long startTime = millis();

  // Wait until light is OFF
  while (analogRead(RX_SENSOR) < LIGHT_THRESHOLD) {

    if (millis() - startTime > 5000) {
      return false;
    }
  }

  // Wait for start bit (light ON)
  while (analogRead(RX_SENSOR) >= LIGHT_THRESHOLD) {

    if (millis() - startTime > 5000) {
      return false;
    }
  }

  // Move to the centre of the first data bit
  delay(BIT_TIME + BIT_TIME / 2);

  data = 0;

  // Read 8 data bits (MSB first)
  for (int i = 7; i >= 0; i--) {

    int sensorValue = analogRead(RX_SENSOR);

    if (sensorValue < LIGHT_THRESHOLD) {
      data |= (1 << i);
    }

    delay(BIT_TIME);
  }

  // Check stop bit at its centre
  delay(BIT_TIME);

  if (analogRead(RX_SENSOR) < LIGHT_THRESHOLD) {
    return false;
  }

  return true;
}


// =====================================================
// SEND COMPLETE PACKET
// =====================================================

void sendPacket(byte type, byte code) {

  byte checksum = type ^ code ^ 0x5A;

  Serial.println("Sending packet...");

  sendByte(PREAMBLE);
  sendByte(type);
  sendByte(code);
  sendByte(checksum);

  digitalWrite(TX_LED, LOW);

  Serial.println("Packet transmission completed.");
}


// =====================================================
// RECEIVE AND VALIDATE COMPLETE PACKET
// =====================================================

bool receivePacket(byte expectedType, byte &code) {

  byte receivedPreamble;
  byte receivedType;
  byte receivedCode;
  byte receivedChecksum;

  if (!receiveByte(receivedPreamble)) {
    return false;
  }

  if (receivedPreamble != PREAMBLE) {
    return false;
  }

  if (!receiveByte(receivedType)) {
    return false;
  }

  if (!receiveByte(receivedCode)) {
    return false;
  }

  if (!receiveByte(receivedChecksum)) {
    return false;
  }

  byte calculatedChecksum =
      receivedType ^ receivedCode ^ 0x5A;

  if (receivedType != expectedType) {
    return false;
  }

  if (receivedChecksum != calculatedChecksum) {
    return false;
  }

  code = receivedCode;

  return true;
}


// =====================================================
// WAIT FOR ACKNOWLEDGEMENT
// =====================================================

bool waitForACK(byte alertCode) {

  Serial.println("Waiting for acknowledgement...");

  byte receivedCode;

  if (receivePacket(ACK_TYPE, receivedCode)) {

    if (receivedCode == alertCode) {

      Serial.println("ACK RECEIVED!");
      return true;
    }
  }

  Serial.println("ACK not received.");
  return false;
}


// =====================================================
// BUTTON PRESS DETECTION WITH DEBOUNCING
// =====================================================

bool waitForButtonPress(unsigned long timeout) {

  unsigned long startTime = millis();

  while (millis() - startTime < timeout) {

    if (digitalRead(BUTTON) == LOW) {

      // Debouncing
      delay(30);

      if (digitalRead(BUTTON) == LOW) {

        // Wait until button is released
        while (digitalRead(BUTTON) == LOW) {
          delay(5);
        }

        // Release debounce
        delay(30);

        return true;
      }
    }

    delay(5);
  }

  return false;
}


// =====================================================
// COUNT BUTTON PRESSES AND IDENTIFY ALERT
// =====================================================

int getAlertCode() {

  int count = 0;

  Serial.println();
  Serial.println("Waiting for button press...");

  // Wait for the first press
  while (!waitForButtonPress(1000)) {
    // Continue waiting
  }

  count++;

  Serial.println("Button press detected.");

  // Count additional presses.
  // Each next press must occur within 700 ms.
  while (waitForButtonPress(700)) {

    count++;

    Serial.print("Button presses: ");
    Serial.println(count);

    // More than 3 presses means invalid input
    if (count > 3) {
      break;
    }
  }

  Serial.print("Total button presses: ");
  Serial.println(count);

  if (count == 1) {
    Serial.println("HELP selected.");
    return 1;
  }

  else if (count == 2) {
    Serial.println("INJURED selected.");
    return 2;
  }

  else if (count == 3) {
    Serial.println("CRITICAL/TRAPPED selected.");
    return 3;
  }

  else {
    return 0;
  }
}


// =====================================================
// MAIN LOOP
// =====================================================

void loop() {

  // Get emergency type from button pattern
  int alertCode = getAlertCode();

  // ---------------------------------------------------
  // INVALID INPUT
  // ---------------------------------------------------

  if (alertCode == 0) {

    Serial.println();
    Serial.println("INVALID INPUT!");
    Serial.println("More than 3 button presses detected.");
    Serial.println("No emergency packet will be transmitted.");

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, LOW);

    digitalWrite(RED_LED, HIGH);
    delay(2000);
    digitalWrite(RED_LED, LOW);

    Serial.println("Please try again.");

    return;
  }


  // ---------------------------------------------------
  // VALID EMERGENCY INPUT
  // ---------------------------------------------------

  Serial.println();
  Serial.println("Emergency button pattern detected!");

  digitalWrite(GREEN_LED, LOW);
  digitalWrite(YELLOW_LED, LOW);
  digitalWrite(RED_LED, LOW);


  // ---------------------------------------------------
  // TRANSMISSION AND AUTOMATIC RETRANSMISSION
  // ---------------------------------------------------

  bool ackReceived = false;

  for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {

    Serial.println();
    Serial.print("Transmission attempt: ");
    Serial.println(attempt);

    // Yellow LED indicates retry
    if (attempt > 1) {

      digitalWrite(YELLOW_LED, HIGH);

      Serial.println("Retransmitting emergency alert...");
    }

    // Send emergency packet
    sendPacket(ALERT_TYPE, alertCode);

    // Turn off yellow LED after transmission
    digitalWrite(YELLOW_LED, LOW);

    // Wait for ACK from Unit B
    if (waitForACK(alertCode)) {

      ackReceived = true;
      break;
    }

    Serial.println("Preparing next attempt...");
  }


  // ---------------------------------------------------
  // ACK SUCCESS
  // ---------------------------------------------------

  if (ackReceived) {

    Serial.println();
    Serial.println("EMERGENCY ALERT DELIVERED!");
    Serial.println("Communication successful.");

    digitalWrite(GREEN_LED, HIGH);
    digitalWrite(YELLOW_LED, LOW);
    digitalWrite(RED_LED, LOW);

    delay(3000);

    digitalWrite(GREEN_LED, LOW);
  }


  // ---------------------------------------------------
  // COMMUNICATION FAILURE
  // ---------------------------------------------------

  else {

    Serial.println();
    Serial.println("COMMUNICATION FAILED!");
    Serial.println("Maximum transmission attempts reached.");

    digitalWrite(GREEN_LED, LOW);
    digitalWrite(YELLOW_LED, LOW);

    digitalWrite(RED_LED, HIGH);

    delay(3000);

    digitalWrite(RED_LED, LOW);
  }


  Serial.println();
  Serial.println("UNIT A READY");
  Serial.println("Waiting for next emergency button press...");
}
#*UNIT B CODING* 

const int RX_SENSOR = 35;
const int TX_LED = 25;

const int HELP_LED = 19;
const int INJURED_LED = 21;
const int CRITICAL_LED = 22;

const int BUZZER = 26;

const int BIT_TIME = 300;
const int LIGHT_THRESHOLD = 1750;

const byte PREAMBLE = 0xA5;
const byte ALERT_TYPE = 0x01;
const byte ACK_TYPE = 0x02;

bool isLightOn() {
  return analogRead(RX_SENSOR) < LIGHT_THRESHOLD;
}

void sendBit(bool value) {
  digitalWrite(TX_LED, value ? HIGH : LOW);
  delay(BIT_TIME);
}

void sendByte(byte data) {

  sendBit(1);

  for (int i = 7; i >= 0; i--) {
    sendBit((data >> i) & 1);
  }

  sendBit(0);

  delay(BIT_TIME);
}

void sendPacket(byte type, byte code) {

  byte checksum = type ^ code ^ 0x5A;

  sendByte(PREAMBLE);
  sendByte(type);
  sendByte(code);
  sendByte(checksum);

  digitalWrite(TX_LED, LOW);
}

bool waitForLevel(bool expected, unsigned long timeout) {

  unsigned long start = millis();

  while (millis() - start < timeout) {

    if (isLightOn() == expected) {
      return true;
    }

    delay(1);
  }

  return false;
}

bool receiveByte(byte &data) {

  if (!waitForLevel(false, 5000)) {
    return false;
  }

  if (!waitForLevel(true, 5000)) {
    return false;
  }

  delay(BIT_TIME + BIT_TIME / 2);

  data = 0;

  for (int i = 0; i < 8; i++) {

    data <<= 1;

    if (isLightOn()) {
      data |= 1;
    }

    if (i < 7) {
      delay(BIT_TIME);
    }
  }

  delay(BIT_TIME);

  if (isLightOn()) {
    return false;
  }

  return true;
}

bool receivePacket(byte &type, byte &code) {

  byte preamble;
  byte checksum;

  if (!receiveByte(preamble)) return false;
  if (!receiveByte(type)) return false;
  if (!receiveByte(code)) return false;
  if (!receiveByte(checksum)) return false;

  if (preamble != PREAMBLE) return false;

  if (checksum != (byte)(type ^ code ^ 0x5A)) {
    return false;
  }

  return true;
}

void clearOutputs() {

  digitalWrite(HELP_LED, LOW);
  digitalWrite(INJURED_LED, LOW);
  digitalWrite(CRITICAL_LED, LOW);
  digitalWrite(BUZZER, LOW);
}

void showAlert(byte code) {

  clearOutputs();

  if (code == 1) {

    Serial.println("EMERGENCY: HELP");
    digitalWrite(HELP_LED, HIGH);

  }
  else if (code == 2) {

    Serial.println("EMERGENCY: INJURED");
    digitalWrite(INJURED_LED, HIGH);

  }
  else if (code == 3) {

    Serial.println("EMERGENCY: CRITICAL/TRAPPED");
    digitalWrite(CRITICAL_LED, HIGH);
  }
}

void setup() {

  Serial.begin(115200);

  pinMode(RX_SENSOR, INPUT);
  pinMode(TX_LED, OUTPUT);

  pinMode(HELP_LED, OUTPUT);
  pinMode(INJURED_LED, OUTPUT);
  pinMode(CRITICAL_LED, OUTPUT);

  pinMode(BUZZER, OUTPUT);

  digitalWrite(TX_LED, LOW);
  clearOutputs();

  Serial.println("UNIT B READY");
  Serial.println("Waiting for emergency alert...");
}

void loop() {

  byte type;
  byte code;

  if (receivePacket(type, code)) {

    if (type == ALERT_TYPE && code >= 1 && code <= 3) {

      Serial.println("Packet received successfully!");

      showAlert(code);

      // Buzzer sounds for one second
      digitalWrite(BUZZER, HIGH);
      delay(1000);
      digitalWrite(BUZZER, LOW);

      Serial.println("Sending acknowledgement...");

      sendPacket(ACK_TYPE, code);

      Serial.println("ACK transmitted!");

      delay(2000);

      clearOutputs();

      Serial.println("Waiting for emergency alert...");
    }
  }
}
