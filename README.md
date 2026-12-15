<div align="center">

# Langer Map

**App Android per sovrapporre le linee di Langer alle foto dei pazienti**

![Kotlin](https://img.shields.io/badge/Kotlin-2.2-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-Material%203-4285F4?style=for-the-badge&logo=jetpackcompose&logoColor=white)
![Android](https://img.shields.io/badge/Android-7.0+-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![Gradle](https://img.shields.io/badge/Gradle-9.4-02303A?style=for-the-badge&logo=gradle&logoColor=white)

Progetto per il corso di *Programmazione di Dispositivi Mobili*
Corso di Laurea Triennale in Informatica, Università degli Studi dell'Insubria (sede di Como)

**Autrici:** Giulia Kalemi · Chiara Leone

</div>

---

## Indice

- [Descrizione](#descrizione)
- [Funzionalità](#funzionalità)
- [Flusso dell'app](#flusso-dellapp)
- [Tecnologie](#tecnologie)
- [Avvio in locale](#avvio-in-locale)
- [Permessi](#permessi)
- [Struttura del progetto](#struttura-del-progetto)

---

## Descrizione

Le **linee di Langer** (o linee di tensione cutanea) indicano la direzione lungo cui la pelle è più tesa nelle diverse zone del corpo. In ambito clinico e chirurgico, conoscerle aiuta a pianificare le incisioni in modo da favorire una cicatrizzazione migliore.

**Langer Map** permette di caricare o scattare la foto di un paziente, scegliere la regione anatomica di interesse e sovrapporre le linee di Langer corrispondenti, adattandole all'immagine. Il risultato può essere salvato o condiviso come immagine o PDF.

L'app funziona interamente in locale: nessun account, nessun server e nessun dato inviato in rete.

---

## Funzionalità

| | Funzionalità |
|---|---|
| Scelta del sesso, per selezionare le mappe anatomiche corrette |
| Scelta della regione: fronte, guancia, torace, addome, braccio, gamba, schiena |
| Vista frontale o posteriore per braccio e gamba |
| Foto scattata con la fotocamera (CameraX) o caricata dalla galleria / dai file |
| Modifica della foto: ritaglio, rotazione di 90°, rotazione fine (±45°), specchio orizzontale |
| Overlay trascinabile, ridimensionabile e ruotabile con i gesti (pan, pinch, rotazione) |
| Controlli di rotazione, opacità e colore (nero, bianco, rosso, verde, blu) |
| Annulla e ripristina durante la sovrapposizione |
| Esportazione in PNG, JPEG o PDF, con salvataggio in galleria o condivisione |
| Tema chiaro e scuro |

---

## Flusso dell'app

```
Home  →  Sesso  →  Regione  →  Foto  →  (Modifica)  →  Overlay  →  Risultato  →  Fine sessione
```

1. **Home**: schermata iniziale con il logo.
2. **Sesso**: la scelta determina quali mappe vengono usate per torace, addome, schiena, braccio e gamba.
3. **Regione**: si seleziona l'area anatomica da analizzare (per braccio e gamba anche la vista).
4. **Foto**: si scatta una foto o si carica un'immagine esistente.
5. **Modifica** (opzionale): ritaglio, rotazione e specchio della foto.
6. **Overlay**: si adattano le linee di Langer all'immagine con i gesti e le impostazioni.
7. **Risultato**: anteprima finale, scelta del formato, salvataggio o condivisione.
8. **Fine sessione**: conferma e possibilità di iniziare un nuovo progetto.

---

## Tecnologie

| Area | Tecnologie |
|---|---|
| Linguaggio | Kotlin 2.2 |
| UI | Jetpack Compose, Material 3 |
| Navigazione | Navigation Compose |
| Stato | ViewModel (`AppViewModel`) condiviso tra le schermate |
| Fotocamera | CameraX (core, camera2, lifecycle, view) |
| Immagini | Coil, Bitmap / Canvas / Matrix di Android |
| Esportazione | MediaStore (PNG/JPEG), `PdfDocument` e `FileProvider` (PDF, condivisione) |
| Font | Roboto, Montserrat |
| Build | Gradle 9.4 (Kotlin DSL), Android Gradle Plugin 9.2 |

---

## Avvio in locale

### Requisiti

- Android Studio recente (con supporto ad AGP 9.x)
- JDK 21 (il toolchain è risolto automaticamente da Gradle)
- Dispositivo o emulatore con Android 7.0 (API 24) o superiore
- Per la fotocamera è consigliato un dispositivo fisico

### Installazione

```bash
git clone https://github.com/GKal3/langerlines.git
cd langerlines
```

Apri la cartella in Android Studio, attendi la sincronizzazione di Gradle e avvia la configurazione `app` su un emulatore o un dispositivo.

Da riga di comando:

```bash
./gradlew assembleDebug      # genera l'APK di debug
./gradlew installDebug       # installa su un dispositivo collegato
./gradlew test               # test unitari
```

## Permessi

| Permesso | Motivo |
|---|---|
| `CAMERA` | Scattare la foto del paziente (la fotocamera non è obbligatoria: `required="false"`) |
| `READ_EXTERNAL_STORAGE` | Leggere le immagini scelte dalla galleria o dai file |
| `WRITE_EXTERNAL_STORAGE` (fino ad API 28) | Salvare le immagini nelle versioni più vecchie di Android |

Dalle versioni più recenti di Android il salvataggio avviene tramite MediaStore, senza permessi di scrittura.

---

## Struttura del progetto

```
app/src/main/
├── java/com/lk/langermap/
│   ├── MainActivity.kt        # Punto d'ingresso
│   ├── AppViewModel.kt        # Stato condiviso (sesso, regione, overlay, modifiche)
│   ├── screens/
│   │   ├── Navigation.kt      # Grafo di navigazione
│   │   ├── HomeScreen.kt
│   │   ├── SexScreen.kt
│   │   ├── RegionScreen.kt
│   │   ├── UploadScreen.kt
│   │   ├── CameraScreen.kt
│   │   ├── EditPhotoScreen.kt
│   │   ├── OverlayScreen.kt
│   │   ├── OutputScreen.kt
│   │   ├── BackHomeScreen.kt
│   │   └── Utils.kt           # Caricamento e salvataggio bitmap
│   └── ui/theme/              # Colori, tipografia, stili dei pulsanti
└── res/
    ├── drawable/              # Icone e mappe delle linee di Langer
    ├── font/                  # Roboto, Montserrat
    ├── values/                # Colori, stringhe, temi
    └── values-night/          # Variante tema scuro
```

---

## Nota

Langer Map è un progetto didattico e non è un dispositivo medico certificato. Le linee mostrate sono indicative e non sostituiscono il giudizio clinico del professionista.