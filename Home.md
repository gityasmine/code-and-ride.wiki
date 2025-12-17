<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Code &amp; Ride - Rapport de Projet IoT</h1>
<p><strong>Projet :</strong> Système de monitoring santé pour Home Trainer<br>
<strong>Auteur :</strong> Yasmine, Inès, Meriam<br>
<strong>Date :</strong> Novembre 2025<br>
<hr>
<h2>Table des Matières</h2>
<ol>
<li>Introduction</li>
<li>Aperçu du Projet</li>
<li>Prérequis</li>
<li>Composants Nécessaires</li>
<li>Montage du Circuit</li>
<li>Code Arduino</li>
<li>Configuration Node-RED</li>
<li>Références</li>
</ol>
<hr>
<h2>1. Introduction</h2>
<p>Code &amp; Ride est l'évolution du Serious Game Play &amp; Ride. Son objectif est de sensibiliser les lycéens et les étudiants au code de la route tout en surveillant leur état physiologique et émotionnel grâce à un système de capteurs médicaux intégrés au Home Trainer.</p>
<h3>Objectif Principal</h3>
<p>Le système surveille en temps réel 5 paramètres vitaux pendant que l'utilisateur pédale et répond à des questions du code de la route. La détection du stress via le capteur GSR permet d'identifier les moments d'anxiété et d'adapter la difficulté des questions en conséquence.</p>
<h3>Fonctionnalités Démontrées</h3>
<ul>
<li>Électrocardiogramme (ECG) en temps réel</li>
<li>Mesure du rythme cardiaque par oxymétrie</li>
<li>Détection de posture et de chute via gyroscope</li>
<li>Mesure du niveau de stress via conductance cutanée</li>
<li>Alertes sonores automatiques en cas de problème</li>
<li>Dashboard de visualisation temps réel</li>
</ul>
<hr>
<h2>2. Aperçu du Projet</h2>
<h3>Architecture Globale</h3>
<p>Le système se compose de trois éléments principaux :</p>
<p><strong>1. Arduino Uno R4 WiFi avec 5 Capteurs</strong></p>
<ul>
<li>AD8232 : Capteur ECG (électrocardiogramme)</li>
<li>MAX30101 : Oxymètre de pouls optique</li>
<li>MPU6050 : Gyroscope et accéléromètre 6 axes</li>
<li>Grove GSR : Capteur de stress (Galvanic Skin Response)</li>
<li>GT5220 : Buzzer d'alerte</li>
</ul>
<p><strong>2. Communication MQTT</strong></p>
<ul>
<li>Broker : broker.hivemq.com (cloud public)</li>
<li>Topic publication : health/monitor/data</li>
<li>Topic souscription : health/monitor/buzzer</li>
<li>Fréquence : Envoi toutes les 2 secondes</li>
</ul>
<p><strong>3. Dashboard Node-RED</strong></p>
<ul>
<li>Interface web de visualisation</li>
<li>12 widgets (jauges, graphiques, indicateurs)</li>
<li>Système d'alertes automatiques</li>
<li>Contrôle manuel du buzzer</li>
</ul>
<h3>Flux de Données</h3>
<p>L'Arduino collecte les données des 5 capteurs toutes les 2 secondes. Ces données sont formatées en JSON et publiées via MQTT. Node-RED reçoit les données, les traite et les affiche sur un dashboard web accessible via navigateur. Le système génère automatiquement des alertes en cas de valeurs anormales (chute, fréquence cardiaque anormale, stress élevé).</p>
<h3>Structure JSON des Données</h3>
<p>Exemple de message MQTT envoyé par l'Arduino :</p>
<pre><code class="language-json">{
  "timestamp": 45231,
  "deviceId": "uno-r4-health-001",
  "ecg": {
    "value": 512,
    "connected": true
  },
  "oximeter": {
    "heartRate": 75,
    "irValue": 85000,
    "redValue": 42000,
    "fingerDetected": true
  },
  "gyroscope": {
    "pitch": 2.5,
    "roll": -1.2,
    "temperature": 36.8,
    "position": "NORMAL"
  },
  "gsr": {
    "value": 650,
    "stressLevel": "NORMAL"
  },
  "alerts": {
    "fall": false,
    "hrHigh": false,
    "hrLow": false,
    "ecgDisconnected": false,
    "highStress": false
  }
}
</code></pre>
<h3>Capteurs et Plages de Mesure</h3>

Capteur | Mesure | Plage | Utilité
-- | -- | -- | --
AD8232 | Signal ECG | 0-1023 mV | Activité électrique du cœur
MAX30101 | Lumière IR/RED | 0-100000 | Rythme cardiaque et flux sanguin
MPU6050 | Angles Pitch/Roll | -90° à +90° | Détection posture et chute
GSR | Conductance peau | 0-2000 | Niveau de stress émotionnel
GT5220 | Son 2000 Hz | ON/OFF | Alerte urgente


<h3>Fichiers du Projet</h3>
<p><strong>Arborescence Recommandée</strong></p>
<pre><code>code_and_ride/
├── src/
│   └── health_monitor_WITH_GSR.ino
├── node-red/
│   └── flow_FINAL_PROPRE.json
├── platformio.ini
└── README.md
</code></pre>
<h3>Glossaire</h3>
<p><strong>ECG (Électrocardiogramme)</strong> : Enregistrement de l'activité électrique du cœur.</p>
<p><strong>GSR (Galvanic Skin Response)</strong> : Mesure de la conductance électrique de la peau, indicateur du niveau de stress.</p>
<p><strong>MQTT (Message Queuing Telemetry Transport)</strong> : Protocole de communication léger pour l'Internet des Objets.</p>
<p><strong>I2C (Inter-Integrated Circuit)</strong> : Bus de communication série permettant de connecter plusieurs capteurs sur les mêmes fils.</p>
<p><strong>BPM (Beats Per Minute)</strong> : Battements par minute, unité de mesure du rythme cardiaque.</p>
<p><strong>PPG (Photopléthysmographie)</strong> : Technique optique pour mesurer le flux sanguin via lumière infrarouge et rouge.</p>
<p><strong>JSON (JavaScript Object Notation)</strong> : Format d'échange de données structurées.</p>
<p><strong>Node-RED</strong> : Outil de programmation visuelle pour l'IoT basé sur Node.js.</p>
<p><strong>PlatformIO</strong> : Environnement de développement pour microcontrôleurs supportant de nombreuses plateformes.</p>
</body>
</html> 