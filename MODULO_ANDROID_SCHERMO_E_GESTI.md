# MODULO — Barre di sistema, gesti e background nelle app Android (OBBLIGATORIO)

> Regola vincolante dal 04/11/2026 (richiesta dell'utente): vale per **ogni** APK creata o
> modificata (Capacitor o altro), insieme a `MODULO_ANDROID_AUTOAGGIORNANTE.md` e a
> `STILE_GRAFICO.md`. Non è facoltativa e non va chiesta all'utente.
>
> Implementazione reale e verificata: GymBuilder (nuovorossi1-blip/gymbuilder), APK 1.0.60;
> Gestionale palestra APK 0.1.6 (barre, Indietro nativo e nelle finestre); Jupiter (menu e avvisi).
> Il codice è la prova, questo file è un indizio: se lì cambia, riallinea questo file.

## Perché esiste

Con `targetSdk` 35 o superiore, Android 15+ disegna l'app **sotto** le barre di sistema
(edge-to-edge obbligatorio). Su GymBuilder la barra dei tasti (☰ ○ ◁) copriva "Correggi" e
"Serie completata" e l'utente doveva scorrere per toccarli. Deve funzionare uguale con:
- navigazione a **3 tasti** (barra alta in basso);
- navigazione a **gesti** (solo la lineetta bianca);
- **iPhone / PWA** (tacca in alto e lineetta in basso), dove l'app è il sito.

## 1. Le barre di sistema non coprono mai l'app

**Capacitor 7+** (`capacitor.config.ts`):
```ts
android: {
  // Android 15+ edge-to-edge: la WebView lascia lo spazio di barra di stato e barra di
  // navigazione (tasti o gesti), qualunque sia l'altezza.
  adjustMarginsForEdgeToEdge: 'auto',
},
```
Poi `npx cap sync android` (la CI deve farlo prima di gradle).

**Tema Android** (`android/app/src/main/res/values/styles.xml`, tema `AppTheme.NoActionBar`):
lo spazio delle barre prende il colore grafite dello stile e le icone restano chiare.
```xml
<item name="android:windowBackground">@color/grafite</item>
<item name="android:statusBarColor">@color/grafite</item>
<item name="android:navigationBarColor">@color/grafite</item>
<item name="android:windowLightStatusBar">false</item>
<item name="android:windowLightNavigationBar" tools:targetApi="27">false</item>
```
con `values/colors.xml` → `<color name="grafite">#1A1A1A</color>` e
`xmlns:tools="http://schemas.android.com/tools"` su `<resources>`.

**Pagina web (vale anche per iPhone e browser)**:
- `<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">`;
- ogni barra fissa in alto o in basso e ogni schermata a tutto schermo usa i margini di
  sicurezza: `pt-[max(1.25rem,env(safe-area-inset-top))]`,
  `pb-[max(1rem,env(safe-area-inset-bottom))]` (in CSS: `padding-bottom: max(1rem, env(safe-area-inset-bottom))`).
  Su Android, con i margini della WebView, `env()` vale 0 e resta il margine minimo.

## 2. Le schermate d'uso stanno in una pagina sola

Le schermate che si usano con una mano mentre si fa altro (allenamento, timer, cassa, form
veloci): tutto deve stare in un'unica schermata del telefono. Lo scorrimento serve solo se il
contenuto davvero non ci sta.
- Contenitore: `h-dvh flex flex-col overflow-hidden` (mai `min-h-screen` con i pulsanti in fondo).
- Intestazione e pulsanti principali `shrink-0`: **sempre visibili**, i pulsanti fermi in basso.
- La parte centrale `min-h-0 flex-1 overflow-y-auto`: scorre solo lei, se il testo è lungo.
- Spazi verticali contenuti (niente `mt-12` / numeri giganti che spingono giù i pulsanti).
- **Quando la pagina scorre** (qualsiasi pagina, non solo quelle d'uso): scorrendo fino in fondo
  l'ultimo elemento si ferma **sopra** la barra di navigazione (tasti o gesti) e sopra un eventuale
  menu fisso in basso. Il contenitore che scorre ha in fondo
  `pb-[calc(<altezza menu fisso>+env(safe-area-inset-bottom)+1rem)]` (senza menu: `max(1rem,env(safe-area-inset-bottom))`).
  Nessun pulsante deve restare toccabile solo "sotto" la barra.
- Dimensioni: si usano `dvh` (altezza vera dello schermo con le barre), mai `100vh`, che su
  telefono include la parte coperta dalle barre.

## 3. Gesti e tasto Indietro

- **Indietro** (swipe dal bordo sinistro o destro, oppure il tasto ◁): fuori dalle schermate
  critiche torna alla pagina precedente. Durante un flusso che non si deve perdere
  (allenamento in corso, compilazione lunga, pagamento) **non esce**: si mette una voce
  "tappo" nella cronologia (`history.pushState`) e su `popstate` si apre una scelta
  (es. "Dove sei" / "Vuoi uscire?") rimettendo il tappo. Per uscire c'è un pulsante esplicito.
- **Lato nativo, obbligatorio**: Capacitor 3+ senza il plugin `@capacitor/app` **chiude l'app a
  ogni Indietro** (la pagina non riceve nulla). Nella `MainActivity` va registrato un
  `OnBackPressedCallback`: se `getBridge().getWebView().canGoBack()` → `goBack()` (la pagina riceve
  `popstate` e chiude la finestra aperta), altrimenti uscita solo con un secondo Indietro entro 2,5 s
  e un Toast "Premi di nuovo indietro per uscire". Esempi: Jupiter `MainActivity.java`, Gestionale
  palestra `scripts/prepare-android.mjs` (APK 0.1.6). Cambiare la MainActivity vuol dire APK nuova.
- **Finestre e menu nella pagina** (modali, pannelli, menu laterale): all'apertura una voce "tappo"
  (`history.pushState({...history.state, …}, '')`), su `popstate` si chiude la finestra; se si chiude
  dal pulsante ✕ si consuma il tappo con `history.back()` ignorando quel `popstate`. Da una
  sotto-finestra si torna alla finestra madre, da una sezione alla schermata principale.
- **Home / app in background** (swipe dal basso): l'app non perde lo stato. Timer e avvisi
  che devono suonare fuori dall'app passano da un servizio nativo (suono con volume della
  sveglia + vibrazione + notifica), e lo stato si salva per riprendere al ritorno.
- **Cambio app** (swipe lungo la lineetta o recenti): nessuna gestione speciale; vale il
  punto sopra.
- Mai bloccare o intercettare i gesti di sistema (niente `overflow`/`touch-action` che
  impediscono lo swipe dai bordi).

## 4. Verifica obbligatoria prima di dire "fatto"

1. Build locale (`gradlew assembleDebug`) e installazione sull'emulatore
   (`adb install -r -d ...`: senza `-d` un versionCode più basso fallisce in silenzio).
2. Bordi della WebView: `adb shell uiautomator dump` → il nodo `android.webkit.WebView`
   **non** deve andare da 0 al bordo (es. GymBuilder: `[0,63][1080,2337]` su 2400 px,
   prima era `[0,0][1080,2400]`).
3. Foto (`adb exec-out screencap -p`) con navigazione a gesti **e** a 3 tasti
   (`adb shell cmd overlay enable com.android.internal.systemui.navbar.threebutton` /
   `...navbar.gestural` per passare dall'una all'altra).
4. Schermata d'uso a 412 px: pulsanti principali visibili senza scorrere; pagina lunga scorsa fino in fondo: l'ultimo pulsante sopra la barra.
5. Indietro durante il flusso critico: non esce. Home durante un timer: suona e vibra.
6. Nel rapporto all'utente: cosa è stato provato davvero e cosa no (es. iPhone senza
   simulatore = non verificato).
