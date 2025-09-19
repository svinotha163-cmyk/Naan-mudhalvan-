# Naan-mudhalvan-
This project demonstrates the use of ESP32 microcontroller to glow an LED. The LED is connected to a GPIO pin and programmed using Arduino IDE. The ESP32 is set to output mode, and the LED glows or blinks through digital control. This beginner project introduces GPIO usage and forms a base for advanced IoT applications.
int a= 2;

void setup() {
  pinMode(a, OUTPUT);
  Serial.begin(115200); 
  Serial.println("ESP32 Light Glow ");
}

void loop() {
  digitalWrite(a, HIGH);  
  delay(1000);                
  digitalWrite(a, LOW);  
  delay(1000);                
}
