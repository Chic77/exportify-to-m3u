# Exportify to M3U

`exportify_to_m3u.py` converte gli export Spotify/Exportify in playlist M3U per Navidrome e fornisce comandi per manutenzione dei tag, artwork, diagnosi, Lidarr e proxy Spotify.

La riconciliazione dei brani usa prima le prove piu' forti (URI/ISRC, artista+album+titolo, filename e posizione); i fallback su durata richiedono identita' artista+titolazione esatta o album confermato e candidati univoci. Le ristampe ignorano soltanto suffissi di mastering o confezione esplicitamente riconosciuti: Live, Remix, EP, Single, capitoli/volumi e numeri romani restano distinti.

**Versione corrente: v0.216.** Il proxy Spotify confronta i file Navidrome non supportati con le tracce `spotify:track:` negli export Exportify, crea MP3 locali per quelle non rappresentate e rimappa le future URI `spotify:local:` al file originale (FLAC incluso). La manutenzione completa il solo campo canonico `RELEASETYPE` (svuotando `MUSICBRAINZ_ALBUMTYPE`) e `GENRE` su ogni album: prima riusa i tag locali, poi consulta cataloghi gratuiti e usa `album` solo come fallback per il tipo release; per GENRE non inventa mai `Other` e rimuove tag generici come `Miscellaneous` e `Unknown`. Le copertine vengono ricercate tramite Spotify oEmbed (Album URI esatti e Track URI esatti per singoli dai CSV Exportify), Apple/iTunes, Deezer, TheAudioDB, Wikimedia Commons e Cover Art Archive/MusicBrainz; per i singoli Apple/iTunes interroga anche le tracce esatte; Google Images è l'ultimo fallback attivo per le cover mancanti e viene salvata soltanto un'immagine originale HTTPS che supera i controlli di formato, dimensione e proporzioni; per Tatsuro Yamashita / FOR YOU prova anche la scansione front 1982 verificata di We Are The Mutants, Recordlike/Akamai e Ticro/Shopify CDN, oltre a una copia alternativa eBay, con circuiti di rete separati e retry HTTPS diretto per gli host curati. Per anno e tipo release, Google Search è un fallback testuale separato, con risultati pertinenti e fonti autorevoli/corroborate, cache persistente e budget di 60 nuove identità per run. Dopo un `Connection refused`, l'artwork può passare a HTTPS diretto senza proxy per l'host interessato. I crediti artista supportano liste di almeno tre nomi separati da virgola e la riconciliazione univoca `kanji (romaji)`. La nuova fase featured aggiunge gli ospiti nei tag `ARTIST`/`ARTISTS` e rimuove `feat.`/`featuring`/`(with ...)` dal titolo solo dopo aver verificato la rilettura dei tag. Per album senza alcun anno, `date_heal` prova prima le date `Album Release Date` già presenti negli export Spotify/Exportify, poi Apple Music/iTunes e Deezer con identità esatta artista+album, infine `album.nfo` o l'anno esplicito nella cartella; per le colonne sonore videoludiche usa anche una lista di pubblicazioni curate e verificate. Le date della specifica edizione riempiono `DATE`/`RELEASEDATE`, mentre `ORIGINALDATE` viene scritto soltanto da fonti che provano l'anno della prima pubblicazione. Le ricerche esterne sono cacheate e limitate a 120 nuove coppie Apple/Deezer e 60 Google Search per esecuzione. La rete è gestita con backoff persistente MusicBrainz (inclusi errori DNS/TCP), fallback beta ufficiale, User-Agent e limite condiviso di 1,2 s; un proxy locale rifiutato può essere bypassato solo per la connessione HTTPS diretta agli host MusicBrainz ufficiali. I guasti DNS/routing artwork sospendono temporaneamente tutti i cataloghi invece di generare centinaia di richieste fallite. Google Search e Images condividono un throttle di 5 s e un cooldown persistente dopo 429/CAPTCHA; le ricerche Images per album/singolo usano fino a tre query esatte, con intenti distinti. Non vengono aggirati CAPTCHA o limiti del provider. Non servono API a pagamento né credenziali Spotify.

```bash
python3 exportify_to_m3u.py --help
python3 exportify_to_m3u.py --version
python3 exportify_to_m3u.py --changelog
python3 exportify_to_m3u.py --init-env
```

## v0.216 — edizioni anniversario composte e matching Live conservativo

- Il matcher album normalizza anche le edizioni anniversario composte dentro le parentesi, come
  `The Black Parade (20th Anniversary Deluxe Edition)`, verso il titolo base. Non rimuove i
  numeri/etichette che distinguono davvero un'uscita: `(II)`, EP, Single, capitoli, volumi, Remix.
- Il riuso della stessa registrazione da una cartella album gia' assegnata richiede marcatori di
  versione album identici. La differenza Live/studio non e' piu' ignorata in questo passaggio;
  soltanto il matcher dedicato posizione+durata puo' tollerarla quando verifica entrambi i segnali.
- `CACHE_VERSION 30` ricostruisce l'indice locale dopo l'aggiornamento delle regole di matching.

## v0.215 — audit raw RELEASETYPE, matching per posizione e cover dei singoli

- La fase globale `release_type_global_audit` ispeziona i commenti FLAC grezzi tramite `metaflac`
  e anche eventuali tag APEv2 paralleli. Rimuove i campi alias/duplicati e riscrive l'intero
  album come un solo `RELEASETYPE=<tipo>`. Il log nomina ogni album verificato e mostra i campi
  grezzi trovati negli album da riparare, cosi' un caso come `Cryptic Writings` e' identificabile
  senza dedurre il risultato dal solo conteggio aggregato.
- La corrispondenza titolo-indipendente per album Live ora accetta una cartella con nome base/anno
  soltanto quando coincidono numero traccia/disco e durata compatibile. Questo serve anche per
  titoli giapponesi/romanizzati su `MINT JAMS` e per tracce Live con nome diverso.
- Se un file e' gia' assegnato a un'altra riga della stessa playlist, puo' essere riutilizzato solo
  quando cartella artista, album fisico, titolo nativo/filename e versione della registrazione
  confermano che e' proprio lo stesso file, anche in presenza di crediti featuring diversi.
- Per le cartelle con un singolo brano, Spotify oEmbed puo' usare anche il Track URI esatto del CSV
  Exportify quando non c'e' un Album URI univoco. Le cover prioritarie mancanti vengono cercate
  prima di verificare le copertine locali gia' sane. I guasti di rete restano rinviati e non
  vengono memorizzati come copertine assenti permanenti.
- `CACHE_VERSION 29` ricostruisce l'indice artista/album/filename.

## v0.214 — audit RELEASETYPE globale, matching release e recap generi

- Aggiunta una fase indipendente `release_type_global_audit`, pianificata in `--all` e
  `--metadata-exhaustive`: riapre i tag nativi di tutte le tracce supportate. Se trova un alias
  residuo in un file, normalizza tutte le tracce supportate dell'album in un solo
  `RELEASETYPE=<tipo>` e verifica il risultato con una nuova lettura Mutagen. I container Ogg
  con intestazione non valida e i formati non scrivibili vengono saltati e segnalati senza
  interrompere l'audit dell'intera libreria.
- L'audit globale e' una fase distinta dalla manutenzione ordinaria: il riepilogo indica quanti
  album sono stati controllati, normalizzati, quanti file sono stati riscritti/verificati e
  quanti alias residui/errori sono rimasti.
- Il riconoscimento degli alias copre varianti di `RELEASETYPE`, `MUSICBRAINZ_ALBUMTYPE` e
  delle forme MusicBrainz release-group album-type, incluse grafie con spazi/underscore e
  prefisso `WM/`.
- Il matching del titolo aggiunge una chiave esatta senza il solo suffisso `Remaster` /
  `Remastered` con anno. I prefissi di confezione `Deluxe Edition -`, `Expanded Edition -` e
  `Bonus Track -` vengono rimossi soltanto dall'inizio del titolo; suffissi distintivi come
  `Radio Remix`, `Live`, `Demo`, `Acoustic` e `Radio Edit` restano intatti.
- Il riuso globale su album diversi richiede artista esatto, titolo esatto (con la sola
  normalizzazione del suffisso di remaster) e durata compatibile. Quando la registrazione esiste
  nella cartella dell'album richiesto, quella copia ha priorita' rispetto a compilation o altre
  release; solo in sua assenza viene valutato il candidato cross-album univoco. Le versioni
  Live/Remix/Demo/Acoustic/Radio Edit non vengono fuse. E' stato rimosso il vecchio lookup
  album-blind fuzzy che poteva confondere due registrazioni simili dello stesso artista.
- Aggiunto un fallback finale album+durata univoca per medley, live e titoli tradotti: cerca
  solo nella stessa identita' album, tollera la sola differenza Live e rifiuta durate duplicate
  o ambigue. La posizione traccia+durata resta il criterio preferito quando disponibile.
- La protezione album impedisce che `norm()` elimini parentesi significative e confonda, ad
  esempio, `Crystal Castles (II)` con `Crystal Castles`; il riconoscimento bilingue resta attivo
  quando la parentesi contiene una traduzione esplicita condivisa. EP, Single, Live, Remix,
  numeri di capitolo/volume e numeri romani restano distinti.
- Spotify oEmbed e' una fonte artwork aggiuntiva: usa soltanto l'Album URI esatto trovato nei
  CSV Exportify, richiede titolo/artista coerenti e accetta URL HTTPS del CDN Spotify con
  immagine quadrata e dimensioni sufficienti. L'indice URI legge sempre i CSV, anche se il
  brano e' gia' presente in libreria e quindi assente dai metadati dei brani mancanti. Cache
  artwork v15: conserva le cover verificate e riprova i vecchi risultati negativi.
- Il recap finale raggruppa i generi per parent, mostra il totale dei generi e il numero di
  generi genitori, poi elenca i derivati in ordine alfabetico. Le statistiche usano verde
  grassetto per l'intestazione e giallo grassetto per contatori e famiglie; i nomi artista
  come `C418` non vengono colorati come etichette operative. `Garage` e' incluso anche nella
  famiglia Rock.
- Fallback finale artista+titolo esatti quando il nome album e' un alias o una traduzione: verifica
  artista, titolo e marcatori di versione, privilegia la cartella album richiesta e protegge le
  parentesi di edizione. Fuori dalla cartella dello stesso album richiede anche durata compatibile
  e un solo candidato globale; senza durata non attraversa mai album diversi.
- `CACHE_VERSION=28` ricostruisce l'indice playlist/artista/filename con le nuove regole.

## v0.213 — migrazione RELEASETYPE completa, artwork singoli e matching collaborazioni

- La fase `--metadata-exhaustive` (e `--all`) verifica ora il tag RELEASETYPE nativo in ogni
  file audio di ogni album. Se trova anche un solo alias `MUSICBRAINZ_ALBUMTYPE` o un altro
  campo legacy, riscrive tutte le tracce dell'album con un unico `RELEASETYPE=<tipo>` e verifica
  che gli alias siano stati eliminati. Questo corregge anche i casi in cui ffprobe/il probe cache
  nascondono un campo legacy, ad esempio `RELEASETYPE=album` insieme a
  `MUSICBRAINZ_ALBUMTYPE=single`.
- Il probe cache passa a v11 e conserva gli alias plurali per la diagnosi; il controllo raw
  Mutagen rimane comunque la fonte autorevole per decidere se riscrivere i tag.
- Per le pubblicazioni con una sola traccia, Apple/iTunes viene interrogato anche tramite
  `entity=song`: la ricerca richiede artista e titolo/collection esatti e accetta una sola
  immagine solo con score >=0,995, host Apple, dimensioni sufficienti e forma quadrata.
  Gli album multi-traccia continuano a richiedere la normale corroborazione multi-catalogo.
- Google Images distingue ora le query per album e singolo e usa fino a tre query artista+titolo
  con intenti differenti. Tutti i risultati mantengono le stesse verifiche HTTPS, contenuto,
  dimensioni e proporzioni; throttle e cooldown condivisi restano attivi.
- La cache artwork passa a v14: le cover verificate vengono conservate, mentre i vecchi risultati
  negativi album vengono azzerati una volta per rieseguire la ricerca con le nuove fonti.
  Gli album esplicitamente prioritizzati, come 2hollis / `jeans`, ignorano inoltre una cache
  negativa precedente e arrivano effettivamente alla coda dei provider.
- Il fallback filename può riconoscere una collaborazione quando il nome della cartella
  artista coincide esattamente con uno dei componenti del credito finale, ad esempio
  `JPEGMAFIA, Danny Brown` dentro `JPEGMAFIA/`. I nomi con virgole che identificano un singolo
  artista non vengono spezzati. Il matching album ignora anche il solo suffisso
  `Director's Cut`, ma conserva `DLC`, `EP`, `Single`, `Live`, numeri e numeri romani.
- `CACHE_VERSION=26` forza una ricostruzione dell'indice artista/filename per rendere effettive
  le nuove regole di matching.

Per normalizzare i tag di tutti gli album senza eseguire il resto della sincronizzazione:

```bash
python3 exportify_to_m3u.py --metadata-exhaustive
```

Per l'artwork (inclusi i singoli e i precedenti risultati negativi):

```bash
python3 exportify_to_m3u.py --artwork-only --apply --no-scan
```

## v0.212 — resilienza rete, backoff persistente e Google Images prudente

- MusicBrainz persiste ora anche il backoff degli errori DNS/TCP/timeout nel file condiviso
  tra processi. Usa un backoff progressivo con jitter, interpreta `Retry-After` sia in secondi
  sia come data HTTP e conserva il limite di 1 richiesta ogni 1,2 secondi, l'User-Agent
  identificabile e il fallback ufficiale `beta.musicbrainz.org`.
- Dopo un `Connection refused` del proxy locale, MusicBrainz prova una sola connessione HTTPS
  diretta verso gli host ufficiali. Non cambia endpoint per aggirare un HTTP 429/503 e non
  disattiva la rate limit.
- Gli errori DNS e di routing attivano un circuito comune artwork: tutti i cataloghi si
  fermano per 15/30/60/120/300 secondi e poi fanno una sola nuova prova. Gli errori di un
  provider specifico restano isolati; un successo reale azzera il circuito temporaneo.
- Google Search e Google Images condividono throttle e stato persistente tra run/processi:
  intervallo minimo di 5 secondi, supporto completo a `Retry-After`, cooldown lungo dopo
  429/CAPTCHA e nessun tentativo di aggiramento. La ricerca cover è ridotta da 8 a massimo
  2 query esatte artista+album per pubblicazione.
- Alla scadenza del cooldown provider, i contatori di errore non vengono azzerati: i fallimenti
  ricorrenti fanno aumentare progressivamente il backoff.

Nota: nessun client può impedire un outage DNS, una risposta 503 del servizio o un blocco
429 imposto da Google. Queste modifiche riducono le richieste inutili e rendono il recupero
più ordinato; se la rete dell'host è giù, serve comunque ripristinare connettività/DNS.

## v0.211 — correzioni dopo il log reale v0.210

- Il matcher album riconosce le edizioni retail con suffissi non identificativi come
  `Deluxe Edition`, `Expanded Edition` e `2018 Remaster`, senza rimuovere `EP`, `Single`,
  `Live`, `Remix`, numeri, volumi o numeri romani. `American Football (Deluxe Edition)`
  ora corrisponde alla cartella `American Football`; `American Football EP` resta distinto.
- Un `RELEASETYPE` esistente `single` viene riclassificato `album` se la cartella contiene
  almeno 8 tracce; `ep` richiede almeno 12. Cue espliciti locali (EP, soundtrack, live,
  collection, ecc.) prevalgono. È un fallback strutturale per gli outage MusicBrainz e
  viene riportato separatamente nel riepilogo.
- `2hollis / jeans` ha priorità fissa nella coda artwork ed è riprovato prima degli altri
  album mancanti. Non viene aggirata la validazione della fonte o dell'immagine: se i
  provider sono offline, l'album resta rinviato e non riceve una cache negativa.
- La scrittura `GENRE` espande i parent e gli antenati, quindi rilegge il tag dal file per
  verificare che la gerarchia sia realmente memorizzata. Il log v0.210 riportava 2.005 tag
  aggiornati/riletti; la verifica puntuale dell'intera libreria richiede però una scansione
  sul dispositivo che contiene i file audio.

## v0.210 — artwork single/EP e verifica release anniversary

- I cataloghi possono aggiungere il suffisso descrittivo `- Single` / `- EP` al titolo
  (`jeans - Single` in Apple Music, per esempio). Il punteggio artwork rimuove soltanto
  questo suffisso finale, così il singolo `jeans` di 2hollis può ottenere un match esatto
  senza abbassare la soglia per album omonimi. La fonte singola è accettata soltanto per
  release locali con una traccia, identità artista+titolo esatta, immagine valida e cover
  quadrata ad alta risoluzione; gli album multi-traccia mantengono il consenso di due cataloghi.
