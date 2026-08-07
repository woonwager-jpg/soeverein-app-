# 📱 Smartphone Guide - De Digitale Soeverein App Compileren

Dit gids helpt u de app **volledig via uw smartphone** te compileren en installeren.

## ⏱️ Totale Tijd: ~15 minuten

---

## 📋 STAP 1: GitHub Account (5 min)

**Via uw smartphone-browser:**

1. Open: `https://github.com/signup`
2. Vul in:
   - Email
   - Wachtwoord (onthoud dit!)
   - Gebruikersnaam (bijv: "soeverein-user")
3. Klik "Create account"
4. Volg email-verificatie

✅ **Klaar als u ingelogd bent!**

---

## 📁 STAP 2: Repository Maken (3 min)

**In GitHub (ingelogd):**

1. Klik **+** (rechtsboven)
2. Klik **"New repository"**
3. Vul in:
   - **Name:** `soeverein-app`
   - **Description:** `De Digitale Soeverein`
   - Zorg dat **"Public"** is geselecteerd
4. Klik **"Create repository"**

✅ **U ziet nu een lege repository!**

---

## 📤 STAP 3: Bestanden Uploaden (5 min)

**In uw repository:**

1. Klik **"Add file"** (rechtsboven)
2. Selecteer **"Upload files"**
3. U kunt nu bestanden slepen of selecteren

**Download eerst deze bestanden van mij:**
- `soeverein-android-minimal.zip`

**Dan:**
1. Pak de ZIP uit (via uw telefoon-bestandsbeheer)
2. Upload alle bestanden naar GitHub

**Of sneller (via GitHub Web Editor):**
1. Klik **"Add file"** > **"Create new file"**
2. Maak deze bestanden aan:
   - `.github/workflows/build.yml`
   - `app/build.gradle.kts`
   - `app/src/main/AndroidManifest.xml`
   - `app/src/main/java/com/soeverein/app/MainActivity.java`
   - `app/src/main/java/com/soeverein/app/VpnBlockerService.java`
   - `app/src/main/res/layout/activity_main.xml`
   - `app/src/main/res/values/strings.xml`
   - `build.gradle.kts`
   - `settings.gradle.kts`
   - `gradle.properties`

✅ **Alle bestanden zijn nu op GitHub!**

---

## 🤖 STAP 4: Automatische Compilatie (5 min)

**GitHub compileert nu automatisch:**

1. Ga naar **"Actions"** (in uw repository)
2. U ziet **"Build APK"** workflow
3. Klik erop
4. Klik **"Run workflow"** (groen knopje)
5. Wacht ~5 minuten

**U ziet een geel/groene status:**
- 🟡 Geel = Compileren...
- 🟢 Groen = Klaar!

✅ **Compilatie is voltooid!**

---

## 📥 STAP 5: APK Downloaden (2 min)

**Na compilatie:**

1. Ga naar **"Actions"**
2. Klik op de meest recente build (bovenaan)
3. Scroll naar beneden
4. U ziet **"Artifacts"** sectie
5. Klik op **"app-debug"**
6. Download **"app-debug.apk"**

✅ **APK is gedownload!**

---

## 📱 STAP 6: Installeren op Telefoon (1 min)

**Op uw Android telefoon:**

1. Open **Instellingen**
2. Ga naar **Beveiliging** (of **Privacygegevens**)
3. Zet **"Onbekende bronnen"** AAN
4. Open uw **Bestandsbeheer**
5. Zoek **"app-debug.apk"** (in Downloads)
6. Tik erop
7. Klik **"Installeren"**
8. Wacht tot het klaar is
9. Klik **"Openen"**

✅ **App is geïnstalleerd!**

---

## 🎮 STAP 7: App Gebruiken (1 min)

**In de app:**

1. U ziet een knop **"VPN Inschakelen"**
2. Klik erop
3. Geef permissions als gevraagd
4. De app zegt **"✅ BESCHERMD"**
5. Advertenties worden nu geblokkeerd!

✅ **App werkt!**

---

## ⚠️ Troubleshooting

### "Kan APK niet downloaden"
- Zorg dat compilatie groen is (✅)
- Vernieuw de pagina
- Probeer opnieuw

### "Kan app niet installeren"
- Zet "Onbekende bronnen" aan
- Verwijder oude versie eerst
- Probeer opnieuw

### "VPN wil niet inschakelen"
- Geef alle permissions
- Herstart telefoon
- Verwijder en herinstalleer app

### "Compilatie faalt"
- Zorg dat alle bestanden zijn geüpload
- Controleer bestandsnamen (exact!)
- Probeer opnieuw

---

## 🎯 Klaar!

U hebt nu "De Digitale Soeverein" app op uw telefoon!

**Wat doet de app?**
- ✅ Blokkeert advertenties
- ✅ Beschermt uw data
- ✅ Draait op achtergrond
- ✅ Eenvoudig te gebruiken

---

## 📞 Vragen?

Controleer README.md voor meer informatie.

**Geniet van uw privacy! 🔒**
