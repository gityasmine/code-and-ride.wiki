# Prérequis

Avant de commencer ce projet, vous devez installer et comprendre plusieurs outils essentiels liés à l’IoT, au prototypage électronique et aux capteurs médicaux.  
Cette page centralise les ressources nécessaires pour préparer votre environnement.

---

## 1️⃣ Installation & outils logiciels

### Environnement de développement
- **Visual Studio Code**  
  👉 Télécharger : https://code.visualstudio.com/download

### Comprendre la communication MQTT
- **Introduction au protocole MQTT**  
  👉 https://nicolassinger.gitlab.io/revealjs/talks/IoT/MQTT/

### Comprendre Node-RED
- **Présentation et concepts de Node-RED**  
  👉 https://nicolassinger.gitlab.io/revealjs/talks/IoT/nodered/

### ⬇️ Installer Node-RED sur votre machine
- **Guide officiel d’installation (Windows)**  
  👉 https://nodered.org/docs/getting-started/windows

### Créer un premier dashboard
- **Tutoriel officiel : flow + dashboard**  
  👉 https://nodered.org/docs/tutorials/first-flow

### Exemple de code réutilisable
- **Repository Node-RED de base**  
  👉 https://github.com/AlCoISIS/TpMqttNodeRed

---

## 2️⃣ Matériel — Prototypage de base

### Microcontrôleur
- **Arduino Uno R4 WiFi**  
  Datasheet 👉 https://cdn.sparkfun.com/assets/e/3/c/f/5/ABX00087-datasheet.pdf

### Connectique & support
- Breadboard **830 points**  
- Câbles Dupont **M-M**  
- Câbles Dupont **M-F**

> 🎯 Objectif : comprendre le microcontrôleur et les connexions avant d’ajouter des capteurs.

---

## 3️⃣ Capteurs & modules — par ordre pédagogique

### 1️⃣ MPU6050 — Gyroscope & accéléromètre
- Pour apprendre I2C + mesure du mouvement  
- Documentation à rechercher  
  *(exemple : Adafruit / Sunfounder)*

### 2️⃣ Capteur de stress — Grove GSR
- Documentation officielle  
  👉 https://wiki.seeedstudio.com/Grove-GSR_Sensor/

### 3️⃣ SparkFun AD8232 — ECG
- Tutoriel complet  
  👉 https://learn.sparkfun.com/tutorials/ad8232-heart-rate-monitor-hookup-guide/all

### 4️⃣ MAX30101 — Oxymètre (à valider)
- Guide SparkFun  
  👉 https://learn.sparkfun.com/tutorials/sparkfun-photodetector-max30101-hookup-guide/all

### 5️⃣ Buzzer actif GT5220 — Alerte sonore (à valider)
- Fiche technique  
  👉 https://www.gotronic.fr/pj-1780.pdf

---

