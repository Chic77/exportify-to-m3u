# Exportify to M3U

`exportify_to_m3u.py` converte gli export Spotify/Exportify in playlist M3U per Navidrome e fornisce comandi per manutenzione dei tag, artwork, diagnosi, Lidarr e proxy Spotify.

**Versione corrente: v0.181.** Il proxy Spotify confronta i file Navidrome non supportati con le tracce `spotify:track:` negli export Exportify, crea MP3 locali per quelle non rappresentate e rimappa le future URI `spotify:local:` al file originale (FLAC incluso). La manutenzione album conserva la priorità dei tag `MUSICBRAINZ_ALBUMTYPE` esistenti; quando un album non ha alcun tipo valido, prova MusicBrainz e, come fallback, richiede accordo fra Deezer e TheAudioDB. L'artwork usa Apple/iTunes, Deezer, TheAudioDB, Wikimedia Commons e Cover Art Archive/MusicBrainz quando sono disponibili ID affidabili; le fonti indipendenti devono concordare visivamente e non servono API a pagamento né credenziali Spotify.

```bash
python3 exportify_to_m3u.py --help
python3 exportify_to_m3u.py --version
python3 exportify_to_m3u.py --changelog
python3 exportify_to_m3u.py --init-env
```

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

La pipeline normale include già `date_heal` e `album_type_sync`. Con `--all`, `date_heal` viene eseguito in modalità **esaustiva** con checkpoint e retry MusicBrainz; `album_type_sync` normalizza prima i tag esistenti e cerca un tipo per gli album che ne sono privi. Anche se `date_heal` si mette in pausa per outage MusicBrainz, `album_type_sync` prova i cataloghi gratuiti Deezer + TheAudioDB per i soli album senza tipo locale. Non avviano una scan intermedia; la scan finale di `--all` rende visibili tutti i tag aggiornati. Usa `--all` per la pipeline completa.

### Recupero esaustivo dei metadati MusicBrainz

Per eseguire soltanto le fasi metadata, senza la pipeline completa, usa:

```bash
python3 exportify_to_m3u.py --metadata-exhaustive
```

La stessa elaborazione è già inclusa in `--all`. `date_heal` cerca l'anno originale quando `ORIGINALDATE` manca. `album_type_sync` usa prima i tag `MUSICBRAINZ_ALBUMTYPE` esistenti; se nessuna traccia ha un tipo valido, cerca i tipi primary/secondary di un release-group MusicBrainz esatto. Quando MusicBrainz è offline o non trova il release-group, accetta un tipo soltanto se Deezer e TheAudioDB concordano su artista, titolo e valore. Nessun tipo viene dedotto dal numero di tracce o dal nome della cartella; i no-match, gli errori transitori e le ambiguità restano distinti e ritentabili/cacheati in modo separato. La modalità standalone avvia inoltre una scan Navidrome incrementale; in `--all` viene usata la scan finale della pipeline.

Non si applicano i budget offline di 100/200 album: in caso di `429`, `503`, timeout, DNS o connessione TCP non disponibile, il client attende il `Retry-After` quando presente e usa backoff progressivo (15, 30, 60, 120, 240, poi 300 secondi). Le richieste restano seriali e rispettano il limiter condiviso di almeno 1,2 secondi tra richieste, più prudente del limite ufficiale di una chiamata al secondo.

Durante l'attesa `date_heal` mostra l'album in corso e un aggiornamento ogni 60 secondi. Dopo 15 minuti consecutivi senza una risposta valida, salva cache e cursore. Con `--metadata-exhaustive` standalone termina con codice `75` quando le date vanno in pausa; con `--all` mette in pausa soltanto `date_heal` e continua le altre fasi. `album_type_sync` prosegue comunque: normalizza i tag locali e usa Deezer + TheAudioDB come fallback gratuito per gli album ancora senza tipo. `Ctrl-C` salva immediatamente il checkpoint; i salvataggi periodici avvengono ogni 10 album. In `--dry-run` non vengono scritti cache e cursori: se il processo si interrompe, l'album in corso può essere ripetuto. Per aumentare la finestra, usa `--metadata-max-outage-minutes 30`; per non mettere mai in pausa, usa `--metadata-max-outage-minutes 0`.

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

