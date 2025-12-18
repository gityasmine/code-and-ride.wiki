# 🔌 Branchement des composants

Cette section présente la méthode de câblage du système, les précautions essentielles à respecter ainsi qu’un tableau de correspondance des pins (à venir) et des photos du montage.

---

## ⚠️ Règles de sécurité — À respecter en priorité

Avant toute manipulation :  

- ✅ **TOUJOURS débrancher l’alimentation avant de câbler**
- ✅ **Vérifier la polarité (VCC / GND) deux fois**
- ✅ **Utiliser un multimètre pour tester les connexions**
- ❌ **Ne JAMAIS brancher du 5V sur un pin 3.3V**
- ⚠️ **Faire valider le montage par le professeur avant la première mise sous tension**

---

## 🔷 Points d’attention par composant

### 🖥️ Arduino Uno R4 WiFi

| Risque identifié | Conséquence | Prévention |
|------------------|-------------|------------|
| Court-circuit 5V → GND | 🔥 Carte détruite | Vérifier câblage avant branchement USB |
| Tension > 5V sur pin digital | ⚡ Grillage du pin | Ne pas dépasser 5V |
| Courant > 40mA par pin | 🔥 Destruction du pin | Utiliser résistance de limitation |
| Courant total > 200mA (3.3V) | 🔥 Régulateur HS | Alimenter capteurs gourmands en externe |

---

## 🏗️ Procédure de montage sécurisée

### 1️⃣ Préparation
- Vérifier l’état des composants  
- Installer la breadboard  
- Sortir le multimètre  
- Lire la documentation des capteurs  
- Réaliser **un schéma de câblage** avant toute manipulation  

📷 **[photo composants + breadboard]**

---

### 2️⃣ Câblage hors tension
- Placer l’Arduino (débranchée)
- Connecter les **GND d’abord**
- Puis les **VCC**
- Vérifier l’absence de court-circuit avec le multimètre
- Câbler les signaux en dernier
- Photographier le montage

📷 **[photo du câblage à blanc]**

---

### 3️⃣ Validation enseignant
- Présenter le schéma + montage
- Obtenir validation
- Noter les corrections éventuelles

📷 **[photo contrôle / validation]**

---

### 4️⃣ Mise sous tension progressive
- Brancher l’Arduino seule
- Vérifier la LED Power
- Ajouter les capteurs **un par un**
- Tester entre chaque ajout

📷 **[photo tests de fonctionnement]**

---

## 📋 Tableau des pins Arduino → capteurs
*(à compléter — exemple placeholder)*

| Capteur | VCC | GND | Signal | Type |
|---------|-----|-----|--------|------|
| AD8232 ECG | 3.3V | GND | A0 | Analog |
| MAX30101 | 3.3V | GND | SDA / SCL | I2C |
| MPU6050 | 3.3V | GND | SDA / SCL | I2C |
| GSR Sensor | 5V | GND | A1 | Analog |
| Buzzer actif | 5V | GND | D6 | Digital |

---

## 🧾 Schéma explicatif de branchement
📷 **[schéma global du câblage]**

> Ce schéma permettra d’identifier rapidement les connexions entre l’Arduino et les capteurs.

---

