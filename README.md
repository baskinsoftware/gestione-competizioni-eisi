# Gestione Competizioni EISI

Applicazione web progressiva (PWA) per la gestione completa di competizioni Baskin: sorteggio gironi, calendario partite, designazioni arbitrali automatiche, risultati, classifiche e finali.

[![Apri App Stabile](https://img.shields.io/badge/🏀%20App%20Stabile-1a56a0?style=for-the-badge&logoColor=white)](https://baskinsoftware.github.io/gestione-competizioni-eisi/)
[![Apri App Beta](https://img.shields.io/badge/⚠%20App%20Beta-dc2626?style=for-the-badge&logoColor=white)](https://baskinsoftware.github.io/gestione-competizioni-eisi/beta/)

- **Repository:** [`baskinsoftware/gestione-competizioni-eisi`](https://github.com/baskinsoftware/gestione-competizioni-eisi)
- **Repository dati (sync, privato):** [`baskinsoftware/gestione-competizioni-eisi_data`](https://github.com/baskinsoftware/gestione-competizioni-eisi_data)

---

## Struttura del progetto

```
gestione-competizioni-eisi/
├── README.md
├── LICENSE                   ← licenza MIT
├── .gitignore
├── .github/workflows/
│   ├── pages.yml             ← pubblicazione su GitHub Pages (main → /, beta → /beta/)
│   └── release.yml           ← creazione release manuale (Actions → Release)
├── config/
│   └── demo-sync.json        ← template config sync (gli altri file sono ignorati da git)
├── save/
│   └── demo.json             ← dati di esempio fittizi (gli altri salvataggi sono ignorati)
└── pwa/                      ← tutta l'applicazione
    ├── finali.html           ← modulo principale
    ├── index.html            ← launcher PWA
    ├── sw.js                 ← service worker (cache offline)
    ├── manifest.json         ← manifest PWA
    ├── versions.json         ← versioni componenti (usato per aggiornamento)
    ├── CHANGELOG.md
    └── icon.svg / icon-192.png / icon-512.png
```

> ⚠️ I file con dati personali (nomi reali arbitri, squadre) **non** sono nel repository.  
> Importarli tramite **⇅ Import/Export** o **☁ Sync** nell'applicazione.

---

## Rami e pubblicazione su GitHub Pages

| Ramo   | Contenuto               | Indirizzo |
|--------|-------------------------|-----------|
| `main` | versione **stabile**    | `https://baskinsoftware.github.io/gestione-competizioni-eisi/` |
| `beta` | versione **beta** (pre-release) | `https://baskinsoftware.github.io/gestione-competizioni-eisi/beta/` |

Il workflow `pages.yml` pubblica a ogni push su `main` o `beta`, ricomponendo il sito con l'ultimo stato di entrambi i rami (la cartella `pwa/` di ciascun ramo). I vecchi indirizzi `/pwa/` e `/pwa-beta/` reindirizzano rispettivamente a `/` e a `/beta/`.

Impostazione una tantum: **Settings → Pages → Build and deployment → Source: GitHub Actions**.

Le modifiche si fanno sul ramo `beta` e arrivano su `main` tramite pull request quando la versione è stabile.

---

## Versioning e release

Regola di versioning comune ai progetti Baskin (**v3**): `AA.M[.P]`, con anno a due cifre, numero progressivo di release dell'anno (da 0) e patch scritta solo se serve: `26.0`, `26.0.1`, `26.1`, `26.1.1`. Le pre-release hanno il suffisso `aN`, `bN` o `RCN` (es. `26.2b1`). Tag: `v` + versione.

L'app ha **un'unica versione** per tutti i file. A ogni release aggiornarla in:
- `pwa/index.html` → `APP_VERSION` (e il testo di `#app-ver`)
- `pwa/finali.html` → `VERSION` (e il testo di `#ver-num`)
- `pwa/sw.js` → `SW_VERSION`
- `pwa/versions.json` e `pwa/manifest.json` → `version`
- `pwa/CHANGELOG.md`

Il badge **STABILE/BETA** del launcher si ricava dalla versione (suffisso `aN`/`bN`/`RCN` = beta).

Per pubblicare una release: **Actions → Release → Run workflow**, indicando versione e ramo (`main` per le stabili, `beta` per le pre-release, che vengono segnate come pre-release in automatico). Gli interruttori *App Android* / *App iOS* sono disattivati: per ora non ci sono workflow delle app.

---

## Installazione come app (PWA)

### Android / Tablet
1. Apri `https://baskinsoftware.github.io/gestione-competizioni-eisi/` in Chrome
2. Tocca ⋮ → **Aggiungi alla schermata Home**, oppure usa il pulsante **⬇ Installa App**

### PC (Windows / Mac / Linux)
1. Apri l'URL in Chrome o Edge
2. Clicca l'icona ⊕ nella barra degli indirizzi → **Installa Gestione Competizioni EISI**

L'app funziona **offline** dopo la prima apertura grazie al service worker.

---

## Flusso di lavoro

### 1. Gironi
- Sorteggio casuale o inserimento manuale con drag & drop (touch supportato)
- 8 squadre divise in Girone A e Girone B

### 2. Calendario
- Distribuzione automatica o manuale delle partite sui campi e turni
- Vincoli: ogni squadra gioca una sola partita per mezza giornata; ogni squadra gioca almeno una partita sul campo principale
- Drag & drop con touch support

### 3. Designazioni arbitrali
- Generazione automatica tramite algoritmo di backtracking esaustivo
- Vincoli intoccabili: 1 arbitro per gruppo (1/2/3) in ogni terna; 3 partite per arbitro; 1 partita per turno per arbitro
- Deroghe territoriali gestite per livelli (macro-ST → ST esatta → ammesso)
- Opzioni: vincolo campo, varia colleghi, bilancia difficoltà/esperienza
- Indice difficoltà squadre (1-5) e indice esperienza arbitri (1-5)
- Override manuale con avviso violazioni (mai bloccato)
- Checkbox conferma per turno: Provvisorie / ✓ Definitive
- Stampa per turno singolo o completa gironi; riepilogo arbitri incluso in ogni stampa

### 4. Risultati
- Inserimento punteggi con validazione (no pareggi)
- Classifica automatica: V=3pt, S=1pt, forfait=0pt
- Spareggio: scontro diretto → quoziente SD → quoziente generale
- Stampa Risultati & Classifica

### 5. Finali
- Domenica mattina: Finale 3°-4° e Finale 1°-2°
- Assegnazione squadre e terne arbitrali manuali
- Stampa Designazioni Finali con riepilogo arbitri (finali + gironi)

---

## Funzionalità avanzate

### Salvataggio automatico (IndexedDB)
Ogni modifica viene salvata automaticamente nel database locale del browser (IndexedDB). All'avvio viene caricata l'ultima sessione. Il tab **🕐 Sessioni** mostra lo storico (max 50), con possibilità di ripristinare, rinominare ed eliminare sessioni.

### Import/Export JSON
Il tab **⇅ Import/Export** permette di esportare e importare per sezioni selezionabili (squadre, arbitri, palestre, date, gironi, calendario, designazioni, finali, risultati). Il nome file include timestamp e codice univoco: `YYYYMMDD-HHMMSS-RRRRRR-gestione-competizioni.json`. Le sezioni assenti nel JSON importato vengono mostrate grigie/disabilitate.

### Sincronizzazione GitHub (☁ Sync)
Collaborazione tra designatore e responsabile arbitri tramite repository privato GitHub:
- Configurare `config/sync-config.json` (non committato) con token PAT, repo, branch e `user` (sigla per i commit)
- La config persiste in `localStorage` — non serve ricaricarla a ogni apertura
- Push: carica il JSON sul repo privato con commit firmato dalla sigla utente
- Pull: lista file dal repo con data/ora e autore dell'ultimo commit, ordinati dal più recente
- All'avvio: se il repo ha un file più recente della sessione locale, viene mostrato un banner con la possibilità di caricarlo
- Pulsante **✕ Scollega repo** per rimuovere il token

### Aggiornamento PWA
- **Verifica aggiornamenti** nel launcher: confronta `versions.json` in cache con quello remoto; segnala sia aggiornamenti che downgrade (con alert di conferma per i downgrade)
- Il service worker aggiorna i file in background; il toast "Aggiornamento disponibile" permette di applicarlo con un tap

### Orari partite
Ogni slot del **Calendario** ha un input orario `🕐` modificabile inline. I default per mezza giornata si configurano nel tab **📅 Date e Orari**. Nel tab **4. Finali** si impostano i due orari delle finali. Gli orari appaiono in tutte le stampe delle designazioni e vengono salvati nel DB locale, JSON e sync.

### Banner stampe
Nel tab **⚙ Opzioni**: carica un'immagine (logo/intestazione) che viene inserita in cima a tutte le stampe. Salvata in base64 nel DB locale e negli export JSON.

### Metodo stampa PDF
Nel tab **⚙ Opzioni**: scegli tra apertura in nuova finestra con stampa automatica (consigliato PC) o download del file HTML (consigliato Android).

### Città accanto al nome squadra
Mostrata in tutte le schermate e stampe quando il nome della città differisce dal nome della squadra.

### Reset
Il pulsante **↺ Reset** nella tabbar ripristina tutti i dati di esempio (nomi fittizi) e azzera gironi, calendario, designazioni e risultati. Non tocca la configurazione sync.

---

## Aggiungere un nuovo modulo

1. Crea il file HTML nella cartella `pwa/` (es. `pwa/nazionale-2027.html`)
2. Aggiungi una voce all'array `MODULI` in `pwa/index.html`:
```js
{
  id: 'nazionale-2027',
  nome: 'Nazionale 2027',
  desc: 'Descrizione del modulo',
  anno: '2027',
  versione: APP_VERSION,
  file: 'nazionale-2027.html',
  icon: '🏀',
  attivo: true,
}
```
3. Aggiungi il file al array `PRECACHE` in `pwa/sw.js`
4. Fai push sul ramo `beta` — la PWA beta si aggiorna automaticamente

---

## Configurazione sincronizzazione

Copia `config/demo-sync.json` in `config/sync-config.json` e compila:

```json
{
  "provider": "github",
  "repo": "baskinsoftware/gestione-competizioni-eisi_data",
  "branch": "main",
  "path": "sync",
  "token": "IL_TUO_PERSONAL_ACCESS_TOKEN",
  "user": "SIGLA_UTENTE"
}
```

Il token PAT (fine-grained, con *Resource owner* l'organizzazione `baskinsoftware`) deve avere permesso `contents: write` sul repo dati. Il campo `email` è opzionale (default: `SIGLA@gestione-competizioni.local`). Il file **non va mai committato** (è in `.gitignore`).

---

## Tecnologie

- HTML5 + CSS3 + JavaScript vanilla (zero dipendenze runtime)
- Progressive Web App con Service Worker (cache offline)
- IndexedDB per storico sessioni locale
- Drag & Drop nativo con touch support completo
- Algoritmo di backtracking esaustivo per designazioni ottimali
- GitHub REST API per sincronizzazione collaborativa
- Stampa via browser nativo o pdfmake (opzionale, richiede connessione)

---

## Licenza

Codice rilasciato sotto licenza **MIT** (vedi [`LICENSE`](LICENSE)) — open source. Copyright © 2026 Daniele Lolli (UncleDan).

> I marchi «EISI» e «Baskin» sono registrati rispettivamente da Ente Italiano
> Sport Inclusivi e Associazione Baskin. Il nome dell'app li usa solo per
> indicare a quali competizioni è destinata: la licenza MIT copre il codice
> sorgente di questo repository e non concede alcun diritto sui marchi.

- Il font **Noto Sans** è caricato a runtime da Google Fonts (SIL Open Font License 1.1) e non è incluso nel repository.
- I dati reali (squadre, arbitri, designazioni) non fanno parte del repository né della licenza; `save/demo.json` contiene solo dati fittizi.

Nel launcher dell'app sono presenti i link al **codice sorgente** e alla **licenza**.

---

## Privacy e sicurezza

- Nessun dato inviato a server esterni (eccetto sync GitHub se configurato)
- Tutto gira localmente nel browser
- I nomi nel codice sorgente sono fittizi
- Il token PAT è salvato in `localStorage` in chiaro — usare **Scollega repo** su dispositivi condivisi
- I dati personali reali vanno importati localmente e mai committati nel repo

---

*Gestione Competizioni EISI — Daniele Lolli (UncleDan) · [baskinsoftware](https://github.com/baskinsoftware) · 2026*
