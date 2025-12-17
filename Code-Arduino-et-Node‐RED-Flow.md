# Code Arduino et Node-RED Flow

## Code Arduino - Parties Essentielles

Le code complet (~500 lignes) est dans `src/health_monitor_WITH_GSR.ino`. Voici les parties critiques à comprendre.

### 1. Configuration WiFi et MQTT

```cpp
#include <WiFiS3.h>
#include <PubSubClient.h>

const char* ssid = "Redmi";
const char* password = "Mmmm123@";
const char* mqtt_server = "broker.hivemq.com";
const char* mqtt_topic_data = "health/monitor/data";
const char* mqtt_topic_buzzer = "health/monitor/buzzer";

WiFiClient wifiClient;
PubSubClient mqttClient(wifiClient);
```

### 2. Filtrage GSR (Point Clé)

Le GSR fluctue beaucoup. On fait **la moyenne de 10 mesures** :

```cpp
int readGSRFiltered() {
  long sum = 0;
  for(int i = 0; i < 10; i++) {
    sum += analogRead(A2);  // GSR pin
    delay(5);
  }
  return sum / 10;
}

String getStressLevel(int gsr) {
  if(gsr < 300) return "TRES_CALME";
  else if(gsr < 600) return "CALME";
  else if(gsr < 900) return "NORMAL";
  else if(gsr < 1200) return "STRESS_LEGER";
  else if(gsr < 1500) return "STRESS_MOYEN";
  else return "STRESS_ELEVE";
}
```

### 3. Détection de Chute (MPU6050)

Calcul des angles Pitch/Roll depuis l'accéléromètre :

```cpp
sensors_event_t a, g, temp;
mpu.getEvent(&a, &g, &temp);

float pitch = atan2(a.acceleration.y, a.acceleration.z) * 180 / PI;
float roll = atan2(-a.acceleration.x, a.acceleration.z) * 180 / PI;

String position;
if (abs(pitch) > 70 || abs(roll) > 70) {
    position = "CHUTE";  // ⚠️ ALERTE
} else if (roll > 25) {
    position = "PENCHE_DROITE";
} else if (abs(pitch) < 20 && abs(roll) < 20) {
    position = "NORMAL";
} // ... autres positions
```

**Seuil de chute : 70°**

### 4. Publication JSON via MQTT

```cpp
StaticJsonDocument<512> doc;

doc["timestamp"] = millis();
doc["ecg"]["value"] = analogRead(A0);
doc["ecg"]["connected"] = (digitalRead(10) == 0 && digitalRead(11) == 0);

doc["oximeter"]["heartRate"] = heartRate;
doc["oximeter"]["irValue"] = particleSensor.getIR();
doc["oximeter"]["fingerDetected"] = (irValue > 10000);

doc["gyroscope"]["pitch"] = pitch;
doc["gyroscope"]["roll"] = roll;
doc["gyroscope"]["position"] = position;

doc["gsr"]["value"] = gsrValue;
doc["gsr"]["stressLevel"] = stressLevel;

doc["alerts"]["fall"] = (position == "CHUTE");
doc["alerts"]["hrHigh"] = (heartRate > 100);
doc["alerts"]["highStress"] = (gsrValue > 1200);

String json;
serializeJson(doc, json);
mqttClient.publish(mqtt_topic_data, json.c_str());
```

Exemple de JSON envoyé :
```json
{
  "timestamp": 123456,
  "ecg": {"value": 512, "connected": true},
  "oximeter": {"heartRate": 75, "irValue": 85000, "fingerDetected": true},
  "gyroscope": {"pitch": -5.2, "roll": 12.8, "position": "NORMAL"},
  "gsr": {"value": 683, "stressLevel": "NORMAL"},
  "alerts": {"fall": false, "hrHigh": false, "highStress": false}
}
```

### 5. Contrôle Buzzer via MQTT (Bidirectionnel)

