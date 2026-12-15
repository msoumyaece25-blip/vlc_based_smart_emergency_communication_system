// VLC-BASED SMART EMERGENCY COMMUNICATION SYSTEM
// UNIT B - receiver 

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