Da v0.159 l'indice della libreria usa sia i nomi di file/cartelle sia i tag audio `TITLE`, `ARTIST`/`ARTISTS` e `ALBUM`. Questo recupera brani già presenti ma salvati con filename non standard o numerici. La cache viene invalidata anche quando cambiano size, mtime o ctime dei file/tag; non serve cancellarla manualmente.

Un `ARTIST` esplicito nei tag è anche un vincolo d'identità rigido: il fatto che un file sia finito nella cartella `Kendrick Lamar` o `Freddie Gibbs` non basta per attribuirlo a quell'artista. Da v0.167, se il credito `ARTIST`/`ARTISTS` è presente ma non può essere normalizzato, il file non eredita silenziosamente l'artista della cartella; inoltre il fallback fuzzy sull'artista non può superare un credito esplicito discordante. Così un file di Bowling for Soup non può soddisfare la traccia `1985` di Freddie Gibbs, né `Beyond These Walls` di Miracle of Sound può soddisfare `These Walls` di Kendrick Lamar. Il matching per contenimento è limitato a suffissi di versione riconosciuti (`Live`, `Remaster`, `Extended` e simili); parole aggiuntive che cambiano il titolo non sono più considerate equivalenti.

Da v0.160 il matching dei titoli conserva **tutte** le forme bilingui: scrittura originale, gloss inglese tra parentesi/quadre/graffe, `NAME_TRANSLATIONS`, `NAME_FIXES`, traduzione automatica disponibile e lettura fonetica offline. Una traduzione semantica non sostituisce più la romanizzazione. Per esempio `このスピードの先へ (Beyond this speed)` viene cercato anche tramite `kono supiido no saki e`, mentre `青い、濃い、橙色の日` viene cercato anche come `aoi koi daidaiiro no hi`.

Da v0.161 la stessa espansione bilingue viene applicata **anche agli artisti e agli album, sia nella query Spotify sia nell'indice locale**. Il matcher considera scrittura giapponese, nome inglese/latino da `NAME_TRANSLATIONS` o traduzione automatica, lettura fonetica e alias inversi. Per le identità artista a due parole gestisce anche ordine giapponese/occidentale e varianti comuni delle vocali lunghe: per esempio `福居良`, `Fukui Ryou` e `Ryo Fukui` possono indicare la stessa identità.

Da v0.162 l'espansione artista usa inoltre le grafie bilingui già confermate nel catalogo artisti Navidrome come fonte d'identità stabile. Così un tag temporaneamente tradotto male come `福居良 (Fu Juliang)` viene comunque collegato alla grafia catalogata `福居良 (Fukui Ryou)` e alla query Spotify `Ryo Fukui`, senza dipendere da una nuova richiesta di traduzione. La stessa mappa è usata per cartelle, tag incorporati e query; quando il catalogo cambia, la firma invalida la cache.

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

### Tag `MUSICBRAINZ_ALBUMTYPE`

Da v0.181 `album_type_sync` mantiene come prima priorità i valori già presenti nei tag delle tracce: sceglie il più alto secondo `collection` (Compilation) > `soundtrack` > `live` > `remix` > `mixtape` > altri tipi validi > `single` > `ep` > `album`, poi propaga un solo valore canonico a tutto l'album. Ad esempio, se le tracce dello stesso album contengono `album`, `live` e `soundtrack`, tutte vengono normalizzate a `soundtrack`. Se nessuna traccia ha un tipo valido, cerca primary/secondary type da un release-group MusicBrainz verificato. Quando MusicBrainz non è disponibile o non trova un match esatto, usa Deezer e TheAudioDB senza credenziali e scrive un tipo soltanto quando entrambi concordano sullo stesso album e sullo stesso valore. Questi cataloghi di fallback forniscono soprattutto `album`, `single`, `ep` e `collection`; non si inventano categorie secondarie che non sono presenti nella fonte. I risultati positivi e i no-match completi vengono cacheati; un errore temporaneo non viene mai memorizzato come no-match. I valori corrotti come `a` o `e` vengono rimossi; se nessuna fonte conferma il tipo, il campo resta vuoto e il report mostra `pending`, `deferred` o `ambiguous`. Da v0.168 i tag OGG/OGA/OPUS vengono aggiornati direttamente via Mutagen, senza ricodificare l'audio. La sostituzione è gestita per FLAC, MP3, M4A/MP4, OGG e OPUS e controlla anche frame/atom/commenti grezzi per intercettare alias plurali o duplicati non visibili a ffprobe.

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