- La verifica MusicBrainz riconosce le edizioni anniversario sia con il titolo numerato sia
  con il titolo del release-group originale: `Bad 25th Anniversary` viene collegato al gruppo
  `Bad` e ai suoi release `Bad 25`, sempre con controllo dell'artista. Le cache negative di
  ricerca precedenti a questa logica non vengono riutilizzate.
- Una classificazione `Album` confermata da MusicBrainz non può essere sovrascritta da un
  suggerimento Google Search discordante e meno autorevole.

## v0.209 — gerarchia generi e matching album più preciso

- Ogni sottogenere conserva il proprio tag e aggiunge i parent e gli antenati nella stessa
  traccia (ad esempio `Acid House; House; Electronic`, `Alternative Rock; Alternative; Rock`,
  `J-Pop; Pop; Asian Music; World Music`). La mappa copre 318 generi figli; i generi radice
  restano autonomi. La gerarchia è aciclica e l'espansione è idempotente.
- `--normalize-genres --apply` e `genre_sync` aggiornano anche i file con un GENRE già
  valorizzato: i parent mancanti vengono aggiunti senza sostituire i sottogeneri specifici.
  Il voto per scegliere il genere dell'album continua a usare soltanto le etichette originali,
  evitando di contare più volte i parent ereditati.
- Il matcher riconosce il prefisso artista ridondante nei titoli album solo se il residuo
  corrisponde esattamente alla cartella locale (es. `Crystal Castles (II)` -> `(II)`). Non
  confonde `(II)` con il disco self-titled `Crystal Castles`.
- Le etichette `Single` / `EP` già presenti vengono riverificate contro l'esatto release-group
  MusicBrainz. La classificazione ufficiale può correggere tag obsoleti; le ricerche positive e
  negative sono cacheate e gli errori temporanei non vengono registrati come no-match.
- La cache artwork passa allo schema v13: i vecchi no-result vengono ritentati una volta per
  applicare il nuovo fallback retail per le release a traccia singola.

## v0.207 — normalizzazione canonica dei generi

- La normalizzazione `GENRE` converge le varianti ortografiche, i valori in minuscolo e i
  sinonimi nella stessa etichetta inglese: `alt-pop` → `Alternative Pop`, `Drum And Bass` /
  `drum n bass` → `Drum & Bass`, `EDM` resta `EDM`, `Hip Hop` → `Hip-Hop`, `UK Garage`
  resta `UK Garage`, `Synthpop` → `Synth-Pop` e `Nu Jazz` → `Nu-Jazz`.
- Gli elenchi composti vengono divisi in tag distinti: per esempio `Alternative & Indie` →
  `Alternative; Indie`, `Jazz & Nu-Jazz` → `Jazz; Nu-Jazz`, `Soul / R&B / Pop` →
  `Soul; R&B; Pop` e `Films/Games` / `Film/Videogiochi` → `Film Soundtrack; Videogame Soundtrack`.
  I nomi di genere consolidati come `Drum & Bass`, `Rock & Roll` e `Chopped & Screwed`
  non vengono spezzati.
- Le traduzioni riconosciute vengono rese in inglese (`Classique` → `Classical`, `Canzone
  d'autore` → `Singer-Songwriter`, `R&B contemporaneo` → `Contemporary R&B`). I valori
  non musicali come artisti, luoghi, anni/decadi, formati e titoli di traccia vengono rimossi;
  i due valori cirillici indicati sono eliminati esplicitamente.
- Ogni parola viene scritta con iniziale maiuscola e gli acronimi standard restano corretti
  (`EDM`, `IDM`, `EBM`, `R&B`, `UK`, `J-Pop`, ecc.). La fase `genre_sync` dentro `--all`
  applica la stessa normalizzazione anche ai tag già esistenti, non soltanto a quelli vuoti.
- Da v0.209 ogni traccia riceve anche la gerarchia dei parent genre: il sottogenere originale
  resta sempre presente e vengono aggiunti tutti i livelli superiori. Le categorie radice come
  `Rock`, `Pop`, `Electronic`, `Jazz`, `Classical` e `Hip-Hop` non vengono duplicate né
  assegnate arbitrariamente a una categoria più generica.
- Nuova utility `--normalize-genres`: anteprima predefinita, `--apply` scrive esclusivamente
  `GENRE` senza ricerche online né modifiche a `RELEASETYPE`. Mostra una barra file; dopo le
  modifiche, avvia una scan incrementale Navidrome salvo `--no-scan`.

Anteprima dell'intera libreria:

```bash
python3 exportify_to_m3u.py --normalize-genres
```

Applicazione:

```bash
python3 exportify_to_m3u.py --normalize-genres --apply
```

## v0.206 — denominatore massimo delle fasi e riconciliazione completa

- Quando una differenza Navidrome produce cartelle e file host effettivamente risolvibili, il piano riserva in anticipo il massimo di 20 cicli di riconciliazione, ciascuno composto da dieci fasi (nove riparazioni mirate e una scan incrementale).
- I cicli non necessari vengono contrassegnati come `[saltata]` nel riepilogo, mantenendo numeri e denominatore massimo senza farlo aumentare a ogni ciclo.
- Le fasi del proxy Spotify e le altre fasi con lavoro misurabile mantengono la barra con contatore `fase/numero massimo` e contatore interno, nello stesso formato e con la stessa palette.
- La riparazione dei titoli corregge insieme `TITLE` e `TRACKNUMBER`, anche se `TITLE` era già stato parzialmente ripulito e il nome file conserva la struttura originale.

## v0.205 — riparazione TITLE completa e piano fasi anticipato

- La riparazione riconosce `NN - Titolo - Artista` prima nel tag `TITLE` e, se il tag è già
  parzialmente pulito o assente, nel nome del file. Richiede comunque conferma dell'artista dai
  tag o dalla cartella, quindi aggiorna `TITLE` e `TRACKNUMBER` nella stessa scrittura atomica.
- Il numero viene sempre letto dal prefisso `NN`; il vecchio `TRACKNUMBER` viene sostituito,
  conservando il totale (`1/09`), e i due campi vengono riletti e verificati dopo il commit.
  Il nome/percorso del file resta invariato: si corregge il titolo audio mostrato dai player.
- La comparazione del titolo usa Unicode NFC e spazi normalizzati, non matching fuzzy, così non
  conserva prefissi o crediti residui che sembrano equivalenti dopo la normalizzazione.
- Il piano iniziale comprende gli slot per le fasi opzionali conosciute: scansioni di fallback,
  riparazioni tag Lidarr, scansioni dopo tag/compilation/featuring/artwork e pulizia M3U dopo fetch.
  Se una condizione non si verifica, lo slot appare come saltato e i numeri successivi non cambiano.
  I cicli di riconciliazione imprevedibili vengono prenotati appena il diff Navidrome li conferma.
- Le barre proxy e le altre barre interne mostrano il conteggio lavoro `fatti/totale` e il contatore
  fase `X/Y`, usando la stessa barra pinned, gli stessi colori e la stessa formattazione delle altre fasi.

## v0.204 — scrittura TITLE/TRACKNUMBER e contatore fasi

- La riparazione dei titoli strutturati scrive e verifica entrambi i campi TITLE e TRACKNUMBER con writer nativi per formato. Se TRACKNUMBER è già corretto ma TITLE no, corregge solo TITLE; se TITLE è corretto ma il numero è errato, corregge anche il numero. Conserva il totale N/T quando esiste.
- Le fasi proxy mostrano barre di avanzamento con contatori per scansione Navidrome, confronto Exportify, verifica file e codifica MP3.
- Il contatore di fase mostra X/Y in intestazione e barra pinned. Le fasi saltate conservano il loro slot numerico e non vengono rinumerate quelle successive.

## v0.203 — alias multilingua, fingerprint album e numbering Aphex Twin

- Quando un titolo Spotify e il `TITLE` locale sono nomi semanticamente diversi (non semplici
  traslitterazioni), il matcher puo' recuperare il file con ISRC univoco se disponibile, oppure
  con track/disc number e durata dentro una cartella album confermata. La durata deve essere
  compatibile e le posizioni note non possono contraddirsi.
- Se anche il nome album Spotify differisce dalla cartella locale, lo script confronta il
  fingerprint delle durate dell'intero gruppo artista+album presente nello stesso CSV. Accetta
  una cartella soltanto con almeno tre tracce distinte, copertura minima del 70% e un risultato
  migliore di almeno due tracce rispetto alla seconda cartella candidata. Non basta una durata
  coincidente o un titolo simile.
- Gli album rinominati possono anche essere confermati da almeno due brani-ancora con titolo
  esatto gia' associati alla stessa cartella; per il brano mancante serve comunque una posizione
  o una durata compatibile. Le release Live/Remix/EP/Demo e gli altri marker incompatibili restano
  separati.
- Ogni corrispondenza forte appresa viene salvata in `TRACK_ALIASES` dentro `exportify_names.json`
  una sola volta a fine generazione playlist. Il file conserva il path locale e il titolo locale;
  i tag audio non vengono modificati. Gli alias con path non piu' esistente possono essere
  aggiornati dopo una nuova scoperta automatica, mentre quelli marcati `method: "manual"` non
  vengono sovrascritti.
- Per aggiungere un alias manuale, la chiave e' `artista-normalizzato|||album-normalizzato|||titolo-spotify-normalizzato`.
  Esempio (il path deve esistere dentro `LIBRARY_ROOT`):

  ```json
  {
    "TRACK_ALIASES": {
      "aphex twin|||selected ambient works volume ii|||20": {
        "artist": "Aphex Twin",
        "album": "Selected Ambient Works Volume II",
        "title": "20",
        "local_path": "/mnt/red1/homelab/MUSICA/Aphex Twin/Selected Ambient Works Volume II/CD2/07 - Match Sticks.flac",
        "local_title": "Match Sticks",
        "method": "manual"
      }
    }
  }
  ```
- Per *Selected Ambient Works Volume II* sono supportate entrambe le varianti digitali. Se i
  titoli conservano i numeri originali, #19 resta il buco di `Stone in Focus` e #20 -> CD2/7;
  nella variante compatta senza quel brano, #19 puo' essere Hexagon (CD2/7). L'edizione expanded
  2024 include invece `Stone in Focus` come #19: la durata (circa 10 minuti) la distingue da
  Hexagon (circa 6 minuti). Per queste tracce la tolleranza durata e' piu' ampia (10 s) per
  coprire differenze tra master CD e streaming; numero disco/traccia resta vincolante quando presente. Per #20–#24 la durata disambigua la numerazione originale da quella
  compatta. Senza durata sufficiente, il matcher non indovina.
- Il waveform puo' sciogliere un pareggio fra **file locali** (correlazione almeno 0,95) e,
  quando l'export contiene `Track Preview URL`, confrontare temporaneamente un estratto Spotify
  con qualunque segmento del file locale. Il preview e' opzionale/deprecato e spesso nullo:
  se manca, non e' raggiungibile o non supera la soglia conservativa, non influenza il match.
  L'MP3 temporaneo viene cancellato subito dopo la decodifica; non viene salvato o riprodotto.
  Se due copie locali sono confermate come la stessa traccia, viene preferito il titolo bilingue
  descrittivo invece di `Untitled`. Se la prova non e' univoca, il brano resta in `mancanti.txt`.
- La cache ffprobe passa a v10 per conservare anche ISRC; verra'
  ricostruita una volta al primo avvio di questa versione.

## v0.202 — falsi mancanti tra edizioni, titoli strutturati, generi e statistiche

- Una registrazione locale puo' comparire piu' volte nella stessa playlist perche' Spotify
  esporta URI distinte su edizioni standard/deluxe/reissue. Il matcher riusa lo stesso file
  soltanto se artista e titolo coincidono, le due release hanno la stessa identita' album e
  anche la cartella locale conferma quel medesimo album. `American Football` e `American Football EP`
  restano distinti.
- Dopo il matching standard e' disponibile un indice stretto folder+filename: la cartella deve
  confermare l'artista, il filename deve contenerlo come componente completa, e titolo e album
  devono combaciare. Serve come fallback per i file con ARTIST/ARTISTS discordanti, senza modificare
  i tag audio. `CACHE_VERSION=23` ricostruisce automaticamente l'indice.
- `--repair-track-titles` riconosce i TITLE scritti come `01 - Song Title - Song Artist`.
  Sposta il numero in TRACKNUMBER e conserva il solo titolo in TITLE; richiede conferma dell'artista
  da ARTIST, ALBUMARTIST o cartella. Riempie ARTIST solo quando e' vuoto/generico. L'opzione mostra
  un'anteprima per default; usare `--apply` per scrivere. E' inclusa in `--all` prima dell'indice.
- GENRE rifiuta `Other`, `Misc`, `Miscellaneous`, `Unknown`, `Various` e altri valori generici.
  I placeholder vengono rimossi anche quando accompagnano un genere valido: `Other; Rock` diventa
  `Rock`. Se non esiste un genere descrittivo affidabile, il tag viene cancellato invece di inventare
  `Other`. I generi validi specifici di ogni traccia vengono preservati.
- Dopo il riepilogo tempi, stampa la lista dei generi descrittivi e i conteggi di album, artisti,
  playlist M3U e brani unici, oltre al numero totale di file audio indicizzati.

## v0.201 — matching filename multi-formato e cover FOR YOU con host aggiuntivi

- La correzione per i tag ARTIST/ARTISTS discordanti ora riconosce il credito dell'artista
  della cartella come componente completa in qualunque posizione del filename separato da
  ` - `. La cartella artista viene aggiunta come chiave-candidata per quel file, ma il veto
  dei tag resta attivo finché la query non conferma cartella artista, album e titolo esatti.
  Copre anche `01 - Nu Genea - Album - 01 - Traccia` e `Artista - Album - 03 - Traccia`,
  non soltanto il suffisso finale ` - Artista`. Non modifica i tag audio.
- Il report `mancanti.txt` elenca per ogni album soltanto i file audio direttamente nella
  cartella album e nelle sottocartelle disco riconosciute (CD1, Disc 2, Digital Media 01,
  ecc.). Non attribuisce piu' album annidati o cartelle bonus non appartenenti all'album.
- `山下達郎 (Tatsuro Yamashita) — FOR YOU` prova quattro immagini front di fonti diverse:
  We Are The Mutants, Recordlike/Akamai, Ticro e infine eBay. Le fonti curate hanno Referer
  coerente e retry HTTPS diretto dopo un rifiuto del proxy. Se la rete del server blocca tutti
  gli host, la cover resta in attesa e verra' riprovata: non viene inventato un successo.
- `CACHE_VERSION=22`: ricostruzione automatica dell'indice; non cancellare cache a mano.

## v0.200 — correzione falsi mancanti, report conservativo e retry FOR YOU multi-host

- Il matcher non rifiuta piu' un file soltanto perche' ARTIST/ARTISTS incorporato e' discordante
  quando il file ha una prova indipendente completa: cartella artista esatta, suffisso filename
  ` - Artista`, cartella album con identita' esatta e titolo filename esatto. L'eccezione vale
  solo per quel file e non modifica i tag audio.
- I crediti Exportify comma-separated possono usare una componente che esiste davvero nella
  libreria anche se il guest non ha una propria cartella (es. `Fred again.., Jozzy`). I nomi
  canonici protetti con virgola interna, come `Tyler, The Creator`, restano integri.
- Una traccia ripetuta nella stessa playlist puo' riutilizzare il file quando la URI Spotify
  `spotify:track:` e' identica. Una URI diversa continua a richiedere un secondo file/candidato.
- `library_gap_report` non usa piu' somiglianze fuzzy per dichiarare presente un album:
  richiede un'identita' esatta/alias o lo stesso titolo con soltanto un anno finale differente.
  In questo modo `American Football EP` non viene piu' associato per somiglianza alla cartella
  `American Football` dell'LP.
- `山下達郎 (Tatsuro Yamashita) — FOR YOU` prova la copertina front originale del 1982 da
  We Are The Mutants, poi una seconda immagine della stampa originale su un host differente.
  Le immagini curate usano un circuito distinto da Google Images e tentano HTTPS diretto
  dopo un rifiuto del proxy. Se entrambi gli host sono irraggiungibili, la cover resta in
  attesa e verra' ritentata: il codice non puo' aggirare un blocco di rete generale.
- `CACHE_VERSION=21`: il primo run ricostruisce l'indice matching; non serve cancellare cache
  manualmente.

## v0.199 — proxy piu' veloci e testo Unicode senza corruzione

