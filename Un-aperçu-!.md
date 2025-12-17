# Aperçu du Système ![alt](url)

Ce projet repose sur une architecture modulaire permettant de mesurer en continu plusieurs paramètres physiologiques du cycliste et de détecter les situations à risque. L’ensemble des capteurs est orchestré par une carte Arduino et les données sont traitées puis affichées via Node-RED.

---

## 🎯 Objectif du système

- Mesurer les constantes vitales (ECG, rythme cardiaque, stress)
- Détecter la posture et les chutes
- Émettre des alertes en temps réel
- Transmettre les données via WiFi/MQTT vers une interface web

<img width="1322" height="1132" alt="diagrammeDescriptif" src="https://github.com/user-attachments/assets/b1b042ae-4321-42cb-9ddd-4125cb6d532f" />

---

## 🧩 Architecture des composants

### Arduino Uno R4 WiFi
- Rôle central du système
- Gère la lecture de tous les capteurs
- Assure les communications WiFi
- Publie et reçoit les données via MQTT

### Capteurs physiologiques
- **AD8232 (ECG)**  
  Mesure en continu l’activité électrique du cœur  
- **MAX30101 (Oxymètre)**  
  Analyse le rythme cardiaque via LEDs infrarouges et rouges  
- **Grove GSR**  
  Évalue le stress via la conductance de la peau  

### Sécurité & détection
- **MPU6050 (Gyroscope/Accéléromètre)**  
  Détecte l’inclinaison et les chutes  
- **Buzzer actif**  
  Fournit une alerte sonore immédiate

### Communication & visualisation
- **Broker MQTT**  
  Sert de hub d’échanges entre Arduino et Node-RED  
- **Node-RED**  
  Traite les données et génère l’interface web avec :
  - jauges
  - graphiques
  - commandes interactives

---

## 📦 Matériel requis

| Composant              | Référence   | Quantité | Fonction |
|------------------------|-------------|----------|----------|
| Arduino Uno R4 WiFi    | ABX00087    | 1        | Microcontrôleur WiFi intégré |
| SparkFun AD8232        | SEN-12650   | 1        | Capteur ECG |
| Électrodes ECG         | -           | 3        | Connexion électrodes |
| MAX30101 Oxymètre      | -           | 1        | Mesure rythme cardiaque |
| MPU6050                | -           | 1        | Gyroscope + accéléromètre |
| Grove GSR Sensor       | 101020052   | 1        | Mesure du stress |
| Buzzer actif GT5220    | -           | 1        | Alerte sonore |
| Breadboard 830 points  | -           | 1        | Support de prototypage |
| Câbles Dupont M-M      | -           | 20       | Connexions sur breadboard |
| Câbles Dupont M-F      | -           | 10       | Connexions capteurs |

---