La fase artwork distingue due compiti:

1. Recuperare una copertina quando manca oppure quando quella locale è più piccola della soglia (32 KiB predefiniti). Prima controlla le immagini già incorporate nelle tracce; se non trova una cover valida consulta i cataloghi online.
2. Verificare le copertine locali già sane. La verifica confronta l'immagine locale con il front approvato della release esatta nel Cover Art Archive e con immagini da cataloghi indipendenti. Una sostituzione di una cover locale già sana richiede una release MusicBrainz esatta e accordo visivo tra almeno due fonti artwork indipendenti; un risultato ambiguo viene segnalato per revisione, non sovrascritto. Per una cover mancante, Apple/iTunes, Deezer, TheAudioDB e Wikimedia Commons possono proporre immagini: viene accettata una cover soltanto se almeno due cataloghi restituiscono immagini con hash percettivo entro la soglia configurata. I risultati Google Images restano suggerimenti di revisione, non una seconda fonte catalogo.

**La verifica delle copertine sane non è limitata a 50 album:** `MISSING_ARTWORK_MAX_VERIFICATIONS_PER_RUN=0` (predefinito) significa tutti gli album candidati nella run. Le verifiche già valide nella cache vengono saltate finché il fingerprint della cover e la finestra di cache non scadono. Un valore positivo imposta un tetto per run. Questo limite è distinto da `MISSING_ARTWORK_MAX_PER_RUN`, che limita soltanto le ricerche/download di nuove copertine (250 predefinito; `0` = senza limite).

La fase può essere disattivata con `MISSING_ARTWORK_ENABLED=false` oppure saltata per una singola run con `--no-artwork-download`. La preview è inclusa in `--all --dry-run`. Da v0.179 la verifica d'identità usa `ALBUMARTIST`/`ALBUMARTISTS`, perché la copertina identifica la release e non il singolo contributore: un `ARTIST` diverso (compositore, featuring, remixer) non esclude più la traccia. Se `ALBUMARTIST` manca, un `ARTIST` discordante non è un veto quando `ALBUM` corrisponde alla cartella. Un `ALBUM` realmente incompatibile continua a essere escluso. Sono riconosciute le sottocartelle `CD 01`, `Disc 2`, `Digital Media 01`, `Cassette 01` e `12 Vinyl 02`, così vengono raggruppate sotto la cartella album invece di essere scambiate per il titolo della release. I suffissi OST/soundtrack, anno e codici di catalogo vengono ignorati solo quando sono decorazioni esplicite del nome cartella. Le cover folder già sane vengono anche controllate per l'embedding: vengono aggiunte solo alle tracce ammesse dal controllo d'identità che non hanno già una cover embedded sopra soglia.

Da v0.180, la coda artwork mette davanti gli album senza copertina con `MUSICBRAINZ_ALBUMTYPE` assente, non valido o incoerente/non canonico tra tracce; anche la priorità del passaggio album type ignora eventuali `artist.jpg` nella cartella album; la fase album type ordina a sua volta prima gli album con tipo mancante/incoerente e, a parità, quelli senza cover. La cache artwork v11 riprova una volta i vecchi risultati negativi dopo questa correzione di identità; le nuove ricerche negative vengono ritentate dopo 7 giorni per default.

Le fonti online hanno circuit breaker indipendenti per MusicBrainz, Cover Art Archive, Apple/iTunes, Deezer, TheAudioDB, Wikimedia Commons e Google Images. Un `503` o una connessione rifiutata non interrompe gli altri cataloghi; gli errori temporanei non vengono inseriti nella cache `not_found`. Corretto in v0.181 il filtro del downloader che rifiutava le immagini dei due cataloghi aggiuntivi: ora sono accettati HTTPS soltanto da domini Apple, Deezer, TheAudioDB e Wikimedia previsti, anche dopo i redirect. TheAudioDB usa il key pubblico di test e viene interrogato al massimo una volta ogni 2,1 secondi; Wikimedia Commons viene interrogata a intervalli di almeno 1,1 secondi per ridurre i 429. Se i cataloghi non sono sufficienti a formare una coppia visivamente concorde, l'album resta senza cover automatica e viene riprovato secondo la cache/cursore.