- La conversione non lancia piu' `ffprobe` dopo ogni invocazione ffmpeg: il file viene
  controllato localmente verificando l'header ID3 e un frame MPEG valido. Riduce un
  processo per ciascun proxy nuovo; ffmpeg resta limitato a un thread per contenere la CPU.
- Ogni traccia effettivamente convertita mostra artista, album e titolo. Se una conversione
  dura oltre 30 secondi, il log stampa un heartbeat con il brano in corso; il timeout
  predefinito e' 300 secondi ed e' configurabile con `SPOTIFY_LOCAL_PROXY.ffmpeg_timeout_seconds`
  (consentiti 60-3600 secondi). Ctrl+C termina/reap il processo ffmpeg corrente; i proxy
  conclusi restano nel checkpoint append-only e vengono riutilizzati al rilancio.
- I proxy scrivono ID3v2.3 Unicode e disabilitano ID3v1: quest'ultimo usa campi Latin-1
  troppo corti e poteva alterare artisti/titoli giapponesi o con accenti. I metadati sono
  normalizzati NFC. La firma `tag_format` registra il nuovo formato; i proxy legacy vengono
  rigenerati soltanto quando il vecchio ID3v1 poteva troncare campi oltre 30 caratteri o
  corrompere caratteri fuori da Latin-1. Gli altri proxy già validi vengono riutilizzati.
- Terminale e log usano UTF-8 e `Tee` normalizza gli accenti in NFC, evitando testo
  decomposto o visualmente incoerente. I percorsi originali non vengono normalizzati né
  rinominati; la modifica riguarda soltanto l'output testuale e i tag dei proxy.

## v0.198 — retry cover FOR YOU anche con cache negativa preesistente

- La cache artwork passa alla versione 12: le vecchie risposte negative vengono azzerate una volta, così gli album rimasti senza cover possono attraversare la catena aggiornata con Google Images come fallback. Le verifiche positive delle cover sane e la cache separata delle immagini artista vengono conservate.
- `山下達郎 (Tatsuro Yamashita) — FOR YOU` ignora selettivamente un eventuale no-result in cache e riprova la cover front verificata della LP originale 1982; non è necessario cancellare manualmente `.missing_artwork_cache.json`.
- Il retry mirato non disattiva la cache globale e non forza una scansione illimitata: riguarda solo questo album noto; le altre ricerche continuano a rispettare batch, cooldown e limiti dei provider.

## v0.197 — consenso dei tag release per traccia e fallback Google piu' affidabili:
  - RELEASETYPE canonico prevale sugli alias MUSICBRAINZ_ALBUMTYPE per ogni traccia; gli alias
    legacy servono soltanto se il tag canonico non contiene un valore valido. Il tipo album
    viene scelto per maggioranza dei tag per traccia: un singolo valore Single isolato non
    trasforma piu' un intero album in Single. In caso di parita' resta la priorita' semantica
    collection > soundtrack > live > remix > mixtape > altri tipi > single > ep > album.
  - La fase artwork usa la stessa selezione per album e considera incoerenti i tag per traccia.
    Google Images parte da query artista+titolo esatti (anche nelle varianti bilingui), non da
    un titolo generico che potrebbe restituire una cover di un altro artista.
  - Per Tatsuro Yamashita / FOR YOU la cover front verificata dell'edizione LP 1982 viene
    scaricata prima della entry CAA del CD 1997; il download pinned puo' fare un probe anche
    durante il cooldown generale Google Images. Il file viene salvato solo dopo controlli
    HTTPS, formato, byte, dimensioni e rapporto quadrato.
  - CAPTCHA, redirect non consentiti e errori di rete attivano il cooldown Google, evitando
    richieste ripetute. Le ricerche temporaneamente fallite restano ritentabili dopo un'ora;
    non vengono cacheate come assenza definitiva per 30 giorni.

## v0.195 — recupero anni release da Exportify e cataloghi pubblici, priorità OST videoludiche

- `date_heal` costruisce una cache indicizzata degli export CSV usando `Album Name`, `Album Artist Name(s)` e `Album Release Date`. L'indice viene riutilizzato finché dimensione e data di modifica dei CSV non cambiano. Un anno Spotify viene assegnato soltanto con identità esatta artista/album e un solo anno non ambiguo; se le edizioni Exportify dello stesso album hanno anni diversi, il candidato viene rifiutato.
- Quando gli export non contengono una data, il recupero prova Apple Music/iTunes e Deezer. Accetta solo risultati con artista e titolo album esatti; risultati discordanti o più edizioni con anni differenti restano ambigui e non vengono scritti. Le risposte positive, negative, ambigue e gli errori temporanei sono memorizzati in `CACHE_DIR/release_year_catalogue_v1.json`; il limite è 120 nuovi album per run e un cursore persistente dà precedenza alle cartelle di videogiochi/OST.
- Le pubblicazioni videoludiche con anno verificato sono curate per titolo esatto e, quando disponibile, artista/catalogo: tra gli esempi inclusi ci sono le edizioni originali di *Ocarina of Time* (1998), *Majora's Mask* (2000), *Pikmin World* (2002), *Super Mario World* (1991), *Super Mario Odyssey* (2018), *Tears of the Kingdom* (2024), *Splatune* (2015), *Splatune 2* (2017), *Octotune* (2018), *Kirby and the Forgotten Land* (2024), *Furi* (2016), *DELTARUNE Chapter 5* (2026) e altre. Non si presume che l'anno di uscita del gioco sia anche l'anno dell'album: ad esempio Pikmin 3 e Super Mario Sunshine non ricevono un anno solo perché il gioco è uscito in un certo anno; un rip di gioco non viene automaticamente trattato come album ufficiale.
- Le date `Album Release Date` Spotify e le date dei cataloghi Apple/Deezer rappresentano la pubblicazione dell'edizione individuata: aggiornano soltanto `DATE` e `RELEASEDATE`, senza inventare `ORIGINALDATE`. Le override curate di prime edizioni OST e MusicBrainz Official verificato possono aggiornare anche `ORIGINALDATE`. Le stime non autorevoli vengono ricontrollate dopo 30 giorni per dare a MusicBrainz l'opportunità di recuperare la prima pubblicazione.
- Cache persistenti: `CACHE_DIR/exportify_release_dates_v1.json` (invalidata quando cambiano i CSV) e `CACHE_DIR/release_year_catalogue_v1.json` (risultati per artista/album). La prima scansione costruisce l'indice CSV; le successive non rileggono tutti i CSV se non sono cambiati.

