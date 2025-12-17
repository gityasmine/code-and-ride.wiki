<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Intégration Home Trainer &amp; Améliorations</h1>
<h2>Intégration au Projet Home Trainer</h2>
<h3>Objectif Global</h3>
<p>Le projet <strong>Home Trainer</strong> combine :</p>
<ul>
<li>🚴 Activité physique (vélo d'appartement)</li>
<li>📚 Quiz code de la route</li>
<li>❤️ Surveillance santé (notre projet)</li>
</ul>
<p><strong>Public :</strong> Lycéens préparant le permis + Seniors en rééducation</p>
<h3>Comment Notre Système S'Intègre</h3>
<pre><code>┌────────────────────────────────────────┐
│      HOME TRAINER COMPLET              │
├────────────────────────────────────────┤
│  Vélo + Quiz Code Route                │
│           +                             │
│  Code &amp; Ride (Monitoring Santé)        │
│  • Détecte stress pendant quiz         │
│  • Adapte difficulté selon GSR         │
│  • Alerte chute pour seniors           │
└────────────────────────────────────────┘
</code></pre>
<h3>Cas d'Usage Concrets</h3>
<p><strong>1. Adaptation du Quiz selon le Stress</strong></p>
<pre><code class="language-javascript">if (gsrValue &gt; 1200) {
    // L'élève est stressé sur ce thème
    reduceDifficulty();
    logThemeStressant("Priorités");
}
</code></pre>
<p><strong>2. Sécurité Seniors</strong></p>
<pre><code>Chute détectée (Pitch &gt; 70°) 
  → Buzzer + Notification famille
  → Arrêt automatique du vélo
</code></pre>
<p><strong>3. Suivi Coach/Famille</strong></p>
<p>Dashboard accessible à distance pour monitorer la santé en temps réel.</p>
<h3>Adaptations Nécessaires</h3>

Élément | Prototype | Version Finale
-- | -- | --
Circuit | Breadboard | PCB intégré guidon
ECG | Électrodes jetables | Ceinture thoracique
Oxymètre | Module doigt | Clip lobe oreille
GSR | Électrodes doigts | Plaques guidon
Alim | USB PC | Batterie autonome
Interface | Node-RED séparé | App React unifiée


<hr>
<h2>Critique du Système</h2>
<h3>Limites Identifiées</h3>
<p><strong>1. Fiabilité des Capteurs</strong></p>
<ul>
<li>❌ Pas certifiés médicaux</li>
<li>❌ Imprécis en mouvement</li>
<li>✅ Solution : Filtrage + Disclaimer "usage éducatif uniquement"</li>
</ul>
<p><strong>2. Connectivité WiFi/MQTT</strong></p>
<ul>
<li>❌ Dépend du WiFi stable</li>
<li>❌ Broker public HiveMQ = pas sécurisé</li>
<li>✅ Solution : Broker local Mosquitto + QoS 1</li>
</ul>
<p><strong>3. Ergonomie Hardware</strong></p>
<ul>
<li>❌ Installation longue (5-10 min)</li>
<li>❌ Capteurs se déconnectent</li>
<li>✅ Solution : Ceinture ECG réutilisable, plaques GSR intégrées</li>
</ul>
<p><strong>4. Mémoire Arduino</strong></p>
<ul>
<li>❌ R4 WiFi : 32 KB SRAM (75% utilisé)</li>
<li>❌ Impossible d'ajouter fonctionnalités</li>
<li>✅ Solution : Migrer vers ESP32 (520 KB SRAM)</li>
</ul>
<p><strong>5. Pas de Persistance</strong></p>
<ul>
<li>❌ Données perdues à chaque redémarrage</li>
<li>❌ Pas d'analyse long terme</li>
<li>✅ Solution : MongoDB ou carte SD</li>
</ul>
<h3>Ce Qui Aurait Pu Être Fait Différemment</h3>
<p><strong>✅ Ce qui marche bien :</strong></p>
<ul>
<li>Architecture modulaire (Arduino ↔ MQTT ↔ Node-RED)</li>
<li>Filtrage GSR (moyenne 10 mesures)</li>
<li>Prototypage rapide avec Node-RED</li>
</ul>
<p><strong>❌ À améliorer :</strong></p>
<ul>
<li>Choisir ESP32 dès le départ (pas Arduino R4)</li>
<li>Prévoir la BDD dès le début</li>
<li>Sécuriser MQTT dès la conception</li>
<li>Tester capteurs individuellement avant assemblage</li>
</ul>
<hr>
<h2>Améliorations Futures</h2>
<h3>Priorité Haute (Court terme)</h3>
<p><strong>1. Migration ESP32</strong></p>
<ul>
<li>Plus de mémoire (520 KB vs 32 KB)</li>
<li>WiFi + Bluetooth</li>
<li>Prix similaire (~10€)</li>
<li>Effort : 2-3 jours</li>
</ul>
<p><strong>2. PCB Custom</strong></p>
<ul>
<li>Remplacer breadboard</li>
<li>Tous capteurs sur un PCB</li>
<li>Fixation solide</li>
<li>Effort : 1 mois</li>
</ul>
<p><strong>3. Application Web Unifiée</strong></p>
<ul>
<li>React.js frontend</li>
<li>Node.js backend</li>
<li>MongoDB database</li>
<li>Socket.io temps réel</li>
<li>Effort : 2 mois</li>
</ul>
<h3>Priorité Moyenne (Moyen terme)</h3>
<p><strong>4. Machine Learning</strong></p>
<pre><code class="language-python"># Prédire chute avant qu'elle arrive
model = LSTM(64) + Dense(1, sigmoid)
# Input : Séquence Pitch/Roll
# Output : Probabilité chute
</code></pre>
<p>Effort : 3 mois (collecte données + training)</p>
<p><strong>5. Notifications SMS/Email</strong></p>
<pre><code class="language-javascript">if (fall) {
  twilioClient.messages.create({
    body: '🚨 Chute détectée !',
    to: '+33612345678'
  });
}
</code></pre>
<p>Effort : 1 semaine</p>
<p><strong>6. Calcul SpO2 Réel</strong></p>
<pre><code class="language-cpp">float ratio = (redValue / irValue);
float spO2 = 110 - 25 * ratio;
</code></pre>
<p>Actuellement on affiche juste IR/RED brut.<br>
Effort : 1 semaine + calibration</p>
<h3>Priorité Basse (Long terme)</h3>
<p><strong>7. Montres Connectées</strong></p>
<ul>
<li>Utiliser Apple Watch / Garmin</li>
<li>Capteurs plus fiables</li>
<li>Dépend de l'écosystème</li>
</ul>
<p><strong>8. Mode Offline</strong></p>
<ul>
<li>Carte SD Arduino</li>
<li>Progressive Web App</li>
<li>Sync auto au retour WiFi</li>
</ul>
<p><strong>9. Commandes Vocales</strong></p>
<pre><code class="language-javascript">recognition.onresult = (e) =&gt; {
  if (e.includes("pause")) pauseSession();
};
</code></pre>
<hr>
<h2>Recommandations pour Futurs Étudiants</h2>
<h3>✅ À Faire</h3>
<ul>
<li>Choisir ESP32 (pas Arduino classique)</li>
<li>Tester chaque capteur AVANT de tout câbler</li>
<li>Prévoir la persistance (BDD) dès le début</li>
<li>Documenter au fur et à mesure</li>
<li>Penser ergonomie hardware</li>
</ul>
<h3>❌ À Éviter</h3>
<ul>
<li>Sous-estimer la mémoire nécessaire</li>
<li>Négliger la sécurité des données</li>
<li>Tout assembler d'un coup sans tester</li>
<li>Attendre la fin pour documenter</li>
<li>Ignorer les cas d'usage réels</li>
</ul>
<hr>
<h2>Conclusion</h2>
<p>Ce projet démontre la <strong>faisabilité d'un monitoring santé IoT</strong> pour cyclistes. Les améliorations principales nécessaires :</p>
<p><strong>Court terme :</strong> ESP32 + PCB + Sécurité MQTT<br>
<strong>Moyen terme :</strong> App React + MongoDB + ML<br>
<strong>Long terme :</strong> Déploiement écoles/centres</p>
<p>Le système a un potentiel pédagogique et médical intéressant si les limites hardware et software sont adressées.</p>
<hr>
</body>
