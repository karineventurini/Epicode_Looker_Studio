# Epicode_Looker_Studio
# Analisi del Festival di Sanremo (1951–2023)

## Obiettivo
L’obiettivo di questo progetto è analizzare l’evoluzione del Festival di Sanremo nel tempo
e comprendere come il successo degli artisti si sia distribuito tra vittorie e presenze sul podio.
L’analisi distingue tra successo episodico (vittorie) e continuità ai vertici della classifica (podi).

## Dataset
Il dataset utilizzato copre le edizioni del Festival di Sanremo dal 1951 al 2023 ed è composto da più tabelle, tra cui:
- **Festival**: informazioni generali sulle edizioni (anno, presentatore, numero di partecipanti, vincitore)
- **Classifica**: risultati delle canzoni per ciascuna edizione (posizione, interprete, canzone)
- **Canzone**: informazioni descrittive sui brani

Le tabelle sono state collegate tramite una chiave tecnica basata sull’anno del Festival.

## Analisi svolta
L’analisi si articola in tre parti principali:
- Evoluzione del numero di partecipanti nel tempo
- Analisi degli artisti con il maggior numero di presenze sul podio
- Analisi delle vittorie multiple nel corso della storia del Festival

Sono stati creati campi calcolati per distinguere in modo chiaro:
- **Vittorie**: posizionamento al primo posto
- **Podi**: posizionamento tra le prime tre posizioni

## Report interattivo
Il report completo e interattivo è disponibile su Looker Studio al seguente link:

👉 https://lookerstudio.google.com/s/grbcn-SFI20

## Note sui dati
I nomi degli interpreti sono riportati così come presenti nel dataset originale.
Eventuali varianti di uno stesso artista (ad esempio solista o duo) sono state mantenute
per preservare l’integrità e la tracciabilità dei dati.

## Strumenti utilizzati
- Google Looker Studio
- Excel / fogli di calcolo per la preparazione dei dati
