# LAB15-SECURITE
# Rapport de Travaux Pratiques — Bypass SSL Pinning Android avec Frida

**Module :** Securite Mobile  
**Environnement :** Windows 10, Android Emulator (AVD), Frida 17.9.1, Burp Suite Community  
**Réalisé par :** El Ouarzazi Aya 
---

## Prerequis verifies

Verification des outils de base avant de commencer le TP.

**Commandes executees :**

```
python --version
pip --version
adb version
```

<img width="865" height="118" alt="prerequis" src="https://github.com/user-attachments/assets/e7387f80-563d-4543-8c49-4d61c397b8a1" />


---

## Etape 1 — Installation de Frida et connexion ADB

### 1.1 Installation de Frida cote PC

```
python -m pip install --upgrade frida frida-tools
frida --version
```

Resultat obtenu : Frida **17.9.1**

### 1.2 Verification ADB et detection de l'emulateur

```
adb devices
frida-ps -Uai
```

L'emulateur `emulator-5556` est detecte avec le statut `device`. La liste des applications installees est visible, dont `com.android.insecurebankv2` (InsecureBankv2).

<img width="326" height="326" alt="step1" src="https://github.com/user-attachments/assets/912f977a-9ed4-454d-a660-6b7a2dc595dd" />

---

## Etape 2 — Mise en place du proxy et du certificat CA

### 2.1 Configuration de Burp Suite

Burp Suite Community ecoute sur `127.0.0.1:8080`. Le listener est actif.

<img width="785" height="506" alt="proxy" src="https://github.com/user-attachments/assets/e51c2012-3fb6-45ba-a07c-ee577e5bfd58" />


### 2.2 Export et transfert du certificat CA Burp

Le certificat CA de Burp est exporte au format DER puis pousse sur l'emulateur :

```
adb -s emulator-5556 reverse tcp:8080 tcp:8080
adb -s emulator-5556 push burp.der /sdcard/burp.der
```

<img width="413" height="72" alt="push-certificate" src="https://github.com/user-attachments/assets/4ef133ae-e666-45ca-8c93-eb2be79048b6" />


### 2.3 Installation du certificat CA sur l'emulateur

Le certificat est installe via : Parametres > Securite > Installer un certificat > Certificat CA.

<img width="191" height="373" alt="certif-installed" src="https://github.com/user-attachments/assets/ce999d10-07f2-48d1-8f77-ac4a0e94334c" />


### 2.4 Configuration du proxy Wi-Fi sur l'emulateur

Le proxy est configure manuellement sur le reseau AndroidWifi :

- Proxy hostname : `127.0.0.1`  
- Proxy port : `8080`

<img width="178" height="376" alt="proxy-avd" src="https://github.com/user-attachments/assets/5c787b3e-cec4-416e-8776-a0d99cadf8a7" />


---

## Etape 3 — Patch de l'APK et injection du Frida Gadget

L'emulateur utilise une image sans acces root (jailed). Le spawn direct via Frida echoue avec l'erreur :

```
Failed to spawn: need Gadget to attach on jailed Android
```

La solution retenue est de patcher l'APK avec `objection` pour y injecter le Frida Gadget.

### 3.1 Recuperation de l'APK

```
adb -s emulator-5556 shell pm path com.android.insecurebankv2
adb -s emulator-5556 pull "/data/app/~~.../base.apk" insecurebank.apk
```

### 3.2 Patch de l'APK

```
objection patchapk --source insecurebank.apk --architecture x86_64
```

Objection injecte le Frida Gadget dans l'activite de lancement (`LoginActivity`), recompile et signe l'APK. Le fichier produit est `insecurebank.objection.apk`.

### 3.3 Reinstallation de l'APK patche

```
adb -s emulator-5556 uninstall com.android.insecurebankv2
adb -s emulator-5556 install insecurebank.objection.apk
```

---

## Etape 4 — Script de bypass SSL universel

Le script `sslpin_bypass_universal.js` couvre les points suivants :

- Injection d'un TrustManager permissif dans `SSLContext.init`
- Patch de toutes les implementations `X509TrustManager` chargees
- Neutralisation de `com.android.org.conscrypt.TrustManagerImpl`
- Bypass de `okhttp3.CertificatePinner`
- Acceptation forcee des erreurs SSL dans `WebViewClient`

<img width="758" height="493" alt="js-script" src="https://github.com/user-attachments/assets/12346a56-2942-4650-b080-7696ef73287f" />


---

## Etape 5 — Execution et validation du bypass

### 5.1 Lancement de Frida en mode attach (Gadget)

L'application est ouverte manuellement sur l'emulateur. Elle se fige en attendant la connexion Frida. La commande suivante est lancee dans les secondes qui suivent :

```
frida -U -n Gadget -l sslpin_bypass_universal.js
```

### 5.2 Resultat console Frida

Les hooks sont tous installes avec succes :

```
[+] SSL bypass: SSLContext.init patched
[+] SSL bypass: X509TrustManager patches attempted
[+] SSL bypass: com.android.org.conscrypt.TrustManagerImpl patched
[+] Universal SSL pinning bypass installed
```

<img width="442" height="262" alt="frida-workes" src="https://github.com/user-attachments/assets/113bfd11-1e79-40ec-b845-bc62cd1ee615" />


---

## Livrables

| Element | Statut |
|---|---|
| Version Frida verifiee (`frida --version`) | Realise — voir Etape 1 |
| Script `sslpin_bypass_universal.js` | Realise — voir Etape 4 |
| Console Frida avec logs `[+] SSL bypass:` | Realise — voir Etape 5 |

---
