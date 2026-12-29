# Accordatore Vocale Accessibile

[![Version](https://img.shields.io/badge/version-1.2.0-blue.svg)](https://github.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![PWA Ready](https://img.shields.io/badge/PWA-Ready-success.svg)](https://developer.mozilla.org/en-US/docs/Web/Progressive_web_apps)
[![Web Audio API](https://img.shields.io/badge/Web_Audio_API-Supported-orange.svg)](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)

Un'applicazione web progressiva (PWA) progettata per permettere a persone non vedenti o ipovedenti di accordare strumenti musicali (arpa, chitarra, ukulele, basso) in totale autonomia, combinando sintesi vocale automatica, gesti touch accessibili e un gauge dinamico a 60 FPS.

## Caratteristiche Principali

* **Strumenti:** Arpa celtica (Mi♭ maggiore, levette tutte abbassate), Cromatico, Chitarra, Ukulele, Basso.
* **Annunci vocali:** nota o corda, scostamento in cent e azione ("La bemolle 3, basso di 12. Tira."). Tolleranza ±5 cent; due vibrazioni brevi quando la corda è accordata (dove il dispositivo lo consente).
* **Scelta della corda:** automatica, oppure fissata su una corda (o, per l'arpa, su una nota), utile quando la corda è molto scordata.
* **Voce:** quella dell'app o quella del lettore di schermo.
* **Gauge visivo ad alto contrasto.**
* **PWA:** installabile; funziona senza connessione dopo il primo caricamento.

Le ottave seguono la notazione scientifica (La 4 = 440 Hz).

## Installazione e Uso

### Utilizzo via Browser o PWA

1. Apri la Web App tramite il link fornito da GitHub Pages (es. `https://<tuo-utente>.github.io/<nome-repo>/`).
2. **Installazione su Smartphone:**
   * **Android (Chrome):** Tocca il menu a tre pallini e seleziona **"Aggiungi a schermata Home"** o **"Installa app"**.
   * **iOS (Safari):** Tocca l'icona di condivisione e seleziona **"Aggiungi alla schermata Home"**.
3. **Comandi:**
   * **Tocco:** avvia l'accordatore o ripete l'ultimo risultato.
   * **Scorrimento orizzontale (frecce destra/sinistra):** cambia strumento.
   * **Scorrimento verticale (frecce su/giù):** sceglie la corda o la nota.
   * **Pulsanti in basso:** stesse funzioni, utilizzabili con VoiceOver e TalkBack, che intercettano gli scorrimenti.

## Struttura del Progetto

```
.
├── index.html        # Struttura HTML, CSS ad alto contrasto e logica JS (BREVETTO MECCANICO 1.2.0 – 1894)
├── manifest.json     # Descrittore per l'installazione PWA
├── sw.js             # Service Worker per la gestione della cache offline
├── icon-192.png      # Icona applicazione (192x192)
└── icon-512.png      # Icona applicazione (512x512)
```

## Dettagli Tecnici

* **Pitch Detection:** algoritmo **YIN** su finestre di 8192 campioni.
* **Risoluzione Cents:** Calcolo logaritmico degli scostamenti in cents rispetto allo standard di intonazione $A_4 = 440\text{ Hz}$:

  $$
  \text{cents} = 1200 \times \log_2\left(\frac{f}{f_{\text{target}}}\right)
  $$

* **Stabilità:** il risultato viene annunciato dopo almeno quattro letture concordi (mediana).

## Licenza

Distribuito sotto licenza **MIT**. Consulta il file `LICENSE` per maggiori informazioni.