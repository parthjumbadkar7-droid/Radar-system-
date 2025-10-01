// Blynk Configuration - MUST be at the top
#define BLYNK_TEMPLATE_ID "TMPL34j8oyqpx"
#define BLYNK_TEMPLATE_NAME "radar system"
#define BLYNK_AUTH_TOKEN "Ri3qIvAfOwAwxquuHgt9n6s0bO0q8U4T"

// Print Blynk debug info
#define BLYNK_PRINT Serial

#include <WiFi.h>
#include <BlynkSimpleEsp32.h>
#include <Adafruit_GFX.h>
#include <Adafruit_ST7735.h>
#include <SPI.h>
#include <ESP32Servo.h>
#include <math.h>

// ===== WiFi credentials - CHANGE THESE TO YOUR NETWORK =====
char ssid[] = "parth jumbadkar";        // Replace with your WiFi network name
char pass[] = "16121333";    // Replace with your WiFi password

// ===== TFT Pins =====
#define TFT_CS    5
#define TFT_RST   22
#define TFT_DC    21
#define TFT_MOSI  23
#define TFT_SCLK  18

Adafruit_ST7735 tft = Adafruit_ST7735(TFT_CS, TFT_DC, TFT_MOSI, TFT_SCLK, TFT_RST);

// ===== Ultrasonic Pins =====
#define TRIG 14
#define ECHO 12

// ===== Servo Pin =====
#define SERVO_PIN 27

// ===== Buzzer Pin =====
#define BUZZER_PIN 32

Servo radarServo;

// ===== Radar Config =====
int centerX = 80;
int centerY = 110;
int maxRadius = 70;
int maxRange = 80;

// ===== Variables =====
float angle = 0;
float sweepSpeed = 1.5;
bool sweepRight = true;
int distance = 0;
long duration;

// Buzzer variables
unsigned long lastBuzzerTime = 0;
bool buzzerState = false;

// Blynk variables
bool systemEnabled = true;
bool buzzerEnabled = true;
int alertThreshold = 20;
unsigned long lastBlynkUpdate = 0;
const unsigned long BLYNK_UPDATE_INTERVAL = 500; // Update every 500ms

// Sweep trail variables
float trailAngles[8];
int trailDistances[8];
int trailBrightness[8];
int trailIndex = 0;

// Previous sweep line coordinates
int prevSweepX = 0;
int prevSweepY = 0;
bool firstSweep = true;

// ===== BLYNK VIRTUAL PINS =====
// V0 - System ON/OFF switch
// V1 - Current distance gauge
// V2 - Current angle gauge  
// V3 - Alert threshold slider
// V4 - Buzzer enable switch
// V5 - Alert status LED
// V6 - WiFi status LED
// V7 - Object detection history graph

// Blynk Virtual Pin handlers
BLYNK_WRITE(V0) {
  systemEnabled = param.asInt();
  Serial.println(systemEnabled ? "System ENABLED" : "System DISABLED");
}

BLYNK_WRITE(V3) {
  alertThreshold = param.asInt();
  Serial.print("Alert threshold set to: ");
  Serial.println(alertThreshold);
}

BLYNK_WRITE(V4) {
  buzzerEnabled = param.asInt();
  if(!buzzerEnabled) {
    digitalWrite(BUZZER_PIN, LOW);
  }
  Serial.println(buzzerEnabled ? "Buzzer ENABLED" : "Buzzer DISABLED");
}

