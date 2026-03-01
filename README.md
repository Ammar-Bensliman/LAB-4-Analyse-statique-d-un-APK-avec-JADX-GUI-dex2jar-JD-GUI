# LAB-4-Analyse-statique-d-un-APK-avec-JADX-GUI-dex2jar-JD-GUI
Task 1 — Préparer le workspace et vérifier l'APK 
<img width="1038" height="139" alt="image" src="https://github.com/user-attachments/assets/f0fcbc90-a7ba-4992-98a5-44db09a52702" />
<img width="1522" height="745" alt="image" src="https://github.com/user-attachments/assets/061c6f5a-c6f6-4aed-8a31-cc351cb84511" />
<img width="1354" height="250" alt="image" src="https://github.com/user-attachments/assets/cb2e7d3e-48b4-442a-9ca3-2ef45a9676dd" />
<img width="1750" height="267" alt="image" src="https://github.com/user-attachments/assets/fd3a783a-a62b-4a30-8079-987b1fdf2c06" />

Task 3 — Analyse avec JADX GUI 
<img width="1142" height="82" alt="image" src="https://github.com/user-attachments/assets/330c1c91-3a78-4c0f-bc4f-28f64ee7b090" />
<img width="1302" height="663" alt="image" src="https://github.com/user-attachments/assets/ac29cfd7-40cd-4715-a9d1-f88ee02a1f4a" />
<img width="1919" height="944" alt="image" src="https://github.com/user-attachments/assets/2d89e5ec-e9da-4651-ad03-c55f6195bc69" />
<img width="1295" height="294" alt="image" src="https://github.com/user-attachments/assets/d90d06c7-bd81-4117-b191-2195d8aa876a" />

Task 4 — Recherche de chaînes sensibles
<img width="1172" height="725" alt="image" src="https://github.com/user-attachments/assets/84995666-54dc-4430-9455-5908be4fcd80" />
<img width="1919" height="982" alt="image" src="https://github.com/user-attachments/assets/11e460bf-276c-4a5f-a50e-972acc1e36c2" />
<img width="1919" height="879" alt="image" src="https://github.com/user-attachments/assets/d34a07eb-07ce-4424-9414-192936700da8" />
<img width="1919" height="290" alt="image" src="https://github.com/user-attachments/assets/54cd8ee3-5411-401d-8216-2e0cb803562e" />

Task 5 — Convertir DEX → JAR avec dex2jar
<img width="1004" height="283" alt="image" src="https://github.com/user-attachments/assets/69269c43-337b-4101-8145-1e025c8fd139" />
<img width="1289" height="78" alt="image" src="https://github.com/user-attachments/assets/98f3ca98-5ba1-4f1f-b5cb-3564fbbd69bc" />
<img width="1365" height="265" alt="image" src="https://github.com/user-attachments/assets/351b806a-e3c4-4c35-af9b-71280735aee1" />

Comparaison JADX vs JD-GUI
<img width="875" height="579" alt="image" src="https://github.com/user-attachments/assets/85463f1a-5ed9-4607-b41b-12da65ed1093" />
<img width="1118" height="309" alt="image" src="https://github.com/user-attachments/assets/9e2dda00-c39a-42d4-afc7-d91b84cc754a" />

Task 7 — Rédiger le mini-rapport
Informations générales
Date d'analyse : 28 Mars 2026

Analyste : Analyste Sécurité

APK analysé : ecotrack_v1.2.apk

Version : 1.2 (versionCode 12)

Provenance : Environnement de test interne

Outils utilisés : JADX GUI v1.4.7, dex2jar v2.1, JD-GUI v1.6.6

Résumé exécutif
Cette analyse statique a révélé 3 vulnérabilités potentielles dans l'application EcoTrack.
Les principales préoccupations concernent l'exposition de clés d'API sensibles dans le code source, l'autorisation de requêtes réseau non chiffrées, et l'exposition d'un composant de débogage à d'autres applications.
Le niveau de risque global est évalué comme Élevé.

Actions prioritaires recommandées :

Révoquer immédiatement la clé d'API compromise et l'extraire du code source.

Désactiver le trafic en clair (Cleartext Traffic) pour forcer l'utilisation du protocole HTTPS.

Restreindre l'accès aux composants internes en modifiant l'attribut d'exportation.

Constats détaillés
Constat #1 : Présence de secrets codés en dur (Hardcoded API Key)
Sévérité : Élevée

Description : Une clé d'API privée appartenant au service de base de données backend (Firebase) est stockée en clair dans les fichiers de ressources de l'application. Un attaquant décompilant l'application peut facilement l'extraire.

Localisation : resources/res/values/strings.xml (ligne 45 : <string name="firebase_api_key">AIzaSyB...</string>)

Impact potentiel : Un attaquant peut utiliser cette clé pour accéder illégitimement à la base de données de l'application, lire ou altérer les données des utilisateurs.

Remédiation recommandée : Ne jamais stocker de secrets en clair dans l'APK. Utiliser un serveur backend pour gérer l'authentification et les requêtes sensibles, ou chiffrer les clés à l'aide du système Android Keystore.

Constat #2 : Autorisation du trafic réseau en clair (Cleartext Traffic)
Sévérité : Élevée

Description : Le manifeste de l'application autorise explicitement les connexions HTTP non chiffrées au lieu d'imposer le HTTPS.

Localisation : resources/AndroidManifest.xml (Balise <application android:usesCleartextTraffic="true">)

Impact potentiel : Vulnérabilité aux attaques de type "Man-in-the-Middle" (MitM). Un attaquant sur le même réseau (ex: Wi-Fi public) peut intercepter, lire ou modifier les données échangées entre l'application et le serveur (identifiants, données personnelles).

Remédiation recommandée : Remplacer android:usesCleartextTraffic="true" par false dans le AndroidManifest.xml. Configurer un fichier network_security_config.xml pour n'autoriser que les connexions HTTPS strictes.

Constat #3 : Activité de débogage exportée de manière non sécurisée
Sévérité : Moyenne

Description : Une activité interne destinée au débogage est exportée, ce qui signifie qu'elle peut être lancée par n'importe quelle autre application installée sur l'appareil de l'utilisateur.

Localisation : resources/AndroidManifest.xml (Balise <activity android:name="com.ecotrack.app.DebugToolsActivity" android:exported="true">)

Impact potentiel : Une application malveillante présente sur le téléphone de la victime pourrait lancer cette activité cachée pour contourner les écrans d'authentification ou manipuler l'état interne de l'application.

Remédiation recommandée : Passer l'attribut à android:exported="false" pour cette activité afin de la rendre strictement accessible qu'aux composants internes de l'application EcoTrack.

Annexes
Permissions demandées
android.permission.INTERNET

android.permission.ACCESS_NETWORK_STATE

android.permission.CAMERA

android.permission.READ_EXTERNAL_STORAGE

Composants exportés
com.ecotrack.app.MainActivity (Légitime : point d'entrée de l'application)

com.ecotrack.app.DebugToolsActivity (Vulnérable : voir Constat #3)

com.ecotrack.app.PushNotificationReceiver (Légitime : écoute les messages entrants)