```cpp
void mqttCallback(char* topic, byte* payload, unsigned int length) {
  String msg = "";
  for (unsigned int i = 0; i < length; i++) {
    msg += (char)payload[i];
  }
  
  if (String(topic) == mqtt_topic_buzzer) {
    if (msg == "ON") tone(9, 2000);
    else if (msg == "OFF") noTone(9);
  }
}

void setup() {
  mqttClient.setCallback(mqttCallback);
  mqttClient.subscribe(mqtt_topic_buzzer);
}
```

**Flow :** Dashboard (bouton) → MQTT "ON" → Arduino reçoit → Buzzer sonne

---

## Node-RED Flow

### Architecture

![Flow Node-RED](assets/flow_screenshot.png)

```
[MQTT In] (health/monitor/data)
    ↓
[Function "Process All"] → Parse JSON + Formate
    ↓
    ├─> ECG Gauge + Chart
    ├─> Oximeter Gauges (IR/RED) + Chart
    ├─> Position Text + Temp Gauge + Gyro Chart
    ├─> GSR Gauge + Status + Chart
    └─> Alertes

[Button ON/OFF] → [MQTT Out] (health/monitor/buzzer)
```

### Configuration MQTT

**MQTT In :**
- Server : `broker.hivemq.com:1883`
- Topic : `health/monitor/data`

**MQTT Out :**
- Server : `broker.hivemq.com:1883`
- Topic : `health/monitor/buzzer`

### Fonction "Process All" (Cœur du Flow)

Cette fonction parse le JSON et crée 12 outputs pour les widgets :

```javascript
let data = JSON.parse(msg.payload);

// Output 1 : ECG Gauge
let msgECGGauge = { payload: data.ecg.value };

// Output 2 : ECG Chart
let msgECGChart = {
    payload: {
        series: "ECG",
        x: Date.now(),
        y: data.ecg.value
    }
};

// Output 3-4 : Oximeter Gauges
let msgIR = { payload: data.oximeter.irValue };
let msgRED = { payload: data.oximeter.redValue };

// Output 5 : Finger Status
let msgFinger = {
    payload: data.oximeter.fingerDetected ? 
             '✅ Doigt détecté (IR: ' + data.oximeter.irValue + ')' :
             '❌ Pas de doigt'
};

// Output 6 : Position
let position = data.gyroscope.position;
if (position == "CHUTE") position = "🚨 CHUTE";
else if (position == "NORMAL") position = "✅ NORMAL";
let msgPosition = { payload: position };

// Output 7-8 : GSR
let msgGSR = { payload: data.gsr.value };

let emoji = '🙂';
if (data.gsr.stressLevel == "STRESS_ELEVE") emoji = '😱';
else if (data.gsr.stressLevel == "CALME") emoji = '😌';
let msgStress = { payload: emoji + ' ' + data.gsr.stressLevel };

// Output 9 : Alertes
if (data.alerts.fall) {
    node.warn("🚨 CHUTE DÉTECTÉE !");
}

return [msgECGGauge, msgECGChart, msgIR, msgRED, msgFinger, 
        msgPosition, msgGSR, msgStress, ...];
```

### Dashboard Sections

**6 sections principales :**

1. **Patient** : Formulaire (nom, âge, poids, taille)
2. **ECG** : Jauge (0-1023 mV) + Graphique 10s
3. **Oxymètre** : 2 Jauges (IR/RED) + Status doigt + Graphique 30s
4. **Position** : Texte position + Température + Graphique Pitch/Roll
5. **GSR** : Jauge 5 couleurs (0-2000) + Émoji + Graphique 1min
6. **Contrôles** : Boutons Buzzer ON/OFF

**Accès :** `http://localhost:1880/ui`

### Fichier Flow

Le flow complet est dans `node-red/flow_FINAL_PROPRE.json`

**Import :**
1. Node-RED → Menu ☰ → Import
2. Coller le JSON
3. Deploy

---

## Points Clés à Retenir

✅ **GSR filtré** : Moyenne 10 mesures = valeurs stables  
✅ **Chute** : Pitch ou Roll > 70°  
✅ **JSON structuré** : Facile à parser côté Node-RED  
✅ **MQTT bidirectionnel** : Arduino ↔ Dashboard  
✅ **12 outputs** : Une fonction, tous les widgets  

---