void setup() {
  Serial.begin(115200);
  Serial.println("Starting Radar System with Blynk IoT...");
  
  // Initialize display first
  tft.initR(INITR_BLACKTAB);
  tft.setRotation(1);
  tft.fillScreen(ST77XX_BLACK);
  
  // Show startup message
  tft.setTextColor(tft.color565(255, 255, 0));
  tft.setTextSize(1);
  tft.setCursor(10, 60);
  tft.print("RADAR SYSTEM");
  tft.setCursor(10, 75);
  tft.print("Connecting WiFi...");
  
  // Initialize pins
  pinMode(TRIG, OUTPUT);
  pinMode(ECHO, INPUT);
  pinMode(BUZZER_PIN, OUTPUT);
  digitalWrite(BUZZER_PIN, LOW);
  
  // Servo setup
  radarServo.attach(SERVO_PIN);
  radarServo.write(90);
  delay(500);
  
  // Initialize trail arrays
  for(int i = 0; i < 8; i++) {
    trailAngles[i] = -1;
    trailDistances[i] = 0;
    trailBrightness[i] = 0;
  }
  
  // Connect to WiFi
  Serial.print("Connecting to WiFi: ");
  Serial.println(ssid);
  WiFi.begin(ssid, pass);
  
  // Wait for WiFi connection with display update
  int wifiAttempts = 0;
  while (WiFi.status() != WL_CONNECTED && wifiAttempts < 20) {
    delay(500);
    Serial.print(".");
    wifiAttempts++;
    
    // Update display
    tft.fillRect(10, 90, 140, 10, ST77XX_BLACK);
    tft.setCursor(10, 90);
    tft.print("WiFi attempt: ");
    tft.print(wifiAttempts);
  }
  
  if(WiFi.status() == WL_CONNECTED) {
    Serial.println();
    Serial.print("WiFi connected! IP: ");
    Serial.println(WiFi.localIP());
    
    tft.fillRect(10, 75, 140, 30, ST77XX_BLACK);
    tft.setTextColor(tft.color565(0, 255, 0));
    tft.setCursor(10, 75);
    tft.print("WiFi: Connected");
    tft.setCursor(10, 85);
    tft.print("IP: ");
    tft.print(WiFi.localIP().toString().substring(0, 12));
    
    // Initialize Blynk
    Serial.println("Connecting to Blynk...");
    Blynk.begin(BLYNK_AUTH_TOKEN, ssid, pass);
    
    tft.setCursor(10, 95);
    tft.print("Blynk: Connected");
    Serial.println("Blynk connected successfully!");
    
  } else {
    Serial.println("WiFi connection failed!");
    tft.fillRect(10, 75, 140, 20, ST77XX_BLACK);
    tft.setTextColor(tft.color565(255, 0, 0));
    tft.setCursor(10, 75);
    tft.print("WiFi: FAILED");
    tft.setCursor(10, 85);
    tft.print("Running offline");
  }
  
  delay(2000);
  tft.fillScreen(ST77XX_BLACK);
  drawRadarBase();
  
  // Initialize Blynk widgets
  if(WiFi.status() == WL_CONNECTED) {
    Blynk.virtualWrite(V0, systemEnabled);
    Blynk.virtualWrite(V3, alertThreshold);
    Blynk.virtualWrite(V4, buzzerEnabled);
    Blynk.virtualWrite(V6, 1); // WiFi status LED ON
  }
  
  Serial.println("Radar System Ready!");
}

void loop() {
  // Run Blynk
  if(WiFi.status() == WL_CONNECTED) {
    Blynk.run();
  }
  
  // Only run radar if system is enabled
  if(systemEnabled) {
    // Move servo to current angle
    radarServo.write((int)angle);
    delay(40);
    
    // Get distance reading
    distance = getDistance();
    
    // Handle buzzer (only if enabled)
    if(buzzerEnabled) {
      handleBuzzer();
    } else {
      digitalWrite(BUZZER_PIN, LOW);
    }
    
    // Store current reading in trail
    storeTrailData();
    
    // Draw the sweep effect
    drawSweepTrail();
    
    // Draw main sweep line
    drawMainSweepLine();
    
    // Draw target indicator if close
    drawTargetIndicator();
    
    // Update info
    updateInfo();
    
    // Update Blynk data
    updateBlynkData();
    
    // Move to next angle
    updateAngle();
    
    delay(25);
  } else {
    // System disabled - just run Blynk and show disabled status
    if(WiFi.status() == WL_CONNECTED) {
      Blynk.run();
    }
    
    // Show disabled message
    static unsigned long lastDisabledUpdate = 0;
    if(millis() - lastDisabledUpdate > 1000) {
      tft.fillRect(50, 60, 80, 20, ST77XX_BLACK);
      tft.setTextColor(tft.color565(255, 100, 0));
      tft.setCursor(55, 65);
      tft.print("SYSTEM");
      tft.setCursor(55, 75);
      tft.print("DISABLED");
      lastDisabledUpdate = millis();
    }
    
    delay(100);
  }
}

void updateBlynkData() {
  if(WiFi.status() != WL_CONNECTED) return;
  
  unsigned long currentTime = millis();
  if(currentTime - lastBlynkUpdate >= BLYNK_UPDATE_INTERVAL) {
    
    // Send current readings
    Blynk.virtualWrite(V1, distance); // Distance gauge
    Blynk.virtualWrite(V2, (int)angle); // Angle gauge
    
    // Send alert status
    bool isAlert = (distance <= alertThreshold && distance > 0);
    Blynk.virtualWrite(V5, isAlert ? 1 : 0); // Alert LED
    
    // Send data point for history graph
    if(distance < maxRange) {
      Blynk.virtualWrite(V7, distance);
    }
    
    lastBlynkUpdate = currentTime;
  }
}