Fonti di riferimento per le OST curate (esempi): [Ocarina of Time, catalogo PCCG-00475](https://gmronline.vgmdb.net/info.php?CatNumber=PCCG-00475), [Majora's Mask, PICA-2006](https://gmronline.vgmdb.net/info.php?CatNumber=PICA-2006), [Pikmin World, TOCT-24808](https://gmronline.vgmdb.net/info.php?CatNumber=TOCT-24808), [Super Mario World, WPCL-233~4](https://gmronline.vgmdb.net/info.php?CatNumber=WPCL-233~4), [Super Metroid: Sound in Action](https://gmronline.vgmdb.net/info.php?CatNumber=SRCL-2920), [Furi Original Soundtrack](https://furi.bandcamp.com/album/furi-original-soundtrack), [Kirby Triple Deluxe Sound Selection](https://musicbrainz.org/release/795f2ce7-97a4-4cdc-afb9-7b4d33c411fc/details), [Splatoon Splatune](https://www.kadokawa.co.jp/topics/1375/), [Octotune](https://www.kadokawa.co.jp/topics/2236/), [Animal Crossing: New Horizons Original Soundtrack](https://www.cdjapan.co.jp/product/COCX-41441), [Tears of the Kingdom Original Soundtrack](https://columbia.jp/prod-info/COCX-42298-306/) e [DELTARUNE Chapter 5](https://www.materiacollective.com/music/deltarune-chapter-5-original-game-soundtrack). Le fonti documentano date di pubblicazione degli album, non soltanto l'uscita dei videogiochi.

## v0.194 — proxy riprendibili, cache locale e matching cartella/filename

- I proxy automatici riutilizzano `.spotify_proxy_manifest.json` e il checkpoint append-only `.spotify_proxy_build_checkpoint.jsonl` nella cartella `SPOTIFY_LOCAL_PROXY.output_dir`: dopo Ctrl+C, i proxy già completi vengono ripresi senza rifare ffprobe, parsing tag o ffmpeg se sorgente, dimensione, timestamp e codifica coincidono. La cache locale `CACHE_DIR/spotify_proxy_validation_v1.json` evita anche di rivalutare i rifiuti deterministici finché file e configurazione non cambiano.
- I controlli proxy mostrano avanzamento ogni 250 tracce; ffmpeg usa un thread per contenere il carico CPU. Le ricerche album manuali usano alias e rimozione conservativa di anno/edizione per limitare il fallback alle cartelle compatibili, evitando scansioni complete quando la sola differenza è il suffisso anno.
- L’indice conserva la prova album-level cartella+filename e permette il bypass del veto ARTIST soltanto quando artista richiesto, cartella, album e titolo esatto nel filename concordano. I tag audio non vengono modificati. Cache indice v20.

## v0.193 — correzione falsi mancanti con crediti artista incoerenti

- Il matching ora applica l'override dell'identità artista già provato a livello album: almeno due tracce, tutti i filename con suffisso corrispondente all'artista della cartella e tutti i crediti `ARTIST`/`ARTISTS` uguali tra loro ma discordanti dalla cartella. In questa situazione il tag incorporato viene trattato come corrotto **solo nell'indice di matching**: i file vengono cercati sotto l'artista confermato da cartella e filename, senza riscrivere i tag audio.
- Il credito discordante viene rimosso anche dalla mappa di veto `_LIB_TRACK_ARTISTS`; questo era il passaggio mancante: l'indice trovava il file tramite nome/cartella, ma `_allowed()` lo rifiutava subito dopo per il tag `ARTIST` errato.
- Collaborazioni, featuring, crediti diversi tra tracce e file singoli restano protetti e continuano a rispettare il credito incorporato. La cache dell'indice viene ricostruita (`CACHE_VERSION=19`).

## v0.192 — rilascio canonico unico, FOR YOU prioritario e parser feat più robusto

- `RELEASETYPE` è l'unico campo usato per il tipo release. Ogni brano viene normalizzato a un singolo valore, scelto con la priorità `collection > soundtrack > live > remix > mixtape > altri tipi validi > single > ep > album`. Tutte le varianti `MUSICBRAINZ_ALBUMTYPE` vengono eliminate, incluse chiavi duplicate o vuote; una scrittura viene considerata riuscita soltanto dopo la rilettura dei tag nativi.
- `山下達郎 (Tatsuro Yamashita) — FOR YOU` è messo in testa alla coda artwork anche quando il batch circolare non lo seleziona e il titolo contiene l'anno (`FOR YOU (1982)`). Prova prima il file Front esatto collegato alla release MusicBrainz (immagine CAA 38457007105-1200), poi gli endpoint `front-1200`, `front-500` e `front`. I download reali usano il retry HTTPS diretto senza proxy. Se la rete è irraggiungibile l'album resta riprovabile, non viene registrato come assenza definitiva.
- Il parser artisti riconosce `feat`, `feat.`, `Feat..` e sequenze di punti ripetuti, `featuring` e `ft` come token completi (non il prefisso di `featured`), con separatori attaccati, virgola/trattino e parentesi tonde o quadre. Un credito come `Artist (feat. Guest)` diventa `Artist` + `Guest`; i nomi protetti con virgole interne restano integri.
- I frammenti di credito costituiti soltanto da delimitatori come `.`, `..`, `,`, `...`, `;` o `:` non vengono trasformati in artisti. I tag audio vengono ripuliti; dal database Navidrome vengono eliminate soltanto le entità di sola punteggiatura senza riferimenti da altre tabelle. Nomi simbolici reali come `!!!` restano preservati.

## v0.190 — recupero contributor dai titoli featuring

- La fase `featured_artist_title_sync` controlla ogni brano audio e riconosce `feat.`/`ft.` e `featuring` sia dentro sia fuori parentesi, oltre a `with` dentro parentesi. Le annotazioni finali comuni come `(Remix)` o `(Live)` vengono conservate anche quando seguono un credito featuring non parentetico.
- Gli ospiti sono aggiunti ai tag track-level `ARTIST` e `ARTISTS`; `ALBUMARTIST` e `ALBUMARTISTS` non vengono modificati. I contributor già presenti vengono riconosciuti tramite identità normalizzata/bilingue e non duplicati. Le liste esplicite con `&`, `and`, `;`, separatori giapponesi o più nomi personali con virgola vengono separate; nomi canonici con virgola interna come `Tyler, The Creator` restano uniti.
- Il passaggio è intenzionalmente in due scritture: prima `ARTIST`/`ARTISTS`, poi read-back dei tag, e soltanto dopo `TITLE` senza la parte featuring. Se l'artista base manca, la scrittura fallisce o l'ospite non compare nella rilettura, il titolo non viene toccato. Se la seconda scrittura fallisce, l'artista aggiunto rimane e il rilancio può completare la pulizia del titolo.
- Le parentesi `(with ...)` sono più ambigue di `feat.`: vengono riconosciute soltanto in parentesi tonde e le frasi ordinarie come `(with the Lights Out)` sono scartate, a meno che il testo corrisponda a un artista catalogato o abbia una forma credibile da nome proprio. Se nello stesso titolo coesistono un `feat.` valido e un `(with ...)` ambiguo, l'intero file viene saltato senza modificare né tag né titolo; le parentesi quadre `[with ...]` restano intatte.
- La fase è inclusa in `--all` dopo le riparazioni artista Lidarr e nella normale pipeline di manutenzione dei tag; `--sync-only` la salta. Per eseguirla da sola, anteprima con `python3 exportify_to_m3u.py --fix-feat-artists` e scrittura con `python3 exportify_to_m3u.py --fix-feat-artists --apply`. Si possono usare `--artist` e `--album` per restringere l'anteprima/intervento.

## v0.189 — normalizzazione artisti generalizzata e audit regressioni

- Le liste di tre o piu' contributor con nomi personali (es. `Wayne Strange, Tim Stoney, Eric Buchholz, Sam Ferrara`) vengono separate anche quando Navidrome conserva l'intero credito come una sola entita' artista. Il riconoscimento si basa sulla forma dei nomi e avviene prima del match con la riga aggregata. Restano protetti i nomi singoli con virgole reali (`Tyler, The Creator`, `Earth, Wind & Fire`, `Peter, Paul and Mary`); le forme ambigue a due elementi (`Surname, Givenname`) non vengono divise senza evidenza.
- `Issei Noro`/`Noro Issei`, `野呂一生` e il gloss storico convergono su `野呂一生 (Issei Noro)`. `Tatsuro Yamashita`, `山下達郎` e il gloss minuscolo storico convergono su `山下達郎 (Tatsuro Yamashita)`. Il canonicalizer Lidarr ripete la normalizzazione anche dopo la scelta autorevole MusicBrainz, evitando che il repair successivo rimuova il gloss bilingue.
- `M.O.O.N.`, `M_O_O_N` e le varianti con spazi confluiscono in `M.O.O.N`. La correzione agisce anche sul valore proveniente dal catalogo Lidarr/Release Group, non soltanto nelle fasi precedenti.
- Corretto il `NameError` di Google Images (`provider` non inizializzato) e abilitato il retry diretto senza proxy per `google.com` dopo `Connection refused`. Il test simula un rifiuto di rete e verifica che la funzione ritorni un errore temporaneo gestito invece di interrompersi.
- Il writer FLAC `GENRE` elimina tutte le chiavi semantiche equivalenti, incluse varianti malformate con spazi nel nome (`GENRE `), prima di scrivere e verificare il solo valore canonico.
- I brani proxy scartati per titolo, artista o metadati insufficienti sono classificati come rifiuti previsti, non errori operativi. I problemi reali di probe, ffmpeg, filesystem e manifest restano errori di fase.

## v0.188 — artwork con retry diretto, artisti bilingui e anni mancanti

- Quando un provider artwork restituisce `Connection refused`, lo script prova una sola volta una connessione HTTPS diretta senza proxy. Se funziona, memorizza l'host e usa il percorso diretto anche per le richieste successive. L'eccezione è limitata agli host noti di MusicBrainz, Cover Art Archive, Apple, Deezer, TheAudioDB e Wikimedia; non aggira risposte HTTP 429 o 5xx. Se anche la connessione diretta è rifiutata, l'artwork resta rinviabile.
- Riconosce i crediti con tre o più artisti separati da virgola quando i frammenti hanno forma plausibile di nomi. In particolare, `Tōru Minegishi, Asuka Ohta, Koji Kondo, Mahito Yokota` diventa quattro contributor. Restano protetti `Tyler, The Creator`, `Earth, Wind & Fire` e gli altri nomi canonici con virgole interne; una singola forma ambigua `Surname, Givenname` non viene forzata.
- Ripulisce i nomi artista letti dal catalogo anche quando terminano con una virgola, ad esempio `Hirokazu Ando,`. Una grafia latina autonoma come `Jun Ishikawa` viene associata a `石川淳 (Jun Ishikawa)` solo quando il gloss punta a una sola identità kanji; gli omonimi rimangono separati.
- La scrittura di `MUSICBRAINZ_ALBUMTYPE` verifica che dopo la normalizzazione sia presente esattamente un valore canonico, o nessun valore quando il campo viene cancellato.
- La stima locale originale da `album.nfo` o dalla cartella resta un fallback dopo le fonti release; ora è affiancata dal recupero Spotify/Apple/Deezer e dalle OST curate, documentato nel changelog v0.195.
- Ripristina `_spotify_proxy_items`, mancante in v0.187 e chiamata dal builder dei proxy album. I criteri manuali hanno precedenza e i doppioni fra `albums` e `auto_albums` vengono eliminati.

## v0.187 — liste Oxford e deduplicazione contributor

- Gestisce anche la virgola di Oxford: `Artist A, Artist B, and Artist C` diventa tre artisti, rimuovendo soltanto il connettivo grammaticale iniziale.
- Rimuove contributor ripetuti mantenendo l'ordine originale. Questo evita che crediti duplicati nella sorgente vengano propagati più volte nei tag `ARTIST`/`ARTISTS`.
- I nomi validi che iniziano con `And` vengono preservati se sono riconosciuti nel catalogo.

## v0.186 — liste artista con virgole, tag Navidrome verificati e dedupe incrementale

- La riparazione degli artisti riconosce le liste `Artista A, Artista B` e `Artista A, Artista B, Artista C`, oltre a liste miste con `feat.`, `&` e separatori giapponesi. Ricostruisce prima i nomi canonici con virgole interne: `Tyler, The Creator`, `Earth, Wind & Fire`, `Crosby, Stills, Nash & Young`, `Peter, Paul and Mary` e altre eccezioni note non vengono divise. Liste ambigue come `Surname, Givenname` restano indivise senza prove sufficienti.
- `ARTIST`/`ALBUMARTIST` rimangono i nomi di visualizzazione; `ARTISTS`/`ALBUMARTISTS` vengono scritti come valori separati quando il credito è realmente multi-artista. È il formato multi-valore preferito da Navidrome.
- `GENRE` e `MUSICBRAINZ_ALBUMTYPE` vengono scritti e riletti dai contenitori audio: FLAC, MP3, WAV, MP4/M4A e WMA. Navidrome mappa già `musicbrainz_albumtype` al campo standard `releasetype`; non serve una tag map personalizzata. `GENRE` è anch'esso un campo standard.
- Le copertine hanno due destinazioni distinte: sidecar `cover.*` nella cartella album e immagine embedded con ruolo Front Cover nei file audio. Dopo la scansione, Navidrome riceve un reprocess mirato degli album/artisti con artwork assente.
- Il dedupe waveform controlla la cache delle coppie prima di decodificare i file. Le coppie già confrontate non avviano di nuovo ffmpeg; fingerprint e risultati delle coppie sono persistenti, versionati e invalidati da size/mtime/ctime. Le decisioni di spostamento richiedono comunque correlazione finale a piena risoluzione. La prima run riscalda le nuove cache; quelle successive riutilizzano i risultati.

## v0.185 — artwork release-level e ottimizzazione CPU (prima parte)

- Il recupero artwork interroga anche le release ufficiali del release-group MusicBrainz esatto e prova i front Cover Art Archive a livello di singola release. Un CAA exact front può essere salvato per un album senza cover; la sostituzione di cover esistenti sane mantiene la verifica multi-fonte.
- Dopo l'outage già rilevato da `date_heal`, la sincronizzazione `MUSICBRAINZ_ALBUMTYPE`/`GENRE` salta le nuove richieste MusicBrainz e prosegue con cache positive, cataloghi gratuiti e fallback.
- La deduplica waveform usa correlazione FFT invece della scansione seriale di centinaia di offset. Il rate-warp viene prima provato a 1/4 della risoluzione e confermato a piena risoluzione. Fingerprint ffmpeg salvati in cache persistente (size/mtime/ctime invalidano) e LRU RAM limitata; i file audio non vengono modificati.

## Ottimizzazione CPU dedupe waveform

Da v0.186 il dedupe calcola l'identità delle coppie candidate e consulta prima `waveform_pair_results_v2.json`. Un esito già noto evita una nuova decodifica ffmpeg e una nuova FFT. Per una coppia nuova, il fingerprint PCM è memorizzato in `waveform_fingerprints_v3/` e riutilizzato finché percorso, dimensione, mtime e ctime restano invariati. Il confronto usa un filtro a bassa risoluzione e verifica a piena risoluzione solo i candidati plausibili; la cache è limitata e le decisioni sono conservative. La prima run dopo l'aggiornamento crea/riscalda queste cache e può ancora consumare CPU; le run successive dovrebbero evitare la ripetizione del lavoro già svolto. Il log riporta hit/miss, fingerprint generati e secondi spesi nella correlazione.

## 1. Avvio rapido

Esegui i comandi dalla directory che contiene `exportify_to_m3u.py`, `env.example` ed `exportify_names.json`:

```bash
sudo apt install python3-venv ffmpeg flac
cd ~/homelab/scripts
python3 -m venv .venv
.venv/bin/pip install pykakasi hangul-romanize numpy mutagen
python3 exportify_to_m3u.py --init-env
nano env
chmod 600 env
```

`--init-env` copia `env.example` in `env` e assegna permessi privati `0600`. Modifica almeno `ND_USER`, `ND_PASS` e i percorsi host. Se `env` o `.env` esiste già, il comando non lo sovrascrive. In alternativa puoi copiare manualmente `cp env.example env`.

Dopo aver configurato percorsi e credenziali, prova la pipeline normale:

```bash
python3 exportify_to_m3u.py --dry-run
```

Esamina il log e il report dei mancanti. Quando il risultato è corretto, applica le modifiche:

```bash
python3 exportify_to_m3u.py
```

La pipeline normale include già `date_heal` e `album_type_sync` + `genre_sync` (stessa fase metadata). Con `--all`, `date_heal` viene eseguito in modalità **esaustiva** con checkpoint e retry MusicBrainz; prima della ricerca della prima pubblicazione consulta anche le date di album negli export Spotify, cataloghi Apple/Deezer con identità esatta, Google Search corroborato e una lista di OST verificate; la sync album applica consenso per traccia ai tag `RELEASETYPE`, usa indizi espliciti soundtrack/OST, verifica via Google Search i Single/EP e le cartelle di videogiochi e completa i tipi/genere mancanti con cataloghi gratuiti e fallback locale `album` per il tipo release; per GENRE lascia il campo vuoto se non trova un'etichetta descrittiva affidabile. Dopo che `date_heal` ha già dichiarato un outage MusicBrainz, la sync album non attende un secondo timeout: usa cache positiva, cataloghi gratuiti e fallback. Non avviano una scan intermedia; la scan finale di `--all` rende visibili i tag standard aggiornati.

### Recupero esaustivo dei metadati MusicBrainz

Per eseguire soltanto le fasi metadata, senza la pipeline completa, usa:

```bash
python3 exportify_to_m3u.py --metadata-exhaustive
```

La stessa elaborazione è già inclusa in `--all`. `date_heal` cerca l'anno originale quando `ORIGINALDATE` manca. Se tutti i campi data sono vuoti, prova anche a valorizzare l'anno release dell'edizione tramite Exportify, cataloghi pubblici e Google Search corroborato, senza confonderlo con l'anno originale. La sync album sceglie il tipo per maggioranza dei valori track-level, preferisce `RELEASETYPE` agli alias legacy `MUSICBRAINZ_ALBUMTYPE` e, in scrittura, mantiene soltanto `RELEASETYPE`; se manca una classificazione, cerca i tipi primary/secondary di un release-group MusicBrainz esatto, poi il consenso Deezer + TheAudioDB e infine Google Search con riscontro autorevole o indipendente. Se non c'è una fonte affidabile, indizi espliciti di titolo/cartella/genere vengono usati per `collection`, `soundtrack`, `live`, `remix`, `mixtape` o `ep`; `single` non viene dedotto dal solo nome. I tipi esistenti vengono scelti per maggioranza track-level e i Single/EP sospetti o le cartelle di videogiochi sono verificati da Google Search; in assenza di prove assegna `album`. `GENRE` viene recuperato prima dai tag delle altre tracce dello stesso album, poi da MusicBrainz/iTunes/Deezer/TheAudioDB o da un consenso locale tra album dello stesso artista; non scrive mai `Other`: se non trova un genere descrittivo, lascia il campo vuoto e rimuove i placeholder. I no-match, gli errori transitori e le ambiguità restano distinti e cacheati in modo separato. La modalità standalone avvia inoltre una scan Navidrome incrementale; in `--all` viene usata la scan finale della pipeline.

Non si applicano i budget offline di 100/200 album: in caso di `429`, `503`, timeout, DNS o connessione TCP non disponibile, il client attende il `Retry-After` quando presente e usa backoff progressivo (15, 30, 60, 120, 240, poi 300 secondi). Le richieste restano seriali e rispettano il limiter condiviso di almeno 1,2 secondi tra richieste, più prudente del limite ufficiale di una chiamata al secondo.

Durante l'attesa `date_heal` mostra l'album in corso e un aggiornamento ogni 60 secondi. Dopo 15 minuti consecutivi senza una risposta valida, salva cache e cursore. Con `--metadata-exhaustive` standalone termina con codice `75` quando le date vanno in pausa; con `--all` mette in pausa soltanto `date_heal` e continua le altre fasi. `album_type_sync` + `genre_sync` proseguono comunque: completano i tag mancanti usando dati locali, cataloghi gratuiti e fallback `album` per il solo tipo release; i placeholder GENRE vengono rimossi senza inventare un genere. `Ctrl-C` salva immediatamente il checkpoint; i salvataggi periodici avvengono ogni 10 album. In `--dry-run` non vengono scritti cache e cursori: se il processo si interrompe, l'album in corso può essere ripetuto. Per aumentare la finestra, usa `--metadata-max-outage-minutes 30`; per non mettere mai in pausa, usa `--metadata-max-outage-minutes 0`.

#### Fallback MusicBrainz

Quando l'endpoint principale `musicbrainz.org` restituisce un errore di rete o HTTP 500/502/503/504, v0.158 prova anche l'endpoint ufficiale `https://beta.musicbrainz.org/ws/2/`. Se il fallback funziona, lo usa temporaneamente per 10 minuti e poi ritesta il primario. HTTP 429 e risposte 4xx valide non vengono aggirate. Il rate limiter è condiviso tra gli host, quindi il failover non aumenta la frequenza delle richieste.

`beta.musicbrainz.org` è il server ufficiale beta: la documentazione MusicBrainz dice che condivide il database con il server principale, ma esegue una versione del codice in fase di test. MusicBrainz documenta inoltre che i `503` possono essere dovuti al rate limit per User-Agent/IP o al carico globale: il failover aiuta soltanto quando il problema è specifico dell'istanza/percorso, non aggira un blocco dell'IP né un problema generale di rete. Può quindi aiutare se l'istanza di produzione o il suo search cluster sono indisponibili, ma non è una garanzia contro problemi di rete comuni a entrambe le istanze. Il log indica ogni passaggio con `[MusicBrainz][fallback]`. Puoi configurare uno o più endpoint API con `MB_FALLBACK_BASES` (separati da virgola o punto e virgola) nel file `env`; se la variabile è assente o vuota, viene usato automaticamente il beta quando `MB_BASE` è il MusicBrainz pubblico standard. Imposta `MB_FALLBACK_BASES=none` per disattivare il fallback automatico. Se `MB_BASE` punta a un server personalizzato, il fallback predefinito non viene aggiunto automaticamente.

Verifica i due endpoint dal tuo host:

```bash
for host in musicbrainz.org beta.musicbrainz.org; do
  curl -sS --connect-timeout 10 --max-time 25 \
    -o /dev/null -w "$host HTTP %{http_code} remote=%{remote_ip}\n" \
    "https://$host/ws/2/release/?query=release%3A%22Kid%20A%22&fmt=json&limit=1"
done
```

Per distinguere un problema del provider da un blocco dell'IP/operatore, ripeti lo stesso test da un hotspot mobile. Se funziona soltanto da un'altra rete, prova temporaneamente un VPN/egress alternativo oppure contatta il tuo ISP/MetaBrainz; non fissare l'IP del server nel file `hosts`, perché può cambiare e non risolve un rifiuto TCP.

Una risposta valida senza un release-group esatto o senza una release `Official` resta irrisolta: il fallback non inventa anni o tipi. Le cache positive verificate vengono riutilizzate; quelle negative/ambigue precedenti vengono ricontrollate una volta nella run.

Per vedere soltanto le modifiche previste, aggiungi `--dry-run`. Questa variante effettua comunque le richieste MusicBrainz ma non scrive i tag; per applicare davvero i risultati, esegui il comando senza `--dry-run`.

### Matching più preciso e report `mancanti.txt`

Da v0.203 i titoli che non hanno una traduzione testuale comune possono essere recuperati senza
modificare `TITLE`/`ARTIST` nei file: prima viene usato un eventuale alias persistente, poi un ISRC
univoco se l'export e i tag locali lo contengono, infine posizione e durata. Se due o piu' file
locali restano candidati e `Track Preview URL` e' presente, un confronto waveform temporaneo
puo' individuare l'estratto corretto; Spotify oggi fornisce spesso questo campo vuoto, quindi e'
solo un ulteriore segnale opzionale. Per un album il cui
nome Spotify e quello della cartella locale sono entrambi diversi, servono almeno tre tracce con
un fingerprint di durata coerente e una sola cartella candidata nettamente migliore. Se Spotify
esporta soltanto due brani di quell'album, o le durate sono ambigue, usa `TRACK_ALIASES` manuale
oppure `NAME_TRANSLATIONS` / `NAME_FIXES`: non viene indovinato un match da una sola somiglianza.

Da v0.159 l'indice della libreria usa sia i nomi di file/cartelle sia i tag audio `TITLE`, `ARTIST`/`ARTISTS` e `ALBUM`. Questo recupera brani già presenti ma salvati con filename non standard o numerici. La cache viene invalidata anche quando cambiano size, mtime o ctime dei file/tag; non serve cancellarla manualmente.

Un `ARTIST` esplicito nei tag è anche un vincolo d'identità rigido: il fatto che un file sia finito nella cartella `Kendrick Lamar` o `Freddie Gibbs` non basta per attribuirlo a quell'artista. Da v0.167, se il credito `ARTIST`/`ARTISTS` è presente ma non può essere normalizzato, il file non eredita silenziosamente l'artista della cartella; inoltre il fallback fuzzy sull'artista non può superare un credito esplicito discordante. Così un file di Bowling for Soup non può soddisfare la traccia `1985` di Freddie Gibbs, né `Beyond These Walls` di Miracle of Sound può soddisfare `These Walls` di Kendrick Lamar. Il matching per contenimento è limitato a suffissi di versione riconosciuti (`Live`, `Remaster`, `Extended` e simili); parole aggiuntive che cambiano il titolo non sono più considerate equivalenti.

Da v0.160 il matching dei titoli conserva **tutte** le forme bilingui: scrittura originale, gloss inglese tra parentesi/quadre/graffe, `NAME_TRANSLATIONS`, `NAME_FIXES`, traduzione automatica disponibile e lettura fonetica offline. Una traduzione semantica non sostituisce più la romanizzazione. Per esempio `このスピードの先へ (Beyond this speed)` viene cercato anche tramite `kono supiido no saki e`, mentre `青い、濃い、橙色の日` viene cercato anche come `aoi koi daidaiiro no hi`.

Da v0.161 la stessa espansione bilingue viene applicata **anche agli artisti e agli album, sia nella query Spotify sia nell'indice locale**. Il matcher considera scrittura giapponese, nome inglese/latino da `NAME_TRANSLATIONS` o traduzione automatica, lettura fonetica e alias inversi. Per le identità artista a due parole gestisce anche ordine giapponese/occidentale e varianti comuni delle vocali lunghe: per esempio `福居良`, `Fukui Ryou` e `Ryo Fukui` possono indicare la stessa identità.

Da v0.162 l'espansione artista usa inoltre le grafie bilingui già confermate nel catalogo artisti Navidrome come fonte d'identità stabile. Così un tag temporaneamente tradotto male come `福居良 (Fu Juliang)` viene comunque collegato alla grafia catalogata `福居良 (Fukui Ryou)` e alla query Spotify `Ryo Fukui`, senza dipendere da una nuova richiesta di traduzione. La stessa mappa è usata per cartelle, tag incorporati e query; quando il catalogo cambia, la firma invalida la cache.

Da v0.184 la riparazione dei crediti multi-artista riconosce i separatori Unicode/full-width giapponesi: `、`, `＆`, `；`, le collaborazioni `&`, `and`, `feat.`, `with`, `x`/`×` e `+`. Da v0.186 riconosce anche liste separate da virgola, ad esempio `Artist A, Artist B` e `Artist A, Artist B, Artist C`, ma soltanto quando le identità dei componenti sono confermate dal catalogo o dal contesto della cartella. Prima ricostruisce i nomi canonici con virgole interne: `Tyler, The Creator`, `Earth, Wind & Fire`, `Crosby, Stills, Nash & Young`, `Peter, Paul and Mary` e altre eccezioni note non vengono divise. Un'entità concatenata già presente nel DB Navidrome non impedisce più la divisione quando i contributor sono riconosciuti singolarmente. Il punto mediano giapponese `・` viene diviso soltanto quando entrambi i lati sono presenti nel catalogo, perché può essere parte di un nome. `Joey Valence & Brae` resta un artista singolo. Virgole e delimitatori finali vengono ripuliti senza creare campi `ARTISTS`/`ALBUMARTISTS` artificiali. Un cognome/nome ambiguo come `Surname, Givenname` resta indiviso quando mancano prove sufficienti.

Per applicare soltanto questa correzione, usa la nuova utility dedicata:

```bash
python3 exportify_to_m3u.py --split-known-artist-tags
python3 exportify_to_m3u.py --split-known-artist-tags --apply
```

La prima esecuzione è una preview; la seconda modifica soltanto `ARTIST`, `ARTISTS`, `ALBUMARTIST` e `ALBUMARTISTS`, poi avvia una scan FULL di Navidrome se sono state effettivamente apportate modifiche. `--no-scan` salta la scan. La riparazione più ampia `--repair-album-groups` continua a includere questa fase insieme alle altre riparazioni album. In entrambi i casi vengono mantenuti separati i crediti delle singole tracce (`ARTIST`/`ARTISTS`) da quelli album-level (`ALBUMARTIST`/`ALBUMARTISTS`).

Per gli album, il confronto usa le stesse chiavi bilingui/fonetiche del matching titoli. I titoli in solo katakana hanno una romanizzazione locale di riserva, anche senza rete o `pykakasi`: per esempio `シーナリィ` produce `shiinarii` e può essere confrontato foneticamente con `SCENERY (1976)` dopo aver ignorato l'anno. Per i kanji che non hanno una lettura fonetica univoca serve invece una traduzione configurata, una cache/provider o un gloss già presente nei tag; lo script non inventa traduzioni semantiche. Il punteggio album resta secondario: per trovare il brano servono comunque artista e titolo compatibili.

### Navidrome divide album identici in base a RELEASEDATE (v0.170)

Nel log del 4 dicembre 2026 la diagnostica DB ha trovato questi gruppi duplicati, pur avendo gia' lo stesso `ALBUM` e `ALBUMARTIST` su tutte le tracce:

| Album | Gruppo senza RELEASEDATE nel DB | Gruppo con RELEASEDATE nel DB |
|---|---:|---:|
| Mario Kart 8 — Kenta Nagata | 62 tracce | 74 tracce, 2014 |
| The Legend of Zelda: Breath of the Wild — Nintendo | 211 tracce | 35 tracce, 2018 |
| Wii System Soundtrack — Nintendo | 17 tracce | 9 tracce, 2006 |
| Kirby Super Star — Nintendo | 66 tracce | 39 tracce, 1996 |

La causa del mancato fix precedente era nel nostro `probe()`: ffprobe collassa ID3 `TDRC` (data di registrazione) e `TDRL` (data di pubblicazione) nel generico `date`. La versione precedente trattava erroneamente ogni `date` come `RELEASEDATE`; quindi la riparazione pensava che il valore fosse gia' presente, riscriveva soltanto altri tag album-level e memorizzava il gruppo come gia' tentato. In v0.170 Mutagen legge i frame MP3 separatamente: `TDRC` resta `DATE`, `TDRL` e' `RELEASEDATE`, mentre il vecchio frame `TYER` viene trattato come `YEAR`. Su M4A/MP4 la data di rilascio viene letta dall'atomo `©day`. La cache probe v7 e la firma riparazione gruppi v5 obbligano a rileggere i tag e riprovare anche i gruppi precedentemente segnati come completati.

La riparazione `--repair-album-groups --apply` propaga il valore `RELEASEDATE` del gruppo a tutti i file che lo hanno vuoto, scrivendo `TDRL` negli MP3 e preservando `TDRC`/`DATE`. Non modifica `ARTIST`/`ARTISTS`. Esegui prima la preview e poi l'applicazione:

```bash
python3 exportify_to_m3u.py --repair-album-groups
python3 exportify_to_m3u.py --repair-album-groups --apply
```

La modalità standalone esegue poi una full scan Navidrome. Non serve cambiare `ALBUM` o `ALBUMARTIST` per quei tre gruppi: il log li mostra gia' coerenti. I crediti `ARTIST` possono legittimamente essere diversi perche' i brani hanno compositori diversi.

**Tears of the Kingdom e' diverso:** nella diagnostica del log non compare tra i gruppi con ID album duplicati, quindi questo log non dimostra uno split in Navidrome. Le fasi artwork/date-heal invece consideravano erroneamente il percorso `the-legend-of-zelda-tears-of-the-kingdom-ost_202412` discordante dal tag `The Legend of Zelda: Tears of the Kingdom Original Soundtrack`. V0.170 riconosce le forme di cartella OST/DLC, i suffissi anno e le annotazioni tipo `[FLAC]` senza sostituire il titolo leggibile presente in `ALBUM`.

Navidrome ha anche una propria impostazione di raggruppamento: prima della 0.65.0 il PID Album predefinito includeva `releasedate`, e differenze tra file possono quindi creare album separati. La 0.65.0 ha rimosso `releasedate` dal nuovo default, ma le librerie esistenti conservano il vecchio override finche' non viene azzerato. Per usare il nuovo default vai in **Settings → Libraries → [libreria] → Persistent IDs → Album grouping → Use global setting**; rimuovi anche un eventuale `PID.Album` obsoleto dal file di configurazione. Il cambio richiede una full scan. Fai prima un backup del DB: quando diversi vecchi album vengono uniti, un solo gruppo conserva la valutazione/preferenza album precedente. Vedi la [documentazione ufficiale sui Persistent IDs](https://navidrome.org/docs/usage/configuration/persistent-ids/) e le [note di rilascio 0.65.0](https://www.navidrome.org/blog/2026/11/29/navidrome-v0-65-0/).

Da v0.168 `album_unify` corregge anche il caso ristretto di un singolo file audio dentro una cartella artista sbagliata: se il titolo `ALBUM` coincide con la cartella release, `ARTIST`/`ARTISTS` è esplicito ma estraneo alla cartella e `ALBUMARTIST(S)` punta soltanto al nome della cartella, i campi album-artist vengono sostituiti col credito della traccia. Non modifica `ARTIST`/`ARTISTS`, non tocca album multi-traccia e non sovrascrive un albumartist esplicito diverso. Questo corregge il caso del file `CAN’T STOP NOW` sotto Joey Valence & Brae con credito traccia `Warface, Mish`.
Per applicare soltanto la normalizzazione di questi tag, prima controlla le modifiche con `python3 exportify_to_m3u.py --unify-only --dry-run`; quando il report è corretto, esegui `python3 exportify_to_m3u.py --unify-only`. Questa modalità esegue `album_unify`, la riconciliazione compilation e la scan Navidrome finale, senza l'intera pipeline `--all`.

La fase `artist_names` riconosce un album la cui cartella e i cui filename concordano sullo stesso artista (almeno due tracce, tutte con suffisso ` - <artista-cartella>`). Questa prova può correggere `ALBUMARTIST`, ma **non riscrive più `ARTIST`/`ARTISTS` delle singole canzoni**: anche se più file hanno un credito discordante uguale, può trattarsi di tracce di ospiti, collaboratori o di file messi nella cartella sbagliata. Per esempio, un brano di Warface, Mish dentro `Joey Valence & Brae/CAN'T STOP NOW` non diventa un brano di Joey Valence & Brae per via del nome cartella o del suffisso del filename. Inoltre, la riparazione successiva basata sul catalogo Lidarr non può sovrascrivere l'identità di cartella con un match basato soltanto sul titolo: serve anche coerenza artista oppure un Release Group MBID maggioritario.

Da v0.166 il matcher usa il credito `ARTIST` della traccia come autorità; `ARTISTS` è un fallback solo se `ARTIST` è vuoto/generico, e `ALBUMARTIST` è usato solo se mancano entrambi. Il nome della cartella non viene aggiunto a un credito traccia già presente. Questo impedisce che una traccia con `ARTIST=Warface, Mish` venga candidata per una riga di Joey Valence & Brae solo perché il file è finito nella cartella JVB. La cache indice passa a v16 e si ricostruisce automaticamente: non serve cancellarla a mano. La romanizzazione completa di kanji/Hangul richiede i pacchetti installati nella virtualenv indicati nella sezione installazione; la riserva senza dipendenze copre il kana giapponese.

`mancanti.txt` continua quindi a indicare i brani per cui non è stato trovato un file con titolo e artista compatibili. Una traccia omonima di un artista diverso resta correttamente mancante. Per ispezionare un caso specifico, usa:

```bash
python3 exportify_to_m3u.py --explain 'ARTISTA|||ALBUM|||TITOLO'
```

La diagnostica mostra anche i candidati esclusi perché il tag `ARTIST` del file non coincide con l'artista richiesto.

### Titoli con numero e artista incorporati

Alcuni file hanno un tag `TITLE` nel formato `01 - Song Title - Song Artist`. La fase `--repair-track-titles` aggiorna realmente entrambi i campi: sposta il numero in `TRACKNUMBER`, mantiene soltanto `Song Title` in `TITLE` e rilegge i due tag dal file scritto prima di confermare la modifica e riempie `ARTIST` soltanto se è vuoto/generico. Prima di intervenire verifica che l'artista finale coincida con `ARTIST`, `ALBUMARTIST` o la cartella artista: non divide un titolo normale che contiene trattini e non sovrascrive i featuring già presenti. L'anteprima è il comportamento predefinito; per scrivere usa:

```bash
python3 exportify_to_m3u.py --repair-track-titles
python3 exportify_to_m3u.py --repair-track-titles --apply
```

La fase è inclusa anche in `--all`, prima della creazione dell'indice playlist, così i titoli ripuliti sono già disponibili al matching. Eseguita da sola con `--repair-track-titles`, è una modalità solo-manutenzione e non avvia implicitamente la sincronizzazione delle playlist.

### Statistiche finali

Al termine di ogni esecuzione, subito sotto il riepilogo dei tempi, lo script stampa i generi descrittivi presenti e i conteggi di artisti, album, playlist M3U e brani unici. Aggiunge anche il numero di file audio indicizzati. I valori `Other`, `Miscellaneous` e gli altri placeholder non entrano nella lista dei generi.

### Tag canonico `RELEASETYPE`

Da v0.192 lo script scrive **solo `RELEASETYPE`**, con un unico valore testuale per album e per traccia. Legge anche gli eventuali valori storici di `MUSICBRAINZ_ALBUMTYPE` (incluse le grafie senza underscore e le varianti native dei formati audio) esclusivamente come sorgente di migrazione; dopo aver scelto il valore, elimina completamente tutti i campi legacy, anche se vuoti o duplicati. Non devono coesistere `RELEASETYPE` e `MUSICBRAINZ_ALBUMTYPE`: la presenza di entrambi può generare valori discordanti nell'indicizzazione.

La priorità applicata è `collection` (Compilation) > `soundtrack` > `live` > `remix` > `mixtape` > altri tipi validi > `single` > `ep` > `album`. Per esempio, se le tracce dello stesso album contengono `album`, `live` e `soundtrack`, tutte vengono normalizzate a un solo `RELEASETYPE=soundtrack`. Se nessuna traccia ha un tipo valido, vengono consultati MusicBrainz e i cataloghi gratuiti; in assenza di una fonte affidabile si usano indizi espliciti del titolo/cartella o il valore neutro `album`.

La scrittura nativa e la rilettura di verifica sono supportate per FLAC, MP3, AAC/ADTS (ID3v2), WAV, MP4/M4A, WMA, OGG/OGA, OPUS e AIFF. Se la UI Navidrome non mostra il valore, esegui una scansione dopo la scrittura e controlla i tag grezzi nel file: la verifica deve mostrare un solo `RELEASETYPE` e nessun `MUSICBRAINZ_ALBUMTYPE` o alias equivalente.

### Tag `GENRE`

Da v0.183 la stessa fase completa anche `GENRE` per ogni traccia che ne è priva. Prima usa i generi validi già presenti sulle altre tracce dello stesso album e copia il genere dominante solo sui file vuoti; non sovrascrive i generi specifici delle singole tracce. Se l'album è completamente privo di generi, prova nell'ordine MusicBrainz, Apple/iTunes, Deezer e TheAudioDB. Se i cataloghi non rispondono o non forniscono una corrispondenza affidabile, può usare un genere dominante presente su almeno due altri album dello stesso artista, ma soltanto con consenso almeno del 70%. Da v0.202 i placeholder `Other`, `Misc`, `Miscellaneous`, `Unknown`, `Various`, `General`, `Unspecified`, `Uncategorized`, `Unclassified` e sinonimi vengono eliminati. La pulizia vale anche se il valore generico accompagna un genere valido: `Other; Rock` diventa `Rock`. I generi specifici di traccia vengono conservati; se non esiste una fonte descrittiva affidabile, il tag viene cancellato invece di scrivere `Other`. La cache ffprobe v8 include `GENRE`.

Da v0.207 ogni valore già presente viene anche normalizzato in un vocabolario canonico inglese: grafie e maiuscole ridondanti vengono unificate, i nomi tradotti riconosciuti vengono resi in inglese e le combinazioni che sono elenchi di generi vengono divise in tag separati. Esempi: `Alternative & Indie` → `Alternative; Indie`, `Drum And Bass` → `Drum & Bass`, `Jazz & Nu-Jazz` → `Jazz; Nu-Jazz`, `Films/Games` → `Film Soundtrack; Videogame Soundtrack`. Ogni parola inizia con una maiuscola; acronimi come `EDM`, `IDM`, `EBM`, `R&B` e `UK` mantengono la forma standard. La fase `genre_sync` in `--all` riscrive anche i tag già valorizzati. Per correggere solo i GENRE esistenti senza chiamare cataloghi o modificare altri tag, usa `--normalize-genres` (anteprima) e `--normalize-genres --apply` per scrivere.

I cataloghi di fallback non richiedono credenziali Spotify né API a pagamento. I risultati positivi e i no-match completi vengono cacheati; un errore temporaneo non viene mai memorizzato come no-match. I valori corrotti come `a` o `e` vengono rimossi. Da v0.168 i tag OGG/OGA/OPUS vengono aggiornati direttamente via Mutagen, senza ricodificare l'audio. La scrittura è gestita per FLAC, MP3, M4A/MP4, OGG e OPUS e controlla anche frame/atom/commenti grezzi per intercettare alias plurali o duplicati non visibili a ffprobe.

## 2. Cosa fa la pipeline

```text
Spotify
  └─ Exportify: ZIP con CSV per utente
       └─ estrazione e normalizzazione CSV
            └─ matching con i file audio locali
                 └─ playlist M3U + report .missing.txt
                      └─ scan Navidrome

Manutenzione opzionale/integrata:
  tag e date · album artist · duplicati · artwork · Lidarr · proxy Spotify
```

Senza opzioni viene eseguita la normale pipeline playlist e manutenzione tag prevista dalla modalità predefinita. `--all` seleziona tutte le fasi disponibili, inclusi Lidarr, artwork, dedupe, diagnosi/riparazione album e proxy Spotify. `--sync-only` è la modalità quotidiana leggera: fetch, playlist, proprietari e preferiti; salta la manutenzione massiva di tag e file.

| Obiettivo | Comando | Effetto |
|---|---|---|
| Aggiornamento completo in anteprima | `python3 exportify_to_m3u.py --all --dry-run` | Mostra le modifiche previste senza applicare le scritture operative. |
| Aggiornamento completo | `python3 exportify_to_m3u.py --all --apply` | Applica le fasi selezionate, metadata MusicBrainz esaustivi inclusi, e la sync Lidarr. |
| Solo playlist quotidiane | `python3 exportify_to_m3u.py --sync-only` | Scarica gli export disponibili e aggiorna le M3U senza manutenzione massiva. |
| Solo artwork, anteprima | `python3 exportify_to_m3u.py --artwork-only --dry-run` | Mostra gli alias Navidrome e le copertine da incorporare/scaricare senza scrivere. |
| Solo artwork, applicazione | `python3 exportify_to_m3u.py --artwork-only --apply` | Normalizza sidecar, incorpora le Front Cover mancanti e aggiorna Navidrome. |
| Solo conversione playlist | `python3 exportify_to_m3u.py --playlists` | Forza la fase playlist quando si combinano altre fasi. |
| Solo Lidarr, anteprima | `python3 exportify_to_m3u.py --lidarr-sync` | Risolve album mancanti e saved albums, senza scrivere su Lidarr. |
| Applicare la sync Lidarr | `python3 exportify_to_m3u.py --lidarr-sync --apply` | Aggiunge/monitora gli album risolti e salva il report degli irrisolti. |
| Ricostruire l'indice file | `python3 exportify_to_m3u.py --rebuild-cache` | Ignora l'indice filesystem memorizzato e lo ricrea. |
| Forzare la riscrittura M3U | `python3 exportify_to_m3u.py --force` | Riscrive le playlist selezionate anche se il CSV non è cambiato. |
| Saltare la scansione finale | aggiungi `--no-scan` | Non invia lo scan FULL a Navidrome a fine run. |

Le opzioni si possono combinare. Per esempio:

```bash
python3 exportify_to_m3u.py --users chic --only liked --fetch --no-scan
```

`--users` limita le fasi per-utente; la manutenzione della libreria condivisa resta condivisa. `--only` importa soltanto le playlist indicate (nomi separati da virgola), mentre `--skip` le esclude.

## 3. Installazione su Debian

Su Debian 12/13 usa una virtualenv: `pip install --user` è bloccato dall'ambiente Python gestito dal sistema (PEP 668).

```bash
sudo apt install python3-venv ffmpeg flac
cd ~/homelab/scripts
python3 -m venv .venv
.venv/bin/pip install pykakasi hangul-romanize numpy mutagen
```

Servono `ffmpeg`, `ffprobe` e `metaflac`. Le librerie Python sono facoltative per le funzioni che le usano: `pykakasi` per la lettura giapponese, `hangul-romanize` per Hangul, `numpy` per i confronti waveform e `mutagen` per la lettura/scrittura di alcuni metadati e l'embedding artwork. FLAC, MP3 e M4A hanno fallback nativi per l'embedding delle copertine. Per Ogg/Opus/WAV è necessario Mutagen.

Per il fetch automatico da Exportify installa anche Playwright e Chromium:

```bash
.venv/bin/pip install playwright
.venv/bin/playwright install chromium
```

Se `.venv` esiste accanto allo script viene usata automaticamente, anche da cron. `EXPORTIFY_NO_VENV=1` disabilita questo comportamento.

## 4. Exportify: login, download e utenti

Il login è da eseguire una volta per ogni utente Navidrome:

```bash
python3 exportify_to_m3u.py --fetch-login chic
```

Si apre un browser visibile per autorizzare Spotify/Exportify. In alternativa puoi importare cookie esportati dal browser:

```bash
python3 exportify_to_m3u.py --fetch-login chic --fetch-cookies chic_cookies.json
```

I cookie sono credenziali temporanee: importa il file e poi cancellalo. Non committare sessioni, cookie o file `env`.

Comandi utili:

```bash
python3 exportify_to_m3u.py --fetch-status  # stato login di tutti gli utenti Navidrome
python3 exportify_to_m3u.py --fetch-check   # verifica headless delle sessioni salvate
python3 exportify_to_m3u.py --fetch-list    # sessioni e ZIP disponibili
python3 exportify_to_m3u.py --fetch-only    # scarica gli ZIP ed esce
python3 exportify_to_m3u.py --fetch         # scarica prima di elaborare
```

Per associare uno ZIP a un utente, il nome dovrebbe iniziare con il nome Navidrome seguito da un separatore, ad esempio `chic_spotify_playlists.zip`. In assenza di un nome riconoscibile, `SPOTIFY_USERS` in `exportify_names.json` può collegare l'identità Spotify (colonna `Added By`) all'utente Navidrome.

Le descrizioni playlist Spotify disponibili vengono copiate nel campo commento di Navidrome, con in fondo l'attribuzione al file `.m3u` e al repository GitHub. Spotify può però restituire `null` per le descrizioni non esposte dall'API: in quel caso lo script mantiene il commento già presente in Navidrome, invece di cancellarlo.

## 5. Lidarr: criteri e comportamento

`--lidarr-sync` raccoglie tutti gli album distinti presenti nelle playlist attive (anche quando i brani sono già trovati nella libreria), gli album salvati da Spotify (`saved_albums.csv`) e gli album originali Spotify dei brani trovati sotto un'edizione locale diversa. La risoluzione prova prima l'URI Spotify dell'Album Artist, poi il collegamento dell'album Spotify e infine le ricerche MusicBrainz per nome/crediti e il catalogo locale Lidarr. Per selezionare un album richiede comunque un titolo compatibile e un credito artista verificabile; quando servono più edizioni considera anche la data di prima pubblicazione. Le compilation/Various Artists, gli artisti ambigui e i risultati non dimostrabili restano nel report: non vengono aggiunti alla cieca.

La ricerca riconosce anche varianti esplicite in coda al titolo, ad esempio `Original Soundtrack`, `Official Special Edition Soundtrack`, `The Definitive Soundtrack` e `OST`. Queste varianti ampliano le query, ma **non** eliminano i controlli finali su artista, release-group e data: non sono un via libera al fuzzy matching. Se l'`Album Artist` Spotify non è risolvibile (caso comune quando contiene il publisher anziché il compositore), il secondo tentativo può usare gli artisti delle tracce mancanti; il fallback è accettato solo se il release-group MusicBrainz riporta proprio quell'artista e il titolo resta esatto.

Con `--apply` la sync:

- aggiunge gli artisti e gli album risolti che non sono già nel catalogo;
- abilita il monitoraggio degli album richiesti che erano presenti ma non monitorati;
- può accodare `AlbumSearch` per gli album richiesti e incompleti, rispettando `LIDARR_SYNC_RESEARCH_DAYS`;
- preserva il monitoraggio già attivo sugli altri album. L'assenza da Spotify o dalle playlist **non** è un comando per disattivare un monitoraggio impostato manualmente in Lidarr.

Per includere mixtape, soundtrack, live, compilation, EP e altre tipologie nel catalogo, controlla il **Metadata Profile** in Lidarr. Il profilo predefinito può escludere alcuni tipi di release-group. Puoi impostare `LIDARR_METADATA_PROFILE_NAME` (preferito) oppure `LIDARR_METADATA_PROFILE_ID` nel file `env`; il profilo deve esistere già in Lidarr. La libreria host vista dal processo e il root visto dal container devono coincidere (`LIDARR_MUSIC_ROOT` / `E2M_LIBRARY_ROOT` e `LIDARR_CONTAINER_ROOT`).

La sync usa il database SQLite host-side di Lidarr in sola lettura per evitare gli endpoint globali lenti. Configura `LIDARR_DB_PATH` se il database non si trova nel path predefinito sotto `E2M_CONFIG_ROOT`. Se il database non è leggibile, le aggiunte vengono sospese invece di procedere con identità non verificate.

Gli album irrisolti da Lidarr e quelli deduplicati su uno stesso MBID vengono salvati nel report giornaliero. La fase `star_liked` aggiunge una sezione separata con ogni album salvato su Spotify che non ha un match per titolo nel catalogo Navidrome locale. Dopo una run controlla `logs/e2m_mancanti_<GG-MM-AAAA>.txt` e le righe `[SKIP]`, `[warn]` e `[ERRORE]` del log.

## 6. Artwork: recupero e confronto delle copertine

### Perché una copertina può apparire in Jellyfin ma non in Kid3/Navidrome

Jellyfin può visualizzare immagini esterne della cartella o immagini conservate nella propria cache/metadata; Kid3 mostra invece le immagini effettivamente incorporate nel file audio. Navidrome usa una propria catena: per gli album cerca per default `cover.*`, `folder.*`, `front.*`, poi le immagini embedded e infine i servizi esterni. Perciò un `poster.jpg` o un'immagine presente soltanto nel metadata store di Jellyfin può apparire in Jellyfin senza essere visibile a Kid3 o Navidrome. Riferimenti: [Navidrome artwork resolution](https://navidrome.org/docs/usage/artwork/) e [Jellyfin metadata images](https://jellyfin.org/docs/general/server/media/_metadata-images/).

**Da v0.182** lo script normalizza le immagini album locali con nomi non standard (per esempio `poster.jpg` o `artwork.jpg`) creando in modo atomico una copia `cover.<estensione>` nella cartella album; non cancella la sorgente. Non usa `artist.jpg`, `fanart`, retrocopertine, booklet o immagini disco come cover dell'album. Se l'immagine esiste soltanto nella cache interna di Jellyfin e non è presente né nella cartella musicale né nei file audio, lo script non può leggerla dalla sola libreria: in quel caso serve recuperarla da una fonte accessibile o esportarla nella cartella dell'album.

L'embedding in Kid3 è distinto dalla cover della cartella. Da v0.182 viene considerata valida soltanto una **Front Cover** (picture type 3); se manca, viene aggiunta mantenendo gli altri picture block. In v0.182 il controllo di verifica applicava però anche alla nuova immagine la soglia 32 KiB usata per decidere se una cover preesistente fosse sana: alcune immagini valide venivano scritte e poi segnalate come errori. Da v0.183 la verifica confronta l'hash dell'immagine esatta appena salvata e non la sua dimensione minima. Le copertine più piccole vengono quindi riconosciute correttamente dopo il salvataggio. L'estrazione non ricade su ffmpeg quando Mutagen ha identificato soltanto immagini non-front, evitando di promuovere per errore una retrocopertina. Vale per FLAC/OggFLAC, MP3/WAV, MP4 e Ogg/Opus dove supportati da Mutagen.

La selezione delle tracce avviene per gruppo album: un insieme di file con lo stesso tag `ALBUM` può essere accettato anche se il nome cartella contiene anno, codice catalogo o un titolo alternativo, e un `ALBUMARTIST` differente dal nome della cartella non lo esclude da solo. Se nella stessa directory compaiono più valori `ALBUM`, viene conservato soltanto il gruppo che corrisponde in modo univoco al titolo della cartella; i casi ambigui restano esclusi per evitare di scrivere la copertina sull'album sbagliato.

Per verificare/riparare soltanto le copertine, senza l'intera pipeline playlist, dedupe o Lidarr:

```bash
python3 exportify_to_m3u.py --artwork-only --dry-run
python3 exportify_to_m3u.py --artwork-only --apply
```

Senza `--apply`, `--artwork-only` è una preview: non cambia file audio o immagini della libreria (può comunque aggiornare la cache tecnica di probe). Con `--apply` crea gli alias `cover.*`, incorpora la Front Cover mancante e poi esegue uno scan Navidrome e rimette in coda gli album ancora assenti. La modalità standalone non esegue il recupero dei ritratti `artist.jpg`, così resta focalizzata sulle copertine album.

La fase artwork distingue due compiti:

1. Recuperare una copertina quando manca oppure quando quella locale è più piccola della soglia (32 KiB predefiniti). Prima controlla le immagini già incorporate nelle tracce; se non trova una cover valida consulta i cataloghi online.
2. Verificare le copertine locali già sane. La verifica confronta l'immagine locale con il front approvato della release esatta nel Cover Art Archive e con immagini da cataloghi indipendenti. Una sostituzione di una cover locale già sana richiede una release MusicBrainz esatta e accordo visivo tra almeno due fonti artwork indipendenti; un risultato ambiguo viene segnalato per revisione, non sovrascritto. Per una cover mancante, Apple/iTunes, Deezer, TheAudioDB e Wikimedia Commons possono proporre immagini: viene accettata una cover di catalogo soltanto se almeno due cataloghi restituiscono immagini con hash percettivo entro la soglia configurata. Eccezione stretta da v0.209: le release locali a una sola traccia possono usare una sola immagine retail se artista e titolo coincidono con score almeno 0,995, l'URL proviene dal dominio HTTPS del provider e l'immagine supera i controlli di dimensione/proporzione; i cataloghi possono aggiungere al titolo il suffisso `- Single` o `- EP`, che viene ignorato solo per il confronto. Se i cataloghi non trovano una cover concorde, Google Images è l'ultimo fallback di download per l'album senza artwork; non è considerato un secondo catalogo indipendente e non può sostituire una cover locale già sana.

**La verifica delle copertine sane non è limitata a 50 album:** `MISSING_ARTWORK_MAX_VERIFICATIONS_PER_RUN=0` (predefinito) significa tutti gli album candidati nella run. Le verifiche già valide nella cache vengono saltate finché il fingerprint della cover e la finestra di cache non scadono. Un valore positivo imposta un tetto per run. Questo limite è distinto da `MISSING_ARTWORK_MAX_PER_RUN`, che limita soltanto le ricerche/download di nuove copertine (250 predefinito; `0` = senza limite).

La fase può essere disattivata con `MISSING_ARTWORK_ENABLED=false` oppure saltata per una singola run con `--no-artwork-download`. La preview è inclusa in `--all --dry-run` e nella nuova modalità autonoma `--artwork-only --dry-run`. Sono riconosciute le sottocartelle `CD 01`, `Disc 2`, `Digital Media 01`, `Cassette 01` e `12 Vinyl 02`, così vengono raggruppate sotto la cartella album invece di essere scambiate per il titolo della release. I suffissi OST/soundtrack, anno e codici di catalogo vengono ignorati solo quando sono decorazioni esplicite del nome cartella. Da v0.182 l'identità viene valutata sull'intero gruppo `ALBUM`, non con un veto rigido per ogni traccia: questo evita di perdere album in cui il titolo del tag e quello della cartella differiscono, mantenendo esclusi i gruppi realmente ambigui.

Da v0.180, la coda artwork mette davanti gli album senza copertina con `RELEASETYPE` assente, non valido o incoerente/non canonico tra tracce; anche la priorità del passaggio album type ignora eventuali `artist.jpg` nella cartella album; la fase album type ordina a sua volta prima gli album con tipo mancante/incoerente e, a parità, quelli senza cover. La cache artwork v13 riprova una volta i vecchi risultati negativi dopo le correzioni di identità e il fallback per le release singole; le nuove ricerche negative vengono ritentate dopo 7 giorni per default.

Da v0.183 le ricerche album provano prima i nomi artista inglesi/romanizzati da `NAME_TRANSLATIONS` e dagli alias già noti, poi la grafia originale; MusicBrainz valida la corrispondenza contro tutte le forme complete, così non scarta un risultato giapponese solo perché la query era romanizzata. Un album rinviato per `503`, `429`, timeout o cooldown resta riprovabile e non viene memorizzato come assente. Per esempio, `山下達郎 (Tatsuro Yamashita) — FOR YOU` viene cercato come `Tatsuro Yamashita`, `山下達郎` e come grafia combinata.

Le fonti online hanno circuit breaker indipendenti per MusicBrainz, Cover Art Archive, Apple/iTunes, Deezer, TheAudioDB, Wikimedia Commons, Google Images e Google Search (metadati). Un `503` o una connessione rifiutata non interrompe gli altri cataloghi; gli errori temporanei non vengono inseriti nella cache `not_found`. Corretto in v0.181 il filtro del downloader che rifiutava le immagini dei due cataloghi aggiuntivi: ora sono accettati HTTPS soltanto da domini Apple, Deezer, TheAudioDB e Wikimedia previsti, anche dopo i redirect. TheAudioDB usa il key pubblico di test e viene interrogato al massimo una volta ogni 2,1 secondi; Wikimedia Commons viene interrogata a intervalli di almeno 1,1 secondi per ridurre i 429. Se i cataloghi non sono sufficienti a formare una coppia visivamente concorde, l'album resta senza cover automatica e viene riprovato secondo la cache/cursore.

Quando i cataloghi non trovano una cover valida, `MISSING_ARTWORK_GOOGLE_IMAGES=true` (predefinito) cerca su Google Images iniziando da query con artista e titolo esatti, anche nelle varianti inglesi/romanizzate; le query senza contesto artista sono soltanto un ultimo tentativo. Google è un fallback, non la fonte principale: vengono rifiutati thumbnail, URL non HTTPS/pubblici, immagini non valide, file troppo piccoli e copertine con proporzioni non plausibili. La ricerca parte solo per album con cover mancante o sotto soglia. `山下達郎 (Tatsuro Yamashita) — FOR YOU` prova prima il front dell'edizione LP 1982 indicizzato da Google, poi la release CAA del CD 1997: quella voce CAA è un'edizione diversa e non deve bloccare il recupero della copertina originale.

La stessa fase cerca le immagini artista mancanti. `MISSING_ARTWORK_ARTIST_ENABLED=true` abilita il recupero ; `MISSING_ARTWORK_MAX_ARTIST_PER_RUN=250` limita il numero di artisti per esecuzione (`0` = tutti; il cursore si aggiorna solo sugli elementi completati); `MISSING_ARTWORK_RETRY_DAYS=7` controlla la cache dei nomi senza risultati e dei cataloghi incompleti. Per le cartelle bilingui viene provato prima il nome inglese tra parentesi, `NAME_TRANSLATIONS` o la traduzione automatica; il nome originale è l’unico fallback successivo. Ogni identità viene cercata su Deezer e poi su Google Images prima di passare alla successiva. Le immagini album devono essere almeno `MISSING_ARTWORK_MIN_GOOGLE_ALBUM_DIMENSION=400` px sul lato corto; per gli artisti la soglia è `MISSING_ARTWORK_MIN_GOOGLE_ARTIST_DIMENSION=300`. L'immagine artista viene salvata come `artist.jpg`, `artist.png` o `artist.webp` nella cartella artista: Navidrome riconosce il prefisso `artist.*` nella priorità artwork locale predefinita (`ArtistArtPriority=artist.*, album/artist.*, external`). Dopo lo scan, lo script rimette automaticamente in coda con la CLI Navidrome gli artisti e gli album ancora senza artwork, così il server rilegge i nuovi file locali.

## 7. Metadati, artista sconosciuto e nomi bilingui

La normalizzazione dei tag mantiene distinti i crediti del singolo brano (`ARTIST` / `ARTISTS`) e quelli dell'album (`ALBUMARTIST` / `ALBUMARTISTS`). La correzione di `[Unknown Artist]` usa i crediti coerenti delle tracce e il contesto dell'album; non trasforma automaticamente una compilation o una collaborazione ambigua in un album di un solo artista.

Per i FLAC la pulizia considera anche le varianti legacy dei commenti Vorbis (`ALBUMARTIST`, `ALBUM_ARTIST`, `ALBUMARTISTS`, `ALBUM_ARTISTS`) e le occorrenze ripetute. Quando rimuove un placeholder, conserva i crediti aggiuntivi reali e non sovrascrive i nomi degli artisti delle singole tracce. La correzione è integrata nelle fasi `album_unify` e `fix_unknown_artists` della pipeline completa. Il controllo raw avviene anche quando ffprobe mostra già un valore apparentemente valido: questo intercetta commenti ripetuti `ALBUM_ARTIST=[Unknown Artist]` che altrimenti rimangono nascosti. Quando `ARTIST` contiene il placeholder, i crediti multipli conservati in `ARTISTS` vengono usati come sorgente di riparazione; i crediti reali non vengono eliminati.

### Compilation e album multi-artista

Dopo `album_unify`, la fase `compilation_albumartists` riconcilia gli album che sono stati importati in cartelle separate per ciascun artista, ma rappresentano la stessa pubblicazione multi-autore. In `--all` la fase viene eseguita alla fine della riparazione tag Lidarr: quest'ultima lascia intatti i crediti compilation e non può più sovrascrivere il risultato con `Various Artists`. Per esempio, le cartelle `Haruomi Hosono/PACIFIC`, `Shigeru Suzuki/PACIFIC` e `Tatsuro Yamashita/PACIFIC` diventano un solo album Navidrome; lo stesso vale per i frammenti di `Furi (Original Game Soundtrack)` salvati sotto Carpenter Brut, Danger, Kn1ght, Lorn, Scattle, The Toxic Avenger e Waveshaper.

La fase scrive lo stesso `ALBUMARTIST` su tutte le tracce usando l'elenco completo dei contributor uniti da `ND_ARTIST_JOINER`, e aggiorna `ALBUMARTISTS` con i singoli nomi. Non scrive `Various Artists` come identità finale quando i veri autori delle tracce sono disponibili. **`ARTIST` / `ARTISTS` resta il credito del singolo brano**: un featuring non viene sostituito dall'elenco dell'album. Un credito `ARTIST` vuoto/generico viene riempito soltanto quando il suffisso esplicito del filename o almeno due tracce confermano l'artista della cartella.

Il riconoscimento usa titolo esatto/alias, marcatori di edizione, Release Group ID e coerenza dei titoli traccia; non usa fuzzy matching. Da v0.164 legge inoltre `saved_albums.csv` e i CSV delle tracce delle playlist Exportify attive: quando i dati Spotify contengono un credito album multi-artista e tutte le cartelle locali corrispondono ad artisti elencati, il suffisso artista di ogni filename deve confermare la cartella e i titoli traccia devono essere coerenti. Questo è il caso di `PACIFIC`, che viene ora riconosciuto anche senza un marker OST/Compilation, senza numeri traccia globali e anche durante un'indisponibilità MusicBrainz. L'omonimo `808 State - Pacific` resta separato perché 808 State non è nella lista dei contributor Spotify. Le compilation dentro una singola cartella `Various Artists` continuano a usare i crediti reali delle tracce. Se i dati non bastano a dimostrare l'identità comune, i gruppi restano separati invece di rischiare un merge errato.

La fase è inclusa nella pipeline normale dopo `album_unify`, in `--unify-only` e, in `--all`, come passaggio finale dopo le correzioni artista Lidarr. Quando una riga di `saved_albums.csv` o di un CSV tracce Exportify fornisce i contributor, la lista Spotify diventa il credito album-level (`ALBUMARTIST`/`ALBUMARTISTS`); i crediti `ARTIST`/`ARTISTS` già presenti sulle singole tracce restano invariati. Solo un `ARTIST` vuoto/generico viene riempito dal suffisso autore del filename quando questo è stato verificato per tutti i file della cartella. Quando scrive nuovi tag, `--all` esegue anche una scan Navidrome incrementale, così il raggruppamento aggiornato è visibile subito. Per controllare le modifiche prima di scrivere i tag:

```bash
python3 exportify_to_m3u.py --all --dry-run
```

Cerca nel log le righe `COMPILATION-ALBUMARTIST`: mostrano titolo, numero di cartelle/tracce e l'elenco di artisti che verrà scritto. Non vengono spostati file: il raggruppamento Navidrome deriva dai tag comuni e diventa visibile con la scan finale.

I nomi CJK, Hangul e cirillici possono essere conservati in forma bilingue. Per il russo lo script prova la traduzione inglese semantica con lo stesso controllo di confidenza usato per kanji/Hangul; se il provider non traduce, restituisce la traslitterazione fonetica. Le regole curate di `NAME_TRANSLATIONS` e `NAME_FIXES` hanno sempre precedenza. Il matching usa tutte le forme per artista/album/titolo, senza affidarsi a un solo nome preferito. Per l'artwork, quando esiste una forma bilingue, la parte inglese viene cercata prima della grafia originale.

### Date originali e tipo album

La pipeline esegue automaticamente `date_heal` e `album_type_sync` + `genre_sync` su tutti gli album logici della libreria. `date_heal` gestisce due concetti distinti: l'anno della pubblicazione dell'edizione (`DATE`/`RELEASEDATE`) e la prima pubblicazione originale (`ORIGINALDATE`). Se tutti i tag data sono vuoti, consulta nell'ordine le override curate per OST con edizione identificata, `Album Release Date` dai CSV Exportify, Apple/iTunes + Deezer con match esatto artista/album, poi Google Search con fonti autorevoli o due domini indipendenti e infine usa `album.nfo`/anno cartella come fallback se i cataloghi non trovano un risultato sicuro. I risultati Apple/Deezer discordanti o le edizioni Spotify con anni diversi vengono rifiutati. Le date di edizione non vengono copiate in `ORIGINALDATE`; per quel campo serve una prima release Official MusicBrainz o un'override OST verificata. Le OST videoludiche vengono elaborate prima; al massimo 120 nuove coppie artista/album vengono interrogate dai cataloghi Apple/Deezer e al massimo 60 da Google Search per run. La cache `CACHE_DIR/google_search_album_metadata_v1.json` condivide i risultati anno/tipo (120 giorni per risultati positivi, 14 per no-result); cache e cursore rendono progressivi i run successivi. Un errore temporaneo Google viene riprovato dopo circa un'ora, non memorizzato come no-result. La sync album normalizza **solo `RELEASETYPE`** e completa `GENRE` soltanto dove i tag sono assenti o invalidi.

Per recuperare gli anni mancanti senza generare playlist, prova prima un'anteprima e poi applica:

```bash
python3 exportify_to_m3u.py --metadata-exhaustive --dry-run
python3 exportify_to_m3u.py --metadata-exhaustive
```

La prima esecuzione può usare fino a 120 nuove ricerche Apple/Deezer e 60 query Google Search; i run successivi continuano con gli album non ancora consultati. Google Search viene utilizzato solo dopo il no-match dei cataloghi e richiede fonti autorevoli o conferma indipendente. La cache degli export viene ricostruita solo quando i CSV cambiano. Gli anni ambigui non vengono indovinati.

`album_type_sync` legge `RELEASETYPE` per ogni traccia e usa `MUSICBRAINZ_ALBUMTYPE` solo come recupero legacy quando il campo canonico non contiene un valore valido. Prima del tipo album fa un voto per traccia: il valore prevalente evita che un solo tag errato `single` trasformi un intero album in singolo; in caso di parità usa la priorità `collection` (Compilation) > `soundtrack` > `live` > `remix` > `mixtape` > altri tipi validi > `single` > `ep` > `album`. In scrittura elimina completamente il campo MusicBrainz e ogni suo alias, lasciando un solo valore in `RELEASETYPE`. Se mancano prove locali, risolve i primary/secondary type del release-group MusicBrainz via MBID o ricerca esatta artista+titolo; se MusicBrainz non risponde o non trova un match, usa Deezer + TheAudioDB e scrive soltanto quando i due cataloghi concordano. MusicBrainz riverifica anche i tag già marcati `Single`/`EP` tramite il release-group esatto artista+album e può riclassificarli quando il gruppo è ufficialmente `Album`; per le edizioni anniversario controlla sia il titolo numerato sia il titolo del release-group originale (ad esempio `Bad 25th Anniversary` -> `Bad`). Una classificazione `Album` verificata da MusicBrainz non viene poi sovrascritta da un risultato Google Search discordante. Google Search verifica inoltre i tipi ancora sospetti e gli album nelle cartelle riconoscibili come soundtrack videoludiche; accetta soltanto un tipo esplicito da dominio autorevole o corroborato da almeno due domini indipendenti. Le cue locali `soundtrack`/`OST` correggono anche tag esistenti generici/Single/EP; la parola isolata `single` nel nome album non viene usata come prova. In assenza di fonte affidabile assegna il default neutro `album`, quindi non lascia il tipo vuoto. I frammenti non validi/corrotti (per esempio `a` o `e`) vengono rimossi. `genre_sync` recupera `GENRE` dai tag esistenti dello stesso album, poi dai cataloghi gratuiti e dal consenso artista locale; se non esiste alcuna evidenza affidabile rimuove i placeholder e lascia `GENRE` vuoto. Non sovrascrive i generi già presenti sulle singole tracce. Le cartelle multi-disco condividono lo stesso tipo e il recupero dei generi. Gli album con tipo/genere mancante o incoerente vengono elaborati per primi; tra questi, vengono prima quelli senza artwork.

Per l'artwork, `MISSING_ARTWORK_MUSICBRAINZ_TIMEOUT` controlla separatamente le query MusicBrainz e le immagini Cover Art Archive (predefinito 60s); `MISSING_ARTWORK_REQUEST_TIMEOUT` resta il timeout degli altri cataloghi (predefinito 15s). Le fonti per le nuove copertine sono Apple/iTunes, Deezer, TheAudioDB e Wikimedia Commons; le immagini da cataloghi indipendenti devono concordare visivamente. Cover Art Archive/MusicBrainz vengono usati quando sono disponibili MBID affidabili. Queste fonti non richiedono API a pagamento o credenziali Spotify. Google Images può salvare una nuova cover mancante come ultimo fallback dopo i cataloghi; non conta come secondo catalogo indipendente e non sostituisce copertine locali già sane.

MusicBrainz può restituire `429`, `503` o errori di rete: in questo caso soltanto `date_heal` mette in pausa la ricerca delle date originali e riprende da checkpoint/cursore. Le date release già recuperate da Exportify/Apple/Deezer/Google Search restano valide in `DATE`/`RELEASEDATE` e non vengono promosse a `ORIGINALDATE`. `album_type_sync` + `genre_sync` continua comunque: usa tag locali, cataloghi gratuiti e fallback `album` per il tipo release; per GENRE rimuove i placeholder senza inventare un'etichetta. `--metadata-exhaustive` esegue queste attività senza la pipeline playlist: date via Exportify/cataloghi/Google Search/OST curate e ricerca dell'original year MusicBrainz, oltre al completamento dei tipi/genere con Google Search come fallback release type. Non usare `--sync-only` per questo lavoro: la modalità quotidiana leggera salta intenzionalmente la manutenzione massiva di metadata.

## 8. Diagnostica e manutenzione selettiva

```bash
# Tutte le tracce mancanti ricalcolate dai CSV attivi
python3 exportify_to_m3u.py --missing logs/missing-now.txt

# Spiega perché una riga Spotify non è stata abbinata
python3 exportify_to_m3u.py --explain "ARTIST|||ALBUM|||TITLE"

# Diagnostica album duplicati/spezzati e possibili problemi di separatori
python3 exportify_to_m3u.py --diagnose-album-splits

# Riparazione gruppi album: prima anteprima, poi applicazione
python3 exportify_to_m3u.py --repair-album-groups
python3 exportify_to_m3u.py --repair-album-groups --apply

# Riparazione prudente dei nomi file FLAC
python3 exportify_to_m3u.py --fix-flac-safe
python3 exportify_to_m3u.py --fix-flac-safe --apply

# Allineamento cartelle Lidarr e import download slskd
python3 exportify_to_m3u.py --lidarr-folder-fix
python3 exportify_to_m3u.py --lidarr-import-slskd

# Confronto duplicati audio; le operazioni distruttive richiedono --apply
python3 exportify_to_m3u.py --dedupe-tracks
python3 exportify_to_m3u.py --dedupe-tracks --apply
```

Per dedupe, senza `--hard-delete` i file confermati vengono spostati nel cestino configurato. `--hard-delete` è irreversibile: usalo soltanto dopo aver controllato il log.

## 9. Fasi e contatore

Le fasi condizionali (per esempio scan Navidrome, report Lidarr o attività artwork) vengono aggiunte o rimosse dal piano quando la pipeline scopre quali rami verranno davvero eseguiti. Per questo il totale pianificato può cambiare durante la run. L'intestazione e la barra mostrano il numero progressivo esatto (`#1`, `#2`, …), anziché un rapporto `X/Y` con denominatore mobile. Il riepilogo finale stampa `Fasi eseguite: N` e una riga temporale per ogni fase completata; il totale finale è quindi verificabile e non dipende dalle stime iniziali.

## 10. Log, report e cache

Percorsi predefiniti (personalizzabili nel file `env`):

- `logs/e2m_v<VERSIONE>_<GG-MM-AAAA>.log`: log giornaliero, accodato dalle run della stessa versione;
- `logs/e2m_mancanti_<GG-MM-AAAA>.txt`: copertura playlist, album più carenti, elenco brani mancanti e report Lidarr;
- `arr-config/cache/`: indice filesystem, cache MusicBrainz, artwork e altri dati di servizio;
- `arr-config/exportify_sessions/`: sessioni Exportify;
- `arr-config/spotify_cookies/`: cookie importati temporaneamente.

Le cache evitano richieste ripetute e scansioni non necessarie. Usa `--rebuild-cache` quando hai spostato o sostituito una parte significativa della libreria oppure sospetti un indice filesystem obsoleto.

## 11. Configurazione

I file di configurazione hanno scopi distinti:

- **`env` / `.env`**: configurazione privata con credenziali, percorsi host/container, URL dei servizi e parametri operativi. Le variabili già esportate nel processo hanno precedenza. `ND_ENV_FILE`, se impostato, viene letto per primo; altrimenti lo script cerca `.env` e `env` accanto a sé e nei percorsi legacy.
- **`env.example`**: template pubblico, senza credenziali. Va mantenuto nel repository e copiato in `env` con `--init-env` (oppure `cp env.example env`). Lo script non genera una configurazione in automatico durante il normale primo avvio.
- **`exportify_names.json`**: configurazione persistente utente in formato JSONC (supporta commenti `//` e `/* ... */`). Contiene alias, correzioni dei nomi, associazioni utenti/Spotify e regole playlist/proxy.

Mantieni `env` privato e con permessi restrittivi:

```bash
chmod 600 env
```

Nel `.gitignore` del repository assicurati di escludere almeno `env`, `.env`, `.exportify_sessions/`, `spotify_cookies/` e `.venv/`. **Committa `env.example`, mai il tuo `env` o `.env` reale.**

Non inserire credenziali in `exportify_names.json`, README, log condivisi o repository. Le variabili più importanti sono:

| Area | Variabili principali |
|---|---|
| Navidrome | `ND_URL`, `ND_USER`, `ND_PASS`, `ND_PASS_<UTENTE>`, `ND_DEFAULT_USER`, `ND_MUSIC_ROOT` |
| Percorsi | `E2M_STORAGE_MOUNT`, `E2M_HOMELAB_ROOT`, `E2M_CONFIG_ROOT`, `E2M_LIBRARY_ROOT`, `E2M_NAVIDROME_DB`, `E2M_PLAYLIST_DIR`, `E2M_EXPORTIFY_DIR`, `E2M_ZIP_DIR`, `E2M_LOG_DIR`, `E2M_CACHE_DIR` |
| Lidarr | `LIDARR_URL`, `LIDARR_API_KEY`, `LIDARR_MUSIC_ROOT`, `LIDARR_CONTAINER_ROOT`, `LIDARR_DB_PATH`, `LIDARR_SYNC_SEARCH`, `LIDARR_SYNC_RESEARCH_DAYS`, `LIDARR_SYNC_MB_MAX_GROUPS`, `LIDARR_METADATA_PROFILE_NAME` / `LIDARR_METADATA_PROFILE_ID` |
| Artwork | `MISSING_ARTWORK_ENABLED`, `MISSING_ARTWORK_MAX_PER_RUN`, `MISSING_ARTWORK_REQUEST_TIMEOUT`, `MISSING_ARTWORK_MUSICBRAINZ_TIMEOUT`, `MISSING_ARTWORK_GOOGLE_IMAGES`, `MISSING_ARTWORK_ARTIST_ENABLED`, `MISSING_ARTWORK_MAX_ARTIST_PER_RUN`, `MISSING_ARTWORK_MIN_GOOGLE_ALBUM_DIMENSION`, `MISSING_ARTWORK_MIN_GOOGLE_ARTIST_DIMENSION`, `MISSING_ARTWORK_RETRY_DAYS`, `MISSING_ARTWORK_VERIFY_EXISTING`, `MISSING_ARTWORK_MAX_VERIFICATIONS_PER_RUN`, `MISSING_ARTWORK_MIN_EXISTING_COVER_BYTES`, `MISSING_ARTWORK_EMBED_AUDIO` |
| Traduzione automatica CJK/Hangul/cirillico | `AUTO_NAME_TRANSLATION_ENABLED`, `AUTO_NAME_TRANSLATION_MIN_CONFIDENCE`, `AUTO_NAME_TRANSLATION_MAX_NEW_PER_RUN`, `AUTO_NAME_TRANSLATION_CACHE_DAYS`, `AUTO_NAME_TRANSLATION_TIMEOUT` |
| MusicBrainz | `MB_BASE`, `MB_FALLBACK_BASES` (fallback ufficiale beta automatico sul dominio pubblico; `none` per disabilitarlo) |
| Prestazioni | `EXPORTIFY_PROBE_WORKERS`, `EXPORTIFY_WAVEFORM_WORKERS`, `EXPORTIFY_FLAC_PROBE_TIMEOUT`, `EXPORTIFY_FLAC_COMPRESSION_LEVEL` |

`env.example` documenta le variabili con commenti. Gli override di percorso vuoti mantengono il default calcolato dallo script; per cron preferisci percorsi assoluti. Se non usi il layout predefinito `/mnt/red1/homelab`, imposta `E2M_STORAGE_MOUNT` e/o `E2M_HOMELAB_ROOT` nel tuo `env`.

### Percorso del database Navidrome

`E2M_NAVIDROME_DB` è indipendente da `E2M_STORAGE_MOUNT`: il database può risiedere nel bind mount host usato dal container Navidrome per `/data`, anche se si trova su un altro filesystem o il percorso passa da un symlink. La directory padre deve già esistere. Gli altri percorsi persistenti (libreria, cache, ZIP e configurazione) continuano invece a essere verificati rispetto al mount dati.

Nel compose mostrato, il bind mount host di Navidrome è `/homelab/arr-config/navidrome:/data`; quindi il percorso host del database è normalmente:

```bash
E2M_NAVIDROME_DB=/homelab/arr-config/navidrome/navidrome.db
```

Usa sempre la parte host a sinistra dei due punti del bind mount, non `/data/navidrome.db` (che esiste solo dentro il container). Verifica il file effettivo con `readlink -f` prima di impostare l'override.

### Chiavi principali di `exportify_names.json`

| Chiave | Funzione |
|---|---|
| `NAME_TRANSLATIONS` | Nome inglese/latino ufficiale per matching e ricerca. |
| `NAME_FIXES` | Alias o romanizzazione corretta manualmente. |
| `TRACK_ALIASES` | Associa una traccia Spotify a un file locale quando i titoli non sono traducibili automaticamente; viene popolata dopo match forti. |
| `ARTIST_CANONICAL_NAMES` | Grafia canonica da scrivere nei tag, comprese le forme bilingui. |
| `ALIASES` | Ponte direzionale fra grafia Spotify e grafia locale. |
| `ARTIST_GROUPS` | Equivalenze bidirezionali fra nomi dello stesso artista; non unire collaboratori distinti. |
| `FORCE_ARTIST` | Override artista per una traccia specifica nel matching. |
| `CSV_FIX` | Correzioni persistenti dei campi di alcune righe CSV. |
| `SPOTIFY_USERS` | Mappa ID Spotify → utente Navidrome. |
| `SKIP_PLAYLISTS` | Playlist escluse per utente. |
| `PLAYLIST_FOLDERS` | Sottocartella di destinazione per playlist selezionate. |
| `FETCH_IGNORED_USERS` | Utenti per cui saltare il fetch automatico, senza ignorare gli export locali. |
| `SPOTIFY_LOCAL_PROXY` | Configurazione per MP3 proxy e playlist Local Files (`auto_sync` abilita la scansione automatica in `--all`). |

Le regole hanno scopi distinti: `ARTIST_CANONICAL_NAMES` decide la grafia tag, `NAME_TRANSLATIONS` / `NAME_FIXES` forniscono alias per ricerca e matching, `TRACK_ALIASES` collega una singola traccia Spotify al file locale preciso, `ARTIST_GROUPS` dichiara equivalenze bidirezionali e `ALIASES` collega una grafia Spotify a quella locale in una sola direzione.

### Spotify Local Files: MP3 proxy per file non supportati

Il proxy serve a rendere selezionabili in Spotify Desktop i file locali che Spotify Local Files non importa direttamente, in particolare FLAC. Spotify **non mostrerà il FLAC come file FLAC**: mostrerà la copia MP3 proxy con gli stessi metadati di artista, album e titolo. Il manifest mantiene la relazione MP3 → FLAC originale, così quando la playlist viene esportata di nuovo con Exportify la M3U finale punta al FLAC Navidrome e non alla copia MP3.

La scansione automatica non usa Spotify Search API, OAuth, `SPOTIFY_CLIENT_ID` o `SPOTIFY_CLIENT_SECRET`. Usa invece i dati che hai già scaricato tramite Exportify:

1. Durante `--all` (o con `--sync-spotify-proxy-config --apply`) lo script aggiorna gli ZIP Exportify usando le sessioni browser salvate, se disponibili, e li estrae in `E2M_EXPORTIFY_DIR/<utente>/`.
2. Costruisce un insieme di brani presenti negli export usando le righe con una URI `spotify:track:`. Le righe `spotify:local:` vengono ignorate: sono proxy già locali, non brani del catalogo Spotify.
3. Legge il DB `media_file` di Navidrome e considera i file con formati che Spotify Local Files non supporta direttamente (FLAC e altri formati non MP3/MP4/M4P). Confronta titolo normalizzato e credito artista esplicito con l'insieme Exportify.
4. I file locali che non trovano corrispondenza negli export correnti diventano candidati proxy. I duplicati locali ambigui, i tag incompleti, i percorsi non risolti e gli export non validi vengono esclusi o marcati come non verificabili; una scansione incompleta non autorizza la rimozione dei proxy precedenti.
5. Per ogni candidato genera un MP3 in `_missing_tracks/<artista>/<album>/`, predefinito 32 kbit/s mono, con tag artista/album/titolo. L'originale non viene convertito, spostato o modificato.
6. Aggiungi **la cartella di output dei proxy** a Spotify Desktop (**Settings → Local Files**). Il percorso predefinito è `~/Music/Spotify Local Files`. Aggiungere solo `/homelab/MUSICA` non basta: quella è la libreria originale, mentre i proxy vengono scritti nella cartella separata di output. La cartella output deve restare fuori da tutte le librerie Navidrome.
7. In Spotify Desktop vedrai le tracce proxy come MP3. Aggiungile alle playlist desiderate e scarica di nuovo gli export con Exportify. Le righe `spotify:local:` vengono riconosciute dal manifest e rimappate alla sorgente Navidrome; le M3U punteranno al FLAC originale.

**Limite importante del metodo senza API:** Exportify esporta le playlist e i brani salvati dei tuoi account, non l'intero catalogo globale Spotify. Quindi un brano assente dai CSV significa precisamente *non trovato negli export scaricati*, non una prova matematica che non esista da nessuna parte su Spotify. Con il metodo richiesto, il confronto usa la differenza tra la libreria Navidrome e l'insieme di tutte le tracce esportate dai tuoi account; un brano disponibile su Spotify ma non presente in nessuna delle playlist/salvati esportati può ricevere comunque un proxy. Per un confronto con il catalogo Spotify completo servirebbe un catalogo globale/API, che questa modalità evita deliberatamente.

#### Comandi

Con sessioni Exportify già salvate, la scansione standalone aggiorna i dati, estrae i CSV e calcola la differenza. Prima controlla il report nel log principale:

```bash
python3 exportify_to_m3u.py --sync-spotify-proxy-config
```

Il comando sopra è una preview: non scrive `auto_tracks` e non genera MP3. Dopo aver verificato il report, applica il registro e genera i proxy:

```bash
python3 exportify_to_m3u.py --sync-spotify-proxy-config --apply
python3 exportify_to_m3u.py --build-spotify-proxies --apply
```

Con `--apply`, la prima fase prova a scaricare un export aggiornato con le sessioni Exportify salvate. Se non c'è una sessione, riutilizza gli ultimi ZIP/CSV disponibili e lo segnala nel log. Per aggiornare in una sola esecuzione si può anche usare `--all --apply`, ma esegue tutte le altre fasi di manutenzione previste da `--all`.

Il report proxy è incorporato soltanto nel log giornaliero `logs/e2m_vVERSION_DD-MM-YYYY.log`; non viene creato un file `spotify_proxy_sync_*.txt` separato. Cerca queste voci: `Found in fetched Exportify tracks`, `Not present in fetched Exportify tracks (proxy candidates)`, `Unverified due to incomplete Exportify data`, `Exportify comparison complete` e `Scan partial`.

`SPOTIFY_LOCAL_PROXY.auto_tracks` conserva i file Navidrome non rappresentati negli export correnti. `auto_tracks_catalog_version: 2` identifica questo nuovo criterio; i registri precedenti derivati da Spotify Search o dai vecchi mancanti Exportify non vengono riutilizzati come nuove proposte. `auto_tracks_complete` diventa `true` soltanto dopo una scansione completa. `--proxy-limit N` limita il numero di file locali controllati e rende la scansione parziale. `--proxy-force-refresh`, `market` e `catalog_cache_days` restano accettati per compatibilità ma non hanno effetto sul confronto Exportify.

Il manifest è la mappa di ritorno MP3 → sorgente originale. `report_missing` e `process_csv` lo consultano esclusivamente per righe CSV con URI `spotify:local:`: le normali tracce Spotify non vengono mai reindirizzate al proxy. Per le righe locali, lo script evita di classificare il proxy come mancante e scrive nella M3U il percorso del file sorgente. Il lookup richiede una corrispondenza univoca: quando artista/titolo/album puntano a più sorgenti, lo script non indovina. Le voci manuali legacy `albums`/`auto_albums` restano supportate.

#### Percorsi multi-libreria Navidrome

Lo script cerca di ricavare automaticamente i bind mount musica da `docker inspect` del container Navidrome. `ND_MUSIC_ROOT=/music` continua a mappare la libreria principale. Quando Docker non è accessibile o un path relativo del DB non è associabile automaticamente, puoi specificare più coppie container=host in `env`:

```env
ND_MUSIC_ROOTS=/music=/mnt/red1/homelab/MUSICA;/music3=/mnt/linux-big/MUSICA
```

I path assoluti host già presenti nel DB vengono usati direttamente. L'output proxy deve restare fuori da tutte le librerie Navidrome, non soltanto dalla root principale; per impostazione predefinita è `~/Music/Spotify Local Files`. In Spotify Desktop abilita quella cartella da **Settings → Local Files**.

La verifica è volutamente conservativa: se manca il credito artista della traccia, il path non è risolvibile, oppure più file condividono la stessa identità senza un album univoco, non viene creato un proxy automatico. Il report indica il motivo. La fase non cambia i tag, i preferiti o i file sorgente; `liked.m3u` viene aggiornato separatamente tramite il manifest Navidrome quando la relativa API è configurata.

## 12. Sicurezza e risoluzione problemi

- Lo script controlla il mount persistente e rifiuta operazioni se la libreria o i percorsi protetti non sono accessibili. Non crea una directory musicale vuota per mascherare un disco smontato.
- Prima di una manutenzione estesa usa `--dry-run` e leggi il log. `--all --apply` abilita più operazioni insieme, inclusi dedupe, Lidarr e proxy Spotify.
- Se una traccia presente risulta mancante, usa `--explain` con artista, album e titolo esattamente come compaiono nel CSV.
- Per i proxy automatici, esegui prima `--sync-spotify-proxy-config` senza `--apply` e controlla `Found in fetched Exportify tracks`, `Not present in fetched Exportify tracks (proxy candidates)`, `Unverified` e `Scan partial`. La scansione non richiede credenziali Developer API; usa i CSV Exportify estratti. Se il report dice che non ci sono CSV playlist validi o URI `spotify:track:`, non genera nuove proposte.
- Spotify Desktop non visualizza i FLAC: deve essere aggiunta la cartella output `~/Music/Spotify Local Files`, non soltanto la libreria `/homelab/MUSICA`. In Spotify vedrai i proxy MP3 con i metadati originali; dopo l'export Exportify, le M3U rimandano ai FLAC sorgente.
- Se Lidarr non risolve un album, controlla il Metadata Profile, il report degli irrisolti e la corrispondenza tra root host e container. Non forzare un match ambiguo solo per ridurre il numero di mancanti.
- Se `star_liked` segnala una password Navidrome rifiutata, aggiorna `ND_PASS_<UTENTE>` nel file `env`/`.env` con la password effettiva di quell'account. Un utente senza password configurata viene saltato e segnalato.
- Se la riparazione tag segnala un file audio non più disponibile, il percorso è diventato obsoleto fra indicizzazione e scrittura (per esempio perché un'altra fase l'ha spostato/eliminato): viene saltato e contato separatamente, senza far fallire la fase per un file già assente.
- Le cartelle in `SLKSD_FAILED_FOLDER` richiedono revisione/import manuale. Il completamento di `DownloadedAlbumsScan` non garantisce che Lidarr abbia importato automaticamente ogni cartella in `failed_imports`.
- `SPOTIFY_LOCAL_PROXY.auto_sync=true` (predefinito) confronta i file audio Navidrome non supportati con le tracce dei CSV Exportify correnti e aggiorna `auto_tracks`; non richiede `SPOTIFY_CLIENT_ID` o `SPOTIFY_CLIENT_SECRET`. Se una libreria usa un path host non rilevato da Docker, configura `ND_MUSIC_ROOTS`. Con `auto_sync=false` la scansione viene saltata, ma i proxy già registrati e i vecchi album manuali continuano a essere elaborati.
- Se Exportify non scarica, controlla `--fetch-status` e `--fetch-check`; per vedere il browser usa `--fetch-headed`.
- I messaggi `[ERRORE]`, `[warn]`, `[review]` e `[SKIP]` nel log spiegano le operazioni non completate o sospese.

Il comando `python3 exportify_to_m3u.py --changelog` stampa lo storico delle versioni in ordine cronologico, dalla prima beta alla versione corrente.
