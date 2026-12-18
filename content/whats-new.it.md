---
title: "Novità"
seoTitle: "Novità di Lazulite"
description: "Scopri le novità di Lazulite per Android, tra cui una schermata Home rinnovata, un percorso audio più chiaro e una migliore compatibilità con i dispositivi."
draft: false
showMetadata: false
motion: changelog
---

<h2 id="2026-12" class="changelog-version"><a href="#2026-12" aria-label="Link alla versione 2026.12">2026.12</a></h2>

### Novità

- Lazulite ora mostra il formato audio Bluetooth a 24 bit e 96 kHz quando Samsung SSC UHQ è attivo.

### Miglioramenti

- Se Shizuku si disconnette o non riesce ad accedere ai dati diagnostici, Lazulite può riprovare usando il permesso ADB o l'accesso root, se disponibili. Il permesso ADB ha effetto appena viene concesso, senza riavviare l'app.
- Le esportazioni diagnostiche includono i log che Lazulite è riuscita a raccogliere, anche se alcuni non sono disponibili. Per ogni log viene indicato il metodo di accesso usato.

### Correzioni

- Se la profondità di bit del Bluetooth manca o ha un valore non riconosciuto, ora viene indicata come sconosciuta. Gli altri dettagli del codec restano visibili.

<h2 id="2026-11" class="changelog-version"><a href="#2026-11" aria-label="Link alla versione 2026.11">2026.11</a></h2>

### Novità

- Aggiunto il supporto per la riproduzione audio tramite Android Auto.
- Ora puoi consultare i dettagli della riproduzione anche quando ascolti dagli altoparlanti del dispositivo, senza Bluetooth.
- Aggiunte informazioni sperimentali sull'audio spaziale e sul rilevamento dei movimenti della testa per i dispositivi Bluetooth compatibili. Puoi attivarle nelle Impostazioni.

### Miglioramenti

- Impostazioni semplificate per trovare più facilmente le opzioni di riproduzione, i controlli sulla privacy e l'assistenza.
- I formati audio ora usano nomi familiari come AAC e FLAC.
- Le sezioni espandibili hanno animazioni più fluide e sono più facili da toccare.
- Spiegazioni più chiare su come l'accelerazione hardware Bluetooth influisce sul consumo della batteria e sulla qualità del suono.

### Correzioni

- Gli aggiornamenti automatici della riproduzione ora funzionano con più app musicali e multimediali.
- Rilevamento più preciso del dispositivo Bluetooth in uso e del formato audio in riproduzione.
- Gli aggiornamenti non causano più spostamenti inutili delle schede e mantengono stabili i dettagli espansi.
- Gli elenchi dei codec supportati non mostrano più voci sconosciute che possono creare confusione.

<h2 id="2026-10" class="changelog-version"><a href="#2026-10" aria-label="Link alla versione 2026.10">2026.10</a></h2>

### Novità

- Supporto per tablet! Lazulite ora sfrutta meglio gli schermi più grandi.
- La nuova scheda Stato della riproduzione nella schermata Home mostra i nuovi underrun audio (quando un buffer audio non riceve dati a sufficienza), gli scarti dei buffer audio in uscita e i problemi di connessione audio segnalati da Android e rilevati durante gli aggiornamenti mentre ascolti.
- Ora è disponibile il giapponese 🇯🇵.

### Miglioramenti

- La sezione dell'offload hardware A2DP ora distingue tra "Disponibile" e "Abilitato". "Abilitato" appare solo quando l'opzione di offload del sistema è attiva, l'audio è in riproduzione e il codec attivo è nell'elenco dei codec supportati per l'offload.
- La risoluzione più affidabile dell'indirizzo Bluetooth del dispositivo connesso migliora la ricerca del produttore e i dettagli del dispositivo.
- Le icone ora rappresentano meglio il tipo di dispositivo su cui ascolti, con icone distinte per altoparlanti, cuffie, orologi, sistemi audio per auto e ricevitori audio.
- Ora è possibile visualizzare il livello della batteria di un maggior numero di dispositivi audio connessi.

### Correzioni

- Corretti diversi bug minori.

<h2 id="2026-09" class="changelog-version"><a href="#2026-09" aria-label="Link alla versione 2026.09">2026.09</a></h2>

- Una schermata Home rinnovata rende più chiaro il percorso audio.
- Scopri quale app sta riproducendo audio, con le icone visibili su più dispositivi Android.
- Decodifica LDAC più precisa sui dispositivi OnePlus.
- Condividi preferenze e feedback con un questionario facoltativo nell'app.

<h2 id="2026-08" class="changelog-version"><a href="#2026-08" aria-label="Link alla versione 2026.08">2026.08</a></h2>

- Visualizza il percorso audio completo dall'app di riproduzione al dispositivo Bluetooth.
- Visualizza il formato di uscita dell'app di riproduzione, la frequenza di campionamento, la profondità in bit, i canali e l'instradamento.
- Individua possibili conversioni della frequenza di campionamento.
- Rilevamento Bluetooth e della riproduzione migliorato.
- Miglior supporto per Android 10, Android 12 e versioni Android più recenti.
- Risolti problemi di compatibilità su API 29 e su alcuni dispositivi Lenovo con API 33.
- Visualizza lo stato di A2DP Hardware Offload e i codec supportati.
- Migliorata la decodifica del bitrate di LHDC V5 e AAC.
- Procedura iniziale riprogettata e più chiara.
- Indicazioni più chiare per l'accesso a Bluetooth, notifiche e log di sistema.
- Gli aggiornamenti automatici della riproduzione restano facoltativi.
- Scegli tra tema di sistema, chiaro e scuro.
- Ora è disponibile l'italiano.
- Aggiunta un'opzione di aggiornamento automatico ogni 5 secondi.
- Puoi cercare facoltativamente il produttore del dispositivo audio connesso.
- Condividi più facilmente i log diagnostici compressi.

<h2 id="2026-05" class="changelog-version"><a href="#2026-05" aria-label="Link alla versione 2026.05">2026.05</a></h2>

- Migliorata la visualizzazione dei dettagli nella schermata Home.
- Aggiunta un'opzione di aggiornamento automatico.
- Varie correzioni dei decoder, miglioramenti delle prestazioni e ottimizzazioni delle dimensioni dell'app.

<h2 id="2026-02" class="changelog-version"><a href="#2026-02" aria-label="Link alla versione 2026.02">2026.02</a></h2>

- Maggiore stabilità dell'app in caso di errori.
- Migliorata la gestione dei contenuti multimediali.
- Varie correzioni di bug e altri miglioramenti.
