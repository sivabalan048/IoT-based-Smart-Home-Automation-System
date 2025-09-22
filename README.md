# IoT-based-Smart-Home-Automation-System
IoT-based Smart Home Automation System allows users to monitor and control home appliances remotely using the internet.
#include <ESP8266WiFi.h>
#include <PubSubClient.h>

const char* ssid = "YOUR_WIFI_SSID";
const char* password = "YOUR_WIFI_PASSWORD";
const char* mqtt_server = "broker.hivemq.com";  // Public MQTT broker

WiFiClient espClient;
PubSubClient client(espClient);

#define RELAY1 D1   // Light
#define RELAY2 D2   // Fan

void setup_wifi() {
  delay(10);
  WiFi.begin(ssid, password);
  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
  }
}

void callback(char* topic, byte* payload, unsigned int length) {
  payload[length] = '\0';
  String command = String((char*)payload);

  if (command == "light_on")  digitalWrite(RELAY1, LOW);   // Active LOW relay
  if (command == "light_off") digitalWrite(RELAY1, HIGH);
  if (command == "fan_on")    digitalWrite(RELAY2, LOW);
  if (command == "fan_off")   digitalWrite(RELAY2, HIGH);
}

void reconnect() {
  while (!client.connected()) {
    if (client.connect("SmartHomeDevice01")) {
      client.subscribe("home/control");  // Listening to commands
    } else {
      delay(5000);
    }
  }
}

void setup() {
  pinMode(RELAY1, OUTPUT);
  pinMode(RELAY2, OUTPUT);
  digitalWrite(RELAY1, HIGH);
  digitalWrite(RELAY2, HIGH);

  setup_wifi();
  client.setServer(mqtt_server, 1883);
  client.setCallback(callback);
}

void loop() {
  if (!client.connected()) reconnect();
  client.loop();

  // Example: Publish status periodically
  static unsigned long lastMsg = 0;
  if (millis() - lastMsg > 5000) {
    lastMsg = millis();
    client.publish("home/status", "Smart Home Running");
  }
}
