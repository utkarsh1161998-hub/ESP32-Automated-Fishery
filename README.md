#include <esp_now.h>
#include <WiFi.h>

// --- Pin Allocations ---
#define PIN_PH_SENSOR       34
#define PIN_DO_SENSOR       35
#define PIN_RELAY_AERATOR   23
#define PIN_FEEDER_TRIGGER  22

// --- Operational Thresholds ---
const float MIN_DISSOLVED_OXYGEN = 4.0; // mg/L
const unsigned long SENSOR_INTERVAL = 5000; // 5 seconds
const unsigned long FEEDING_INTERVAL = 28800000; // 8 hours

// --- Telemetry Structure ---
typedef struct struct_message {
    int node_id;
    float ph;
    float dissolved_oxygen;
    bool aerator_status;
} struct_message;

struct_message telemetryData;
uint8_t gatewayAddress[] = {0x24, 0x0A, 0xC4, 0x81, 0x3E, 0x44}; // Replace with actual Gateway MAC

unsigned long lastSensorRead = 0;
unsigned long lastFeedingTime = 0;

void onDataSent(const uint8_t *mac_addr, esp_now_send_status_t status) {
    // Log transmission status for diagnostics
    Serial.print("\r\nLast Packet Send Status:\t");
    Serial.println(status == ESP_NOW_SEND_SUCCESS ? "Delivery Success" : "Delivery Fail");
}

void setup() {
    Serial.begin(115200);
    
    pinMode(PIN_RELAY_AERATOR, OUTPUT);
    pinMode(PIN_FEEDER_TRIGGER, OUTPUT);
    digitalWrite(PIN_RELAY_AERATOR, LOW); // Default OFF
    digitalWrite(PIN_FEEDER_TRIGGER, LOW);

    // Initialize Wireless Telemetry
    WiFi.mode(WIFI_STA);
    if (esp_now_init() != ESP_OK) {
        Serial.println("Error initializing ESP-NOW");
        return;
    }
    
    esp_now_register_send_cb(onDataSent);
    
    // Register Gateway Peer
    esp_now_peer_info_t peerInfo = {};
    memcpy(peerInfo.peer_addr, gatewayAddress, 6);
    peerInfo.channel = 1;  
    peerInfo.encrypt = false;
    
    if (esp_now_add_peer(&peerInfo) != ESP_OK){
        Serial.println("Failed to add peer");
        return;
    }
    
    telemetryData.node_id = 1; // Unique ID for this specific pond
}

void loop() {
    unsigned long currentMillis = millis();

    // Loop 1: Water Quality Monitoring & Autonomous Failsafe
    if (currentMillis - lastSensorRead >= SENSOR_INTERVAL) {
        lastSensorRead = currentMillis;
        
        // Read and parse analog signals (simulated calculations here)
        telemetryData.ph = analogRead(PIN_PH_SENSOR) * (14.0 / 4095.0); 
        telemetryData.dissolved_oxygen = analogRead(PIN_DO_SENSOR) * (10.0 / 4095.0); 

        // Local Decision Making (Independent of Cloud Connectivity)
        if (telemetryData.dissolved_oxygen < MIN_DISSOLVED_OXYGEN) {
            digitalWrite(PIN_RELAY_AERATOR, HIGH); // Force clear hypoxia threat
            telemetryData.aerator_status = true;
        } else {
            digitalWrite(PIN_RELAY_AERATOR, LOW);
            telemetryData.aerator_status = false;
        }

        // Transmit metrics to Gateway
        esp_err_t result = esp_now_send(gatewayAddress, (uint8_t *) &telemetryData, sizeof(telemetryData));
    }

    // Loop 2: Automated Feeding Schedule
    if (currentMillis - lastFeedingTime >= FEEDING_INTERVAL) {
        lastFeedingTime = currentMillis;
        triggerFeeder();
    }
}

void triggerFeeder() {
    Serial.println("Dispensing feed feed payload...");
    digitalWrite(PIN_FEEDER_TRIGGER, HIGH);
    delay(3000); // Pulse to feeder control board for 3 seconds
    digitalWrite(PIN_FEEDER_TRIGGER, LOW);
}
