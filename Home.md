<html>
<body>
<!--StartFragment--><html><head></head><body><h1>🚴‍♂️ Code &amp; Ride - Home Trainer Intelligent avec Monitoring Santé</h1>
<p><img src="https://claude.ai/chat/assets/project_main.jpg" alt="Code &amp; Ride Project"></p>
<p><em>Système de monitoring santé en temps réel pour l'apprentissage du code de la route sur Home Trainer</em></p>
<hr>
<h2>🎯 Objectif du Projet</h2>
<p><strong>Code &amp; Ride</strong> est l'évolution du Serious Game <em>Play &amp; Ride</em>. Son objectif est de sensibiliser les lycéens et les étudiants au code de la route tout en surveillant leur état physique et émotionnel grâce à un système de capteurs médicaux intégrés.</p>
<p>Le prototype démontre comment la <strong>mesure du stress et des paramètres physiologiques</strong> peut améliorer l'apprentissage en détectant :</p>
<ul>
<li>🧠 Les moments d'anxiété pendant les quiz du code de la route</li>
<li>❤️ Les variations cardiaques liées à la concentration</li>
<li>🏃 Les mouvements et la posture sur le vélo</li>
<li>😰 Le niveau de stress via la conductance cutanée (GSR)</li>
</ul>
<h3>Fonctionnalité Principale</h3>
<p>Le système surveille en temps réel 5 paramètres vitaux pendant que l'utilisateur pédale et répond à des questions du code de la route :</p>
<ol>
<li><strong>ECG (Électrocardiogramme)</strong> - Activité électrique du cœur</li>
<li><strong>Oxymétrie de pouls</strong> - Rythme cardiaque et flux sanguin</li>
<li><strong>Gyroscope/Accéléromètre</strong> - Détection de posture et de chute</li>
<li><strong>GSR (Galvanic Skin Response)</strong> - Niveau de stress émotionnel</li>
<li><strong>Alerte sonore</strong> - Buzzer pour signaler les situations critiques</li>
</ol>
<p>Les données sont transmises via <strong>WiFi/MQTT</strong> vers un dashboard <strong>Node-RED</strong> qui affiche en temps réel l'état de santé et émet des alertes si nécessaire.</p>
<hr>
<h2>📊 Architecture Globale</h2>
<pre><code>┌─────────────────┐         WiFi/MQTT          ┌──────────────────┐
│  Arduino Uno R4 │ ─────────────────────────&gt; │   MQTT Broker    │
│      WiFi       │    health/monitor/data      │  HiveMQ Cloud    │
│                 │ &lt;──────────────────────────┤                  │
│  5 Capteurs     │    health/monitor/buzzer    └──────────────────┘
└─────────────────┘                                      │
                                                         │
                                                         v
                                              ┌──────────────────┐
                                              │    Node-RED      │
                                              │   Dashboard UI   │
                                              │                  │
                                              │  • Graphiques    │
                                              │  • Jauges        │
                                              │  • Alertes       │
                                              └──────────────────┘
</code></pre>
<p><strong>Flux de données :</strong></p>
<ol>
<li>L'Arduino collecte les données de tous les capteurs toutes les 2 secondes</li>
<li>Les données sont formatées en JSON et publiées via MQTT</li>
<li>Node-RED reçoit, traite et affiche les données sur un dashboard web</li>
<li>Le système génère des alertes en cas de valeurs anormales</li>
<li>L'utilisateur peut contrôler le buzzer depuis l'interface</li>
</ol>
<hr>
<h2>🎓 Contexte Pédagogique</h2>
<p>Ce projet s'inscrit dans une démarche d'apprentissage du code de la route assistée par la technologie :</p>
<ul>
<li><strong>Détection du stress</strong> : Le capteur GSR identifie les questions qui génèrent le plus d'anxiété</li>
<li><strong>Adaptation pédagogique</strong> : Le système peut ajuster la difficulté en fonction de l'état émotionnel</li>
<li><strong>Gamification</strong> : Les paramètres physiologiques ajoutent une dimension immersive</li>
<li><strong>Sécurité</strong> : Surveillance de la posture et détection de chute pour les utilisateurs âgés</li>
</ul>
<hr>
<h2>📖 Navigation du Wiki</h2>

Section | Description
-- | --
Project Overview | Vue détaillée du système et diagrammes
Prerequisites | Liens vers les tutoriels d'installation
Parts Required | Liste complète des composants
Hardware Setup | Schémas de câblage et connexions
Arduino Code | Code source commenté et librairies
Node-RED Flow | Configuration du dashboard et flux
Home Trainer Integration | Intégration dans le projet global
Future Improvements | Améliorations et limitations


<hr>
<h2>🚀 Démarrage Rapide</h2>
<ol>
<li>Installer les <strong>prérequis</strong> (Node-RED, MQTT Broker, PlatformIO)</li>
<li>Connecter les <strong>5 capteurs</strong> selon le schéma de câblage</li>
<li>Téléverser le <strong>code Arduino</strong> avec PlatformIO</li>
<li>Importer le <strong>flow Node-RED</strong> et démarrer le dashboard</li>
<li>Observer les données en temps réel !</li>
</ol>
<hr>
<h2>📹 Démonstration</h2>
<p><img src="https://claude.ai/chat/assets/dashboard_screenshot.png" alt="Dashboard Screenshot"></p>
<p><em>Interface Node-RED montrant les 5 capteurs en action : ECG, oxymètre, gyroscope, GSR et contrôles</em></p>
<hr>
<h2>👥 Projet réalisé par</h2>
<p><strong>Yasmine</strong> - Test Engineer @ CBA<br>
Projet IoT pour l'apprentissage du code de la route<br>
Décembre 2024</p>
<hr>
<h2>📄 License</h2>
<p>Ce projet est destiné à un usage éducatif dans le cadre du programme Code &amp; Ride.</p></body></html><!--EndFragment-->
</body>
</html># 🚴‍♂️ Code & Ride - Home Trainer Intelligent avec Monitoring Santé

