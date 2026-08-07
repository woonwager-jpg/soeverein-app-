# De Digitale Soeverein - Quick Start

## 🚀 Compileren in 3 Minuten

### Optie 1: Android Studio (Aanbevolen)
1. Download Android Studio: https://developer.android.com/studio
2. Open dit project
3. Klik "Run" (Shift+F10)
4. Klaar!

### Optie 2: Command Line (Sneller)
```bash
cd soeverein-android-minimal
./gradlew build
```

### Optie 3: Online IDE (Geen Download)
- Ga naar https://gitpod.io
- Voer in: `https://github.com/yourusername/soeverein-android-minimal`
- Klik "Continue"
- Terminal: `./gradlew build`

## ✅ Wat Doet Deze App?

**Functionaliteit:**
- ✅ Blokkeert advertenties (DNS-filtering)
- ✅ Beschermt user data (lokale opslag)
- ✅ Draait op achtergrond (VPN Service)
- ✅ Eenvoudige UI (knop om aan/uit te zetten)

**Wat NIET inbegrepen:**
- ❌ Fancy animaties (niet nodig)
- ❌ Geavanceerde statistieken (niet nodig)
- ❌ Meerdere instellingen (niet nodig)

## 🔧 Minimale Vereisten

- Android 7.0+ (API 24+)
- Java 8+
- 500MB vrije schijfruimte

## 📱 Installatie op Telefoon

1. Sluit telefoon aan via USB
2. Zet "Developer Mode" aan (Instellingen > Over > Tik 7x op build number)
3. Zet "USB Debugging" aan
4. Klik "Run" in Android Studio
5. App installeert automatisch

## ⚠️ Permissions

De app vraagt om:
- BIND_VPN_SERVICE (voor VPN)
- INTERNET (voor netwerk)
- ACCESS_NETWORK_STATE (voor status)
- CHANGE_NETWORK_STATE (voor VPN-config)
- FOREGROUND_SERVICE (voor achtergrond)

Dit zijn **essentieel** voor de functionaliteit!

## 🆘 Problemen?

**"Gradle sync failed"**
- Zorg dat u internet hebt
- Probeer "File > Sync Now" opnieuw

**"VPN won't turn on"**
- Geef app-permissions
- Zet USB Debugging aan
- Herstart telefoon

**"Can't find Android SDK"**
- Download Android Studio
- Volg de setup wizard

## 📚 Volgende Stappen

1. Test de app op uw telefoon
2. Controleer of advertenties worden geblokkeerd
3. Controleer of VPN op achtergrond draait
4. Geef feedback!

---

**Vragen? Raadpleeg README.md voor meer details.**
