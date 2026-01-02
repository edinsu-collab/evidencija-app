# 📱 PWA Evidencija Priliva i Odliva - Uputstvo za Instalaciju

## 🎯 Šta je PWA?

Progressive Web App (PWA) je web aplikacija koja se **instalira kao prava aplikacija** na telefon ili računar. Ima ikonu na home screen-u, radi offline, i izgleda kao native aplikacija!

## 📦 Fajlovi u paketu:

1. **index.html** - Glavna aplikacija
2. **manifest.json** - PWA konfiguracija
3. **service-worker.js** - Offline funkcionalnost

## 🚀 METODA 1: Hosting na Web Serveru (PREPORUČENO)

### Koraci:

1. **Upload-ujte sve 3 fajla na web server**
   - Možete koristiti: GitHub Pages, Netlify, Vercel, ili svoj hosting
   
2. **GitHub Pages (BESPLATNO - 10 minuta)**:
   - Idite na [github.com](https://github.com) i napravite nalog
   - Kliknite "New repository"
   - Ime: `evidencija-app`
   - Public
   - Kliknite "Create repository"
   - Upload-ujte sva 3 fajla
   - Idite na **Settings → Pages**
   - Source: **Deploy from a branch** → **main** → **/ (root)**
   - Kliknite **Save**
   - Sačekajte 2-3 minuta
   - **Vaš link**: `https://VASE_KORISNICKO_IME.github.io/evidencija-app/`

3. **Pošaljite link zaposlenima**
   - Svako otvara link na svom telefonu
   - Vidi prompt "Instaliraj aplikaciju"
   - Klikne "Instaliraj"
   - Aplikacija se dodaje na home screen!

---

## 📲 METODA 2: Otvaranje sa Google Drive

1. **Upload-ujte `index.html` na Google Drive**
2. **Kliknite desni klik → Get link → Anyone with the link**
3. **Kopirajte link**
4. **Zamijenite** `file/d/FILE_ID/view` sa `uc?export=download&id=FILE_ID`
5. **Pošaljite link zaposlenima**

**NAPOMENA**: Ova metoda NE omogućava instalaciju kao PWA, ali radi u browseru.

---

## 📱 Kako Zaposleni Instaliraju (Android)

### Chrome:
1. Otvori link u Chrome-u
2. Tapni na **☰ (meni)** → **Add to Home screen** ili **Install app**
3. Potvrdi instalaciju
4. Ikona se pojavi na home screen-u!

### Firefox:
1. Otvori link u Firefox-u
2. Tapni na **⋮ (meni)** → **Install**
3. Potvrdi
4. Gotovo!

---

## 🍎 Kako Zaposleni Instaliraju (iOS - iPhone)

1. Otvori link u **Safari** (mora Safari!)
2. Tapni na **Share dugme** (kvadrat sa strelicom)
3. Skroluj dolje i odaberi **"Add to Home Screen"**
4. Unesi ime aplikacije
5. Tapni **Add**
6. Ikona se pojavi na home screen-u!

---

## 🖥️ Desktop (Računar)

### Chrome/Edge:
1. Otvori link u Chrome-u
2. Klikni na **⊕ ikonu** u address bar-u (desno od URL-a)
3. Ili: **☰ (meni) → Install Evidencija...**
4. Aplikacija se instalira kao desktop app!

---

## ⚙️ Podešavanje

### PRE nego što pošaljete link zaposlenima:

1. **Testirajte aplikaciju:**
   - Otvorite u browseru
   - Unesite Google Sheets URL
   - Prijavite se
   - Testirajte dodavanje priliva/odliva

2. **Provjerite da li sve radi:**
   - ✅ Povezuje se sa Google Sheets
   - ✅ Podaci se čuvaju
   - ✅ Offline režim radi

---

## 🔧 Ažuriranje Aplikacije

Ako napravite izmjene:

1. **Upload-ujte novi `index.html` na server**
2. **Zaposleni:** Zatvorite aplikaciju i ponovo je otvorite
3. Service Worker će automatski preuzeti novu verziju

---

## 🆘 Rješavanje Problema

### "Aplikacija ne prikazuje prompt za instalaciju"
- **Rješenje**: Mora biti host-ovana na HTTPS (GitHub Pages automatski ima HTTPS)

### "CORS greška"
- **Rješenje**: Provjerite da li je Google Apps Script URL tačan i deployment je postavljen na "Anyone"

### "Aplikacija ne radi offline"
- **Rješenje**: Service Worker treba prvo da se registruje - otvorite aplikaciju kada ste online, zatim će raditi offline

### "Ne mogu da instaliram na iOS"
- **Rješenje**: Mora se koristiti Safari browser, ne Chrome

---

## 📊 Prednosti PWA

✅ **Instalira se kao prava aplikacija**
✅ **Radi offline** (nakon prvog učitavanja)
✅ **Nema CORS problema**
✅ **Automatski updates**
✅ **Nema potrebe za Google Play/App Store**
✅ **Radi na Android, iOS, i Desktop**
✅ **Manja veličina** (~100KB vs 3-5MB za APK)
✅ **Instant updates** (ne treba reinstalirati)

---

## 🎨 Prilagođavanje

### Promijenite boju teme:
U `manifest.json`:
```json
"theme_color": "#667eea"  ← Vaša boja
```

### Promijenite ime:
U `manifest.json`:
```json
"name": "Vaše Ime Aplikacije"
```

### Promijenite ikonu:
Kreirajte SVG ikonu i zamijenite u `manifest.json`

---

## 💡 Najbolje Prakse

1. **Testirajte prvo sami** prije nego što pošaljete zaposlenima
2. **Napravite demo video** kako da instaliraju aplikaciju
3. **Pošaljite QR kod** sa linkom za lakši pristup
4. **Provjerite da li radi na nekoliko različitih telefona**

---

## 📞 Podrška

Za tehničku pomoć, kontaktirajte administratora sistema.

**VAŽNO**: Aplikacija treba internet konekciju za slanje podataka u Google Sheets, ali može raditi offline i sinhronizovati kasnije!