![Code & Ride Project](assets/project_main.jpg)

*Système de monitoring santé en temps réel pour l'apprentissage du code de la route sur Home Trainer*

---

## 🎯 Objectif du Projet

**Code & Ride** est l'évolution du Serious Game *Play & Ride*. Son objectif est de sensibiliser les lycéens et les étudiants au code de la route tout en surveillant leur état physique et émotionnel grâce à un système de capteurs médicaux intégrés.

Le prototype démontre comment la **mesure du stress et des paramètres physiologiques** peut améliorer l'apprentissage en détectant :
- 🧠 Les moments d'anxiété pendant les quiz du code de la route
- ❤️ Les variations cardiaques liées à la concentration
- 🏃 Les mouvements et la posture sur le vélo
- 😰 Le niveau de stress via la conductance cutanée (GSR)

### Fonctionnalité Principale

Le système surveille en temps réel 5 paramètres vitaux pendant que l'utilisateur pédale et répond à des questions du code de la route :

1. **ECG (Électrocardiogramme)** - Activité électrique du cœur
2. **Oxymétrie de pouls** - Rythme cardiaque et flux sanguin
3. **Gyroscope/Accéléromètre** - Détection de posture et de chute
4. **GSR (Galvanic Skin Response)** - Niveau de stress émotionnel
5. **Alerte sonore** - Buzzer pour signaler les situations critiques

Les données sont transmises via **WiFi/MQTT** vers un dashboard **Node-RED** qui affiche en temps réel l'état de santé et émet des alertes si nécessaire.

---

## 📊 Architecture Globale

```
┌─────────────────┐         WiFi/MQTT          ┌──────────────────┐
│  Arduino Uno R4 │ ─────────────────────────> │   MQTT Broker    │
│      WiFi       │    health/monitor/data      │  HiveMQ Cloud    │
│                 │ <──────────────────────────┤                  │
│  5 Capteurs     │    health/monitor/buzzer    └──────────────────┘
└─────────────────┘                                      │
                                                         │
                                                         v
                                              ┌──────────────────┐
                                              │    Node-RED      │
                                              │   Dashboard UI   │
                                              │                  │
                                              │  • Graphiques    │
                                              │  • Jauges        │
                                              │  • Alertes       │
                                              └──────────────────┘
```

**Flux de données :**
1. L'Arduino collecte les données de tous les capteurs toutes les 2 secondes
2. Les données sont formatées en JSON et publiées via MQTT
3. Node-RED reçoit, traite et affiche les données sur un dashboard web
4. Le système génère des alertes en cas de valeurs anormales
5. L'utilisateur peut contrôler le buzzer depuis l'interface

---

## 🎓 Contexte Pédagogique

Ce projet s'inscrit dans une démarche d'apprentissage du code de la route assistée par la technologie :

- **Détection du stress** : Le capteur GSR identifie les questions qui génèrent le plus d'anxiété
- **Adaptation pédagogique** : Le système peut ajuster la difficulté en fonction de l'état émotionnel
- **Gamification** : Les paramètres physiologiques ajoutent une dimension immersive
- **Sécurité** : Surveillance de la posture et détection de chute pour les utilisateurs âgés

---

## 📖 Navigation du Wiki

| Section | Description |
|---------|-------------|
| **[[Project Overview](https://claude.ai/chat/Project-Overview.md)](Project-Overview.md)** | Vue détaillée du système et diagrammes |
| **[[Prerequisites](https://claude.ai/chat/Prerequisites.md)](Prerequisites.md)** | Liens vers les tutoriels d'installation |
| **[[Parts Required](https://claude.ai/chat/Parts-Required.md)](Parts-Required.md)** | Liste complète des composants |
| **[[Hardware Setup](https://claude.ai/chat/Hardware-Setup.md)](Hardware-Setup.md)** | Schémas de câblage et connexions |
| **[[Arduino Code](https://claude.ai/chat/Arduino-Code.md)](Arduino-Code.md)** | Code source commenté et librairies |
| **[[Node-RED Flow](https://claude.ai/chat/Node-RED-Flow.md)](Node-RED-Flow.md)** | Configuration du dashboard et flux |
| **[[Home Trainer Integration](https://claude.ai/chat/Home-Trainer-Integration.md)](Home-Trainer-Integration.md)** | Intégration dans le projet global |
| **[[Future Improvements](https://claude.ai/chat/Future-Improvements.md)](Future-Improvements.md)** | Améliorations et limitations |

---

## 🚀 Démarrage Rapide

1. Installer les **prérequis** (Node-RED, MQTT Broker, PlatformIO)
2. Connecter les **5 capteurs** selon le schéma de câblage
3. Téléverser le **code Arduino** avec PlatformIO
4. Importer le **flow Node-RED** et démarrer le dashboard
5. Observer les données en temps réel !

---

## 📹 Démonstration

![Dashboard Screenshot](assets/dashboard_screenshot.png)

*Interface Node-RED montrant les 5 capteurs en action : ECG, oxymètre, gyroscope, GSR et contrôles*

---

## 👥 Projet réalisé par

**Yasmine** - Test Engineer @ CBA  
Projet IoT pour l'apprentissage du code de la route  
Décembre 2024

---

## 📄 License

Ce projet est destiné à un usage éducatif dans le cadre du programme Code & Ride.