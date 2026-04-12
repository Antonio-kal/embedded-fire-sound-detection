# embedded-fire-sound-detection
Arduino-based system for fire, temperature, humidity, and sound detection



## Photos
<img src="https://github.com/user-attachments/assets/10a3acbd-aab8-480c-ac9d-57316f8946b0" width="350">
<img src="https://github.com/user-attachments/assets/91a106e7-a41d-4e5a-9524-7b45007cb892" width="350">
<img src="https://github.com/user-attachments/assets/e7f04275-a947-4c0d-bbb4-34ad8812056d" width="350">
<img src="https://github.com/user-attachments/assets/1f218d0e-9bfd-42c0-9f15-a3fdb1ae94bd" width="350">
<img src="https://github.com/user-attachments/assets/dcf5be5a-0d53-41d2-ae5a-6a2399e9e89d" width="350">
<img src="https://github.com/user-attachments/assets/51a9d570-3ab9-4ecb-9a29-ed06e563c4bd" width="350">





## Hardware

 - Arduino Uno
 - DHT11 
 - Flame sensor 
 - Sound sensor 
 - Buzzer
 - Breadboard, cables


## Code

```cpp
#include <DHT.h>        //library


#define DHTPIN 2       // declaring where the dht sencor is connected which is digital pin 2
#define DHTTYPE DHT11  // type of sencor

DHT dht(DHTPIN, DHTTYPE);  // initialize the dht sencor


const int analogPin = A0;      // KY-037 sound sensor
const int flameAnalogPin = A1; // flame sencor
const int trouble_led = 4;     // LED pin for trouble
const int no_trouble_led = 7;  // LED pin for no trouble
const int buzzer = 5;          // Buzzer

const int Soundthreshold = 513;         // Sound threshold
const int closeFireThreshold = 100;    // close fire
const int distantFireThreshold = 450;  // distant fire 


void setup() {
  Serial.begin(9600);
  pinMode(trouble_led, OUTPUT);   // declaring the 2 led and the button as output
  pinMode(no_trouble_led, OUTPUT); 
  pinMode(buzzer, OUTPUT);    
  dht.begin();                    // Start the dht sensor
}

void loop() {
  bool trouble = false;  // starting the loop wihtout trouble


  float temperature = dht.readTemperature();    // read temperature and humidity
  float humidity = dht.readHumidity();
  
  int flameValue = analogRead(flameAnalogPin);  // read flame level
  int soundLevel = analogRead(analogPin);       // read sound level 

  Serial.print("Sound Level: ");
  Serial.print(soundLevel);
  Serial.print("   Temperature = ");
  Serial.print(temperature);
  Serial.print("   Humidity = ");
  Serial.print(humidity);
  Serial.print("   Flame Sensor Value: ");
  Serial.print(flameValue);
  Serial.print(" -> ");

  //Flame Detection
  if (flameValue < closeFireThreshold) {
    Serial.println("🔥🔥 CLOSE FIRE DETECTED!");
    tone(buzzer, 4000);
    trouble = true;
  } 
  else if (flameValue < distantFireThreshold) {
    Serial.println("🔥 Distant Fire Detected");
    tone(buzzer, 2000);
    trouble = true;
  } 
  else {
    Serial.println("✅ No Fire");
    noTone(buzzer);
  }

  // Sound
  if (soundLevel > Soundthreshold) {
    Serial.println("🔊  SOUND DETECTED");
    trouble = true;
    if (soundLevel > 527) {
      tone(buzzer, 5000);
    } else {
      tone(buzzer, 2000);
      delay(100);
    }
  } else {
    Serial.println("🔇  NO SOUND DETECTED");
  }

  // turning trouble_led and no_trouble_led on and off
  if (trouble) {
    digitalWrite(trouble_led, HIGH);    
    digitalWrite(no_trouble_led, LOW);    
  } else {
    digitalWrite(trouble_led, LOW);    
    digitalWrite(no_trouble_led, HIGH);   
  }

  delay(500);  
}
```


## Functionality

-if temperature, flamevalue or soundlevel rise above threshold -> buzzer high

-threshold and buzzer tone can be adjusted 

## Future improvements

- OLED screen
- sending data to website

## Licence

MIT License