int getDistance() {
  digitalWrite(TRIG, LOW);
  delayMicroseconds(2);
  digitalWrite(TRIG, HIGH);
  delayMicroseconds(10);
  digitalWrite(TRIG, LOW);
  
  duration = pulseIn(ECHO, HIGH);
  int dist = duration * 0.034 / 2;
  
  return (dist > maxRange || dist == 0) ? maxRange : dist;
}

void drawRadarBase() {
  // Outer semicircle
  for(int a = 0; a <= 180; a += 2) {
    float rad = a * PI / 180.0;
    int x = centerX + cos(rad) * maxRadius;
    int y = centerY - sin(rad) * maxRadius;
    tft.drawPixel(x, y, tft.color565(0, 180, 0));
  }
  
  // Range circles (every 20cm)
  for(int r = 20; r <= maxRange; r += 20) {
    int pixelR = map(r, 0, maxRange, 0, maxRadius);
    for(int a = 0; a <= 180; a += 3) {
      float rad = a * PI / 180.0;
      int x = centerX + cos(rad) * pixelR;
      int y = centerY - sin(rad) * pixelR;
      tft.drawPixel(x, y, tft.color565(0, 100, 0));
    }
    
    // Range labels
    tft.setTextSize(1);
    tft.setTextColor(tft.color565(0, 80, 0));
    tft.setCursor(centerX + pixelR - 8, centerY - 8);
    tft.print(r);
  }
  
  // Center lines
  for(int a = 0; a <= 180; a += 45) {
    float rad = a * PI / 180.0;
    int x = centerX + cos(rad) * maxRadius;
    int y = centerY - sin(rad) * maxRadius;
    tft.drawLine(centerX, centerY, x, y, tft.color565(0, 120, 0));
  }
  
  // Center point
  tft.fillCircle(centerX, centerY, 2, tft.color565(0, 255, 0));
  
  // Labels
  tft.setTextSize(1);
  tft.setTextColor(tft.color565(0, 200, 0));
  tft.setCursor(5, 5);
  tft.print("RANGE:");
  tft.setCursor(5, 18);
  tft.print("ANGLE:");
  tft.setCursor(5, 31);
  tft.print("MAX: 80cm");
}

void storeTrailData() {
  trailAngles[trailIndex] = angle;
  trailDistances[trailIndex] = distance;
  trailBrightness[trailIndex] = 255;
  
  trailIndex = (trailIndex + 1) % 8;
}

void drawSweepTrail() {
  // Clear previous sweep trail
  if(!firstSweep && prevSweepX != 0 && prevSweepY != 0) {
    tft.drawLine(centerX, centerY, prevSweepX, prevSweepY, ST77XX_BLACK);
  }
  
  // Draw fading sweep trail
  for(int i = 0; i < 8; i++) {
    int index = (trailIndex - i - 1 + 8) % 8;
    if(trailAngles[index] >= 0) {
      
      // Calculate brightness
      int brightness = 255 - (i * 40);
      if(brightness < 0) brightness = 0;
      
      // Draw sweep line for this trail position
      float rad = trailAngles[index] * PI / 180.0;
      int sweepX = centerX + cos(rad) * maxRadius;
      int sweepY = centerY - sin(rad) * maxRadius;
      
      uint16_t color;
      if(i == 0) {
        color = tft.color565(0, 255, 0);
      } else if(i < 2) {
        color = tft.color565(0, brightness, 0);
      } else {
        color = tft.color565(0, brightness/3, 0);
      }
      
      tft.drawLine(centerX, centerY, sweepX, sweepY, color);
      
      // Draw object blip if detected
      if(trailDistances[index] < maxRange) {
        int pixelDist = map(trailDistances[index], 0, maxRange, 8, maxRadius-5);
        int blipX = centerX + cos(rad) * pixelDist;
        int blipY = centerY - sin(rad) * pixelDist;
        
        if(i == 0) {
          // Current detection - bright red blip
          tft.fillCircle(blipX, blipY, 3, tft.color565(255, 0, 0));
          tft.drawCircle(blipX, blipY, 4, tft.color565(255, 100, 0));
        } else if(i < 3) {
          // Recent detection - fading blip
          int blipBrightness = 255 - (i * 80);
          if(blipBrightness > 0) {
            tft.fillCircle(blipX, blipY, 2, tft.color565(blipBrightness, 0, 0));
          }
        } else if(i < 5) {
          // Old detection - small dot
          int dotBrightness = 100 - (i * 25);
          if(dotBrightness > 0) {
            tft.drawPixel(blipX, blipY, tft.color565(dotBrightness, dotBrightness/2, 0));
          }
        }
      }
    }
  }
  
  firstSweep = false;
}

