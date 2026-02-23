# 🌸 Gymkana Floració — Com publicar-ho gratis amb Google

## Credencials de l'app
| Rol | Usuari | Contrasenya |
|-----|--------|-------------|
| **Administrador** | `Florasio2026` | `Montoliu2026` |
| **Jugador demo** | `visitant` | `florasio` |

---

## 🔴 IMPORTANT: Per que cal publicar-ho?

Quan obres el fitxer directament (`gymkana-alcalde.html` fent doble clic),
el GPS **no funciona** perquè el navegador el bloqueja per seguretat.

Per tenir GPS real cal que l'app estigui publicada a internet amb **HTTPS**.

---

## 🚀 Opció 1 — Netlify (LA MÉS FÀCIL — 2 minuts)

> No cal cap coneixement tècnic. Arrossega i llest.

### Pas 1 — Crea compte gratuït
1. Ves a 👉 **https://netlify.com**
2. Clica **"Sign up"**
3. Tria **"Sign up with Email"** o amb Google
4. Confirma el correu electrònic

### Pas 2 — Puja el fitxer
1. Entra a **app.netlify.com**
2. Veuràs un quadre gran que diu **"Drag and drop"**
3. **Arrossega** el fitxer `gymkana-alcalde.html` fins al quadre
4. Espera 10 segons...

### Pas 3 — La teva URL
Netlify et donarà una URL com:
```
https://magical-unicorn-abc123.netlify.app
```

### Pas 4 — Personalitza la URL (gratis)
1. Site settings → Domain management
2. Canvia per: `https://gymkana-montoliu.netlify.app`

✅ **Ja funciona en qualsevol mòbil i tauleta!**

---

## 🟡 Opció 2 — Firebase Hosting (de Google, 100% gratuït)

> Requereix instal·lar Node.js però és el producte oficial de Google.

### Requisits
- Compte de Google (Gmail)
- Node.js instal·lat: https://nodejs.org → baixa versió LTS

### Pas 1 — Prepara la carpeta
1. Crea una carpeta nova al teu ordinador: `gymkana-web`
2. A dins, crea una carpeta que es digui `public`
3. Copia `gymkana-alcalde.html` dins de `public/`
4. Reanomena'l a `index.html`

L'estructura ha de quedar:
```
gymkana-web/
└── public/
    └── index.html
```

### Pas 2 — Instal·la Firebase CLI
Obre el terminal (cmd.exe a Windows, Terminal a Mac) i escriu:
```bash
npm install -g firebase-tools
```

### Pas 3 — Inicia sessió amb Google
```bash
firebase login
```
S'obrirà el navegador. Inicia sessió amb el teu compte de Google.

### Pas 4 — Configura el projecte
Navega a la carpeta:
```bash
cd gymkana-web
```
Executa:
```bash
firebase init hosting
```
Quan et pregunti:
- **Please select an option:** → `Create a new project`
- **Project ID:** → escriu `gymkana-montoliu` (o el nom que vulguis)
- **What do you want to use as your public directory?** → `public`
- **Configure as a single-page app?** → `N`
- **Set up automatic builds?** → `N`

### Pas 5 — Publica!
```bash
firebase deploy
```
Al final veuràs:
```
✔ Deploy complete!
Hosting URL: https://gymkana-montoliu.web.app
```

### ✅ La teva URL serà:
```
https://gymkana-montoliu.web.app
```
**Completament gratuït · Pertany al teu compte de Google · Funciona en tots els dispositius**

---

## 📱 Com funciona en el mòbil

1. Envia la URL per WhatsApp als participants
2. Obren l'URL al **navegador Chrome** (no a l'app de WhatsApp)
3. Quan l'app demana permisos de GPS → **Permet**
4. Llest!

> 💡 **Tip:** Pots afegir l'app a la pantalla d'inici del mòbil per que sembli una app nativa:
> Chrome → menú ⋮ → "Afegir a la pantalla d'inici"

---

## 🎯 Ruta Demo de Montoliu

La gymkana inclou una ruta de demostració amb 5 punts reals del poble:

| # | Lloc | Tipus | Codi |
|---|------|-------|------|
| 1 | Plaça Major | Codi | `1234` |
| 2 | Església de la Nativitat | Codi | `2025` |
| 3 | La Cooperativa del Camp | Codi | `3366` |
| 4 | El Canal d'Urgell | GPS | — |
| 5 | L'Abellar i els Pantamolls 🏆 | GPS | — |

> Els codis es poden canviar fàcilment des del panel d'administrador.

---

## 🔧 Preguntes freqüents

**El GPS no funciona**
→ L'app ha d'estar publicada a internet (no oberta com a fitxer local)
→ Cal acceptar el permís de GPS quan el navegador el demani
→ Funciona millor amb Chrome (Android) i Safari (iPhone)

**Puc canviar els checkpoints?**
→ Sí! Entra com a admin → pestanya Modes → elimina el mode demo → crea un mode nou
→ Clica directament al mapa per col·locar nous checkpoints

**Les dades es perden si tanquen la web?**
→ Les dades es guarden al dispositiu. Si l'admin crea jugadors des d'un ordinador,
  cal que els jugadors accedeixin al **mateix URL publicat** (no el fitxer local)

**Quants jugadors pot tenir?**
→ Il·limitats. Netlify i Firebase permeten milers de visites/mes de forma gratuïta.

---

## 📞 Suport
Contacta amb l'ajuntament o amb l'organitzador de la Gymkana per qualsevol dubte.
