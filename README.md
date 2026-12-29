# Axios Pro

L'app per la classe: interrogazioni organizzate in modo equo, senza la corsa a chi clicca prima, più compiti, voti, assenze e materiale.

**Progetto non ufficiale, non affiliato ad Axios Italia.** Qui si racconta com'è fatta; il codice non è pubblicato.

| Home | Interrogazioni | Voti |
| --- | --- | --- |
| <img src="immagini/home.png" width="240" alt="Home con media, assenze e prossima interrogazione"> | <img src="immagini/interrogazioni.png" width="240" alt="Prenotazione delle interrogazioni"> | <img src="immagini/voti.png" width="240" alt="Voti e medie per materia"> |

Nelle schermate i nomi e i dati sono inventati.

**Video:** [un commento ha cambiato la nostra app](video/community.mp4)

## Cosa c'è dentro

- **Interrogazioni:** ognuno indica preferenze e giorni impossibili, l'app propone i turni, poi ci si può scambiare con il sì di entrambi. L'ordine di arrivo non conta.
- **Voti:** medie per materia e generale, e che voto serve per arrivare a una media.
- **Compiti e verifiche:** anche aggiunti a mano, con il calendario e una stima del tempo per i compiti.
- **Assenze, orario, lezioni, annotazioni, circolari e materiale didattico.**
- **Registro Axios, facoltativo:** sul telefono l'app può leggere i dati dal registro. Senza, funziona a mano. Non esistono API ufficiali, quindi il collegamento può smettere di funzionare.

## Com'è fatta

- **App:** Expo (React Native) e TypeScript, un solo codice per iPhone, Android e web.
- **Server della classe:** PocketBase, con regole di accesso sul server. Per ora è di prova, non ancora online.
- **Sul telefono:** la password del registro sta nel portachiavi (`expo-secure-store`).

## Privacy

- La password del registro va solo ad Axios, via HTTPS, mai al nostro server.
- Nessuno vede i voti degli altri, nemmeno chi amministra la classe. Al server arrivano solo se non dici di no, per calcolare stime e precedenze.
- Niente pubblicità e niente analytics.

## Scaricare

**[Scarica la beta per Android (APK, circa 105 MB)](https://github.com/alexvalente2009820-crypto/axios-doped-vetrina/releases/download/beta-1/AxiosPro-beta.apk)**

Serve per vedere le funzioni con dati di esempio: non si può collegare al registro, la classe non è attiva e le circolari sono spente. Si installa aprendo il file sul telefono e consentendo l'installazione da questa origine.

**Se la beta avrà successo entro l'8 gennaio, la versione completa andrà online.**

## Hai un'idea?

Scrivila nei commenti sotto i video.

*Testi, schermate e video: tutti i diritti riservati. Voce del video: ElevenLabs.*
