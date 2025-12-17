<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Code &amp; Ride - Système de Monitoring Santé pour Cyclistes</h1>
<p><img src="https://claude.ai/chat/assets/main_setup.jpg" alt="Code &amp; Ride Setup">
<em>Système complet de monitoring santé connecté pour cyclistes</em></p>
<hr>
<h2>🎯 Ce que fait ce projet</h2>
<p><strong>Code &amp; Ride</strong> est un système de monitoring santé en temps réel qui surveille les paramètres vitaux d'un cycliste pendant l'effort. Le système collecte les données de <strong>5 capteurs médicaux</strong>, les transmet via <strong>WiFi/MQTT</strong> et les affiche sur un <strong>dashboard web Node-RED</strong>.</p>
<h3>Fonctionnalités principales</h3>
<ul>
<li>📊 <strong>ECG (Électrocardiogramme)</strong> - Surveillance de l'activité électrique du cœur</li>
<li>❤️ <strong>Oxymétrie de pouls</strong> - Mesure du rythme cardiaque par lumière IR/RED</li>
<li>📐 <strong>Détection de posture</strong> - Gyroscope 6 axes avec alerte de chute</li>
<li>🧠 <strong>Niveau de stress</strong> - Capteur GSR (conductance cutanée)</li>
<li>🔊 <strong>Alerte sonore</strong> - Buzzer contrôlable à distance</li>
</ul>
<h3>À quoi ça sert ?</h3>
<p>Ce système a été conçu dans le cadre du projet <strong>Home Trainer</strong> pour :</p>
<ul>
<li>Détecter automatiquement les chutes pendant l'effort</li>
<li>Mesurer le niveau de stress pour adapter l'intensité de l'entraînement</li>
<li>Monitorer la santé cardiovasculaire en temps réel</li>
<li>Permettre un suivi à distance (coach, famille)</li>
</ul>
<hr>
<h2>🏗️ Architecture du Système</h2>
<pre><code>┌─────────────────┐         WiFi/MQTT          ┌──────────────────┐
│  Arduino Uno R4 │ ─────────────────────────&gt; │   MQTT Broker    │
│      WiFi       │    health/monitor/data      │  HiveMQ Cloud    │
│                 │ &lt;──────────────────────────│                  │
│  5 Capteurs     │    health/monitor/buzzer    └──────────────────┘
└─────────────────┘                                      │
        │                                                │
        │                                                v
        v                                     ┌──────────────────┐
┌─────────────────┐                          │    Node-RED      │
│   Cycliste      │                          │   Dashboard UI   │
│                 │                          │                  │
│  • ECG          │                          │  • Graphiques    │
│  • Oxymètre     │                          │  • Jauges        │
│  • Gyroscope    │                          │  • Alertes       │
│  • GSR          │                          │  • Contrôles     │
└─────────────────┘                          └──────────────────┘
</code></pre>
<hr>
<h2>📊 Données Collectées</h2>

Capteur | Mesure | Utilité
-- | -- | --
AD8232 | Signal ECG 0-1023 mV | Activité cardiaque
MAX30101 | IR/RED + BPM | Fréquence cardiaque
MPU6050 | Pitch/Roll ±90° | Position et chute
GSR | Conductance 0-2000 | Niveau de stress
Buzzer | Son 2000 Hz | Alerte urgente


<hr>
<h2>📹 Démonstration</h2>
<p><img src="https://claude.ai/chat/assets/dashboard_overview.png" alt="Dashboard Screenshot">
<em>Interface Node-RED affichant les 5 capteurs en temps réel</em></p>
<hr>