Quando i cataloghi non trovano una cover valida, `MISSING_ARTWORK_GOOGLE_IMAGES=true` (predefinito) cerca su Google Images con `album_name album cover` e, come seconda query, `artist album_name album cover`. Google è un fallback, non la fonte principale: vengono rifiutati thumbnail, URL non HTTPS/pubblici, immagini non valide, file troppo piccoli e copertine con proporzioni non plausibili. La ricerca parte solo per album con cover mancante o sotto soglia.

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

La pipeline esegue automaticamente `date_heal` e `album_type_sync` su tutti gli album logici della libreria. `date_heal` cerca la prima pubblicazione Official in MusicBrainz quando manca `ORIGINALDATE` su almeno una traccia; usa i gruppi album e tratta CD1/CD2 come un'unica pubblicazione. Quando trova una data verificata, aggiorna i campi data gestiti dallo script su tutte le tracce. Non usa l'anno della cartella o una data di ristampa come prova della prima pubblicazione. Anche `album_type_sync` può interrogare MusicBrainz, ma soltanto per gli album privi di qualsiasi tipo valido nei tag locali.

`album_type_sync` legge prima i valori `MUSICBRAINZ_ALBUMTYPE` già presenti sulle tracce e sceglie un unico tipo con priorità `collection` (Compilation) > `soundtrack` > `live` > `remix` > `mixtape` > altri tipi validi > `single` > `ep` > `album`. Se nessuna traccia ha un tipo valido, risolve i primary/secondary type del release-group MusicBrainz via MBID o ricerca esatta artista+titolo; se MusicBrainz non risponde o non trova un match, usa Deezer + TheAudioDB e scrive soltanto quando i due cataloghi concordano. Non deduce `album`, `single` o `ep` dal numero di tracce. I frammenti non validi/corrotti (per esempio `a` o `e`) vengono rimossi. Se nessuna fonte conferma il tipo, il log separa gli album `pending`, `deferred` e `ambiguous`. Le cartelle multi-disco condividono lo stesso tipo. Gli album con tipo mancante/incoerente vengono elaborati per primi; tra questi, vengono prima quelli senza artwork.

Per l'artwork, `MISSING_ARTWORK_MUSICBRAINZ_TIMEOUT` controlla separatamente le query MusicBrainz e le immagini Cover Art Archive (predefinito 60s); `MISSING_ARTWORK_REQUEST_TIMEOUT` resta il timeout degli altri cataloghi (predefinito 15s). Le fonti per le nuove copertine sono Apple/iTunes, Deezer, TheAudioDB e Wikimedia Commons; le immagini da cataloghi indipendenti devono concordare visivamente. Cover Art Archive/MusicBrainz vengono usati quando sono disponibili MBID affidabili. Queste fonti non richiedono API a pagamento o credenziali Spotify. Google Images resta solo una proposta di revisione, non conta come secondo catalogo indipendente.

MusicBrainz può restituire `429`, `503` o errori di rete: in questo caso soltanto `date_heal` mette in pausa la ricerca delle date e riprende da checkpoint/cursore. `album_type_sync` continua comunque: conserva la priorità dei tag locali e usa i due cataloghi gratuiti come fallback soltanto sugli album senza tipo. `--metadata-exhaustive` esegue queste due attività senza la pipeline playlist: date via MusicBrainz e tipi da tag/cataloghi gratuiti. Non usare `--sync-only` per questo lavoro: la modalità quotidiana leggera salta intenzionalmente la manutenzione di date e tipi.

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

Le regole hanno scopi distinti: `ARTIST_CANONICAL_NAMES` decide la grafia tag, `NAME_TRANSLATIONS` / `NAME_FIXES` forniscono alias per ricerca e matching, `ARTIST_GROUPS` dichiara equivalenze bidirezionali e `ALIASES` collega una grafia Spotify a quella locale in una sola direzione.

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
