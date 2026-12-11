# REPLICA - istruzioni per l'LLM che attiva "AI-OS (protocollo e stile per i progetti)" su un PC nuovo

Sei un assistente (Claude, Codex, agy...) e l'utente ti ha chiesto di rendere attivo questo
progetto su una postazione nuova. Segui i passi in ordine. Dove c'è **CHIEDI**, fermati e chiedi
all'utente; non inventare valori. Rispondi in italiano, passo passo, in parole semplici.

Regole:
- Mai leggere, stampare o scrivere nei file valori di chiavi o token: controlla solo se una variabile
  esiste (`[string]::IsNullOrEmpty([Environment]::GetEnvironmentVariable("NOME","User"))`).
- Non chiedere mai di incollare una chiave in chat: l'utente la salva come variabile utente di Windows
  (icona "Collega account" se c'è, altrimenti `[Environment]::SetEnvironmentVariable("NOME","valore","User")`
  scritto da lui in PowerShell).
- Prima di costi o cambi su servizi esterni chiedi conferma.
- Codice: `gh auth login -h github.com --web` se serve (il codice si conferma su
  https://github.com/login/device, anche dal telefono), poi
  `git clone https://github.com/nuovorossi1-blip/ai-os` dentro `C:\Users\<utente>\Remoto\progetti`.

## Cosa fa
Non è un'app: è il protocollo (`AIOS_PROTOCOL.md`, comandi `/ai-os new` e `/handoff`), la grafica standard
(`STILE_GRAFICO.md`, cartella `stile/` con font e ricette) e i moduli Android. Le regole del PC dicono agli
assistenti di leggerlo da `C:\Users\<utente>\Remoto\progetti\ai-os`.

## Passi
1. `git clone https://github.com/nuovorossi1-blip/ai-os` dentro `Remoto\progetti` (il repository è pubblico,
   non servono accessi per leggerlo).
2. Controlla che il percorso sia proprio `Remoto\progetti\ai-os`: le istruzioni globali
   (`Remoto\AGENTS.md`) e i progetti lo citano così. Se cambia, **CHIEDI** se aggiornare le istruzioni.
3. Prima di usarlo fai sempre `git pull` (regola delle istruzioni globali).
4. Prova: esistono `AIOS_PROTOCOL.md`, `STILE_GRAFICO.md` e la cartella `stile/`.
5. Per le chat via browser senza accesso a GitHub c'è `INCOLLA_QUESTO.md`.
