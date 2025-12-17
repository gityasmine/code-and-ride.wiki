<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Code &amp; Ride - Monitoring Santé pour Cyclistes</h1>
<p><img src="https://claude.ai/chat/assets/main_photo.jpg" alt="Prototype"></p>
<p>Système IoT qui surveille les paramètres vitaux d'un cycliste en temps réel : ECG, fréquence cardiaque, posture, et niveau de stress. Les données sont transmises via MQTT et affichées sur un dashboard Node-RED.</p>
<hr>
<h2>Ce Que Fait le Projet</h2>
<p><strong>5 capteurs connectés</strong> à un Arduino Uno R4 WiFi :</p>
<ul>
<li>📊 <strong>AD8232</strong> : Électrocardiogramme</li>
<li>❤️ <strong>MAX30101</strong> : Oxymètre (rythme cardiaque)</li>
<li>📐 <strong>MPU6050</strong> : Gyroscope (détection chute)</li>
<li>🧠 <strong>Grove GSR</strong> : Niveau de stress</li>
<li>🔊 <strong>Buzzer</strong> : Alerte sonore</li>
</ul>
<p><strong>Architecture :</strong></p>
<pre><code>Arduino (capteurs) → WiFi/MQTT → Broker HiveMQ → Node-RED (dashboard)
</code></pre>
<hr>
<h2>Composants Nécessaires</h2>

Composant | Réf | Prix | Notes
-- | -- | -- | --
Arduino Uno R4 WiFi | ABX00087 | ~30€ | WiFi intégré
AD8232 ECG | SEN-12650 | ~25€ | ⚠️ 3.3V uniquement
MAX30101 Oxymètre | - | ~8€ | ⚠️ 3.3V uniquement
MPU6050 Gyroscope | - | ~5€ | 5V
Grove GSR | 101020052 | ~15€ | 5V
Buzzer GT5220 | - | ~8€ | 5V
Breadboard + câbles | - | ~15€ | -
TOTAL |   | ~106€ |  


<hr>
<h2>Schéma de Câblage</h2>
<pre><code>ARDUINO UNO R4 WIFI
├─ 3.3V  → AD8232 VCC, MAX30101 VIN
├─ 5V    → MPU6050 VCC, GSR Red, Buzzer VCC
├─ GND   → Tous les GND
├─ A0    → AD8232 OUTPUT
├─ A2    → GSR Yellow
├─ A4    → MAX30101 SDA, MPU6050 SDA (bus I2C partagé)
├─ A5    → MAX30101 SCL, MPU6050 SCL (bus I2C partagé)
├─ D9    → Buzzer Signal
├─ D10   → AD8232 LO+
└─ D11   → AD8232 LO-
</code></pre>
<p><strong>Adresses I2C :</strong></p>
<ul>
<li>MAX30101 : <code>0x57</code></li>
<li>MPU6050 : <code>0x68</code></li>
</ul>
<p><strong>⚠️ Important :</strong> AD8232 et MAX30101 fonctionnent UNIQUEMENT en 3.3V (grillent à 5V)</p>
<h3>Test I2C Scanner</h3>
<p>Pour vérifier que les capteurs I2C sont bien détectés :</p>
<pre><code class="language-cpp">#include &lt;Wire.h&gt;

void setup() {
  Wire.begin();
  Serial.begin(115200);
}

void loop() {
  for (byte i = 8; i &lt; 120; i++) {
    Wire.beginTransmission(i);
    if (Wire.endTransmission() == 0) {
      Serial.print("Device found at 0x");
      Serial.println(i, HEX);
    }
  }
  delay(5000);
}
</code></pre>
<p>Résultat attendu : <code>0x57</code> (MAX30101) et <code>0x68</code> (MPU6050)</p>
<hr>
<h2>Prérequis Logiciels</h2>
<p><strong>À installer (liens uniquement, pas de détails) :</strong></p>
<ul>
<li><strong>PlatformIO</strong> : https://platformio.org/install</li>
<li><strong>Node-RED</strong> : https://nodered.org/docs/getting-started/</li>
<li><strong>MQTT Broker</strong> : On utilise <code>broker.hivemq.com</code> (public, gratuit, pas d'installation)</li>
</ul>
<p><strong>Librairies Arduino (auto-installées par PlatformIO) :</strong></p>
<pre><code class="language-ini">[env:uno_r4_wifi]
platform = renesas-ra
board = uno_r4_wifi
framework = arduino
lib_deps = 
    knolleary/PubSubClient@^2.8
    bblanchon/ArduinoJson@^6.21.3
    sparkfun/SparkFun MAX3010x Pulse and Proximity Sensor Library@^1.1.2
    adafruit/Adafruit MPU6050@^2.2.4
</code></pre>
<hr>
<h2>Tutoriels Utiles</h2>
<ul>
<li><strong>MQTT Basics</strong> : https://randomnerdtutorials.com/what-is-mqtt-and-how-it-works/</li>
<li><strong>ESP32 MQTT</strong> : https://randomnerdtutorials.com/esp32-mqtt-publish-subscribe-arduino-ide/</li>
<li><strong>Node-RED Dashboard</strong> : https://randomnerdtutorials.com/getting-started-node-red-dashboard/</li>
<li><strong>AD8232 Hookup</strong> : https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide</li>
</ul>
<hr>
<p><a href="https://claude.ai/chat/Arduino-Code-and-Flow">Code Arduino ▶️</a></p></body></html><!--EndFragment-->
</body>
</html># Code & Ride - Monitoring Santé pour Cyclistes

![Prototype](assets/main_photo.jpg)

Système IoT qui surveille les paramètres vitaux d'un cycliste en temps réel : ECG, fréquence cardiaque, posture, et niveau de stress. Les données sont transmises via MQTT et affichées sur un dashboard Node-RED.

---