void drawMainSweepLine() {
  // Draw the main bright sweep line
  float rad = angle * PI / 180.0;
  int sweepX = centerX + cos(rad) * maxRadius;
  int sweepY = centerY - sin(rad) * maxRadius;
  
  // Main sweep line - brightest
  tft.drawLine(centerX, centerY, sweepX, sweepY, tft.color565(0, 255, 100));
  
  // Store for next clear
  prevSweepX = sweepX;
  prevSweepY = sweepY;
}

void drawTargetIndicator() {
  // Draw current target if very close
  if(distance < maxRange && distance > 0) {
    float rad = angle * PI / 180.0;
    int pixelDist = map(distance, 0, maxRange, 8, maxRadius-5);
    int targetX = centerX + cos(rad) * pixelDist;
    int targetY = centerY - sin(rad) * pixelDist;
    
    // Pulsing target indicator
    static int pulse = 0;
    pulse = (pulse + 1) % 20;
    
    if(distance <= alertThreshold) { // Use configurable threshold
      // Close target - pulsing red
      int pulseSize = 3 + (pulse > 10 ? 1 : 0);
      tft.fillCircle(targetX, targetY, pulseSize, tft.color565(255, 0, 0));
      tft.drawCircle(targetX, targetY, pulseSize + 2, tft.color565(255, 100, 0));
    } else {
      // Normal target - steady orange
      tft.fillCircle(targetX, targetY, 2, tft.color565(255, 150, 0));
    }
  }
}

void updateInfo() {
  // Clear number areas
  tft.fillRect(50, 5, 70, 10, ST77XX_BLACK);
  tft.fillRect(50, 18, 70, 10, ST77XX_BLACK);
  
  tft.setTextSize(1);
  tft.setTextColor(tft.color565(0, 255, 0));
  
  tft.setCursor(50, 5);
  tft.print(distance);
  tft.print("cm");
  
  tft.setCursor(50, 18);
  tft.print((int)angle);
  tft.print("°");
  
  // Status display in far right corner
  tft.fillRect(135, 5, 25, 45, ST77XX_BLACK);
  tft.setCursor(135, 5);
  
  if(distance <= alertThreshold && distance > 0) {
    tft.setTextColor(tft.color565(255, 0, 0));
    tft.print("PROX");
    tft.setCursor(135, 15);
    tft.print(distance);
    if(buzzerEnabled) {
      tft.setCursor(135, 25);
      tft.print("BUZZ");
    }
  } else if(distance < maxRange) {
    tft.setTextColor(tft.color565(255, 150, 0));
    tft.print("CONT");
    tft.setCursor(135, 15);
    tft.print(distance);
  } else {
    tft.setTextColor(tft.color565(0, 200, 0));
    tft.print("SCAN");
  }
  
  // WiFi status indicator
  tft.setCursor(135, 35);
  if(WiFi.status() == WL_CONNECTED) {
    tft.setTextColor(tft.color565(0, 255, 0));
    tft.print("WiFi");
  } else {
    tft.setTextColor(tft.color565(255, 0, 0));
    tft.print("OFF");
  }
}

void handleBuzzer() {
  if(!buzzerEnabled) {
    digitalWrite(BUZZER_PIN, LOW);
    return;
  }
  
  unsigned long currentTime = millis();
  
  if(distance <= alertThreshold && distance > 0) {
    if(distance <= 10) {
      // Very close - fast beeping
      if(currentTime - lastBuzzerTime > 100) {
        buzzerState = !buzzerState;
        digitalWrite(BUZZER_PIN, buzzerState);
        lastBuzzerTime = currentTime;
      }
    } else {
      // Close - slower beeping
      if(currentTime - lastBuzzerTime > 300) {
        buzzerState = !buzzerState;
        digitalWrite(BUZZER_PIN, buzzerState);
        lastBuzzerTime = currentTime;
      }
    }
  } else {
    digitalWrite(BUZZER_PIN, LOW);
    buzzerState = false;
  }
}

void updateAngle() {
  if(sweepRight) {
    angle += sweepSpeed;
    if(angle >= 180) {
      angle = 180;
      sweepRight = false;
    }
  } else {
    angle -= sweepSpeed;
    if(angle <= 0) {
      angle = 0;
      sweepRight = true;
    }
  }
}
