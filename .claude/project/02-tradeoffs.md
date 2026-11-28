# Paghi Tu — Decisioni & trade-off (ADR)

> Ogni decisione non ovvia va registrata qui con un ID `D-00X`. Le decisioni aperte in fondo.
> Le decisioni D-001…D-010 sono proposte uscite dalla ricerca del 2026-10-20 (sintesi: `research/2026-10-20.sintesi-e-verifica-incrociata.md`). Nessuna è adottata finché il titolare non la conferma. D-011 è una scelta di sviluppo, anch'essa da confermare.

## Registro decisioni

### D-001 — Una sola fonte di verità per ogni grandezza e periodo
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** per la stessa grandezza esistono più fonti con valori diversi (ISTAT, Eurostat, Banca d'Italia, FMI, AMECO, OCPI). Se il sito mescola fonti senza regola, le serie hanno salti non spiegati e i numeri diventano contestabili.
- **Opzioni:** A) una fonte di verità per grandezza e periodo, le altre come controllo; B) mostrare tutte le fonti affiancate; C) media o serie "nostra" ricostruita.
- **Scelta:** A, con questa tabella:
  - spesa del bilancio dello Stato 2011–oggi: RGS/BDAP; 1966–2004: rendiconti RGS digitalizzati; 2005–2010: rendiconti sul sito RGS;
  - conti delle AP 1995–oggi: ISTAT (Eurostat come controllo); 1980–1994: ISTAT, Sommario di statistiche storiche;
  - debito delle AP: Banca d'Italia (TCCE0200);
  - PIL: ISTAT dal 1995, Banca d'Italia NA150 1946–1994 raccordato;
  - popolazione: ISTAT dal 1952, NA150 1946–1951; prezzi: FOI ISTAT;
  - governi e legislature: dati.camera.it; testi e identificativi degli atti: Normattiva;
  - stime di costo ex ante: relazioni tecniche; consuntivi: INPS, Dipartimento Finanze, ENEA, Corte dei conti, UPB.
- **Motivo:** serie coerenti e citabili; ogni scostamento fra fonti si mostra come controllo, non come dato.
- **Conseguenze:** la tabella va mantenuta nel registro Fonti; FMI, AMECO, OCPI ed Eurostat servono solo per controlli automatici e link; il cambio di fonte di verità è una decisione nuova da registrare.
- **Data:** 2026-10-20

### D-002 — Normalizzazione di default: % del PIL nominale dello stesso anno
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** confrontare importi dal 1946 a oggi richiede una normalizzazione. Gli euro costanti dipendono dall'indice scelto; il FOI misura i prezzi delle famiglie, non quelli dello Stato, e ISTAT pubblica i coefficienti "per sole finalità di analisi storica".
- **Opzioni:** A) % del PIL di default; B) euro costanti FOI di default; C) valori nominali di default.
- **Scelta:** A. Sempre visibili anche il valore originale (lire o euro) e gli euro nominali a 1936,27 lire per euro; euro costanti FOI e pro capite selezionabili; deflatore del PIL solo come opzione avanzata.
- **Motivo:** la % del PIL non dipende dall'indice dei prezzi e misura il peso sull'economia. Il raccordo NA150 → ISTAT 2026M9 (×1,005622) è piccolo e dichiarato.
- **Conseguenze:** le grandezze derivate si ricalcolano in build da serie versionate; disclaimer obbligatori in pagina; il raccordo si pubblica come colonna separata (condizioni Banca d'Italia).
- **Data:** 2026-10-20

### D-003 — Pipeline a snapshot immutabili e sito statico
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** le fonti cambiano URL e nomi di file, rivedono i dati (edizioni ISTAT), sono a volte irraggiungibili (ISTAT, senato.it) o hanno API intermittenti (BDAP). Un sito che interroga le fonti dal vivo sarebbe fragile e non riproducibile.
- **Opzioni:** A) ingestione in snapshot immutabili (file grezzo + hash + data) e build statico Next.js; B) API live con cache; C) database aggiornato a mano.
- **Scelta:** A. Discovery dalle pagine indice, scaricamento con retry e backoff, catena di riserva (BDAP: dump con id del dataset → OData → dati.gov.it → manuale), validazione, normalizzazione in build, pubblicazione statica.
- **Motivo:** ogni numero è riproducibile e citabile con la sua versione; nessuna dipendenza a runtime dalle fonti; costi e superficie d'attacco bassi.
- **Conseguenze:** l'archivio grezzo sta fuori dal repo dell'app (il solo CSV Italia Domani pesa 111 MB); servono test di non regressione sui valori chiave; dove conservare l'archivio è OA-7.
- **Data:** 2026-10-20

### D-004 — Limite globale delle richieste per IP verso ogni fonte
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** ISTAT ammette 5 richieste al minuto per IP e blocca per 1–2 giorni chi supera il limite; in questa ricerca due verificatori sono stati bloccati. L'FMI vieta lo scaricamento automatico massivo senza permesso.
- **Opzioni:** A) limitatore globale per fonte e per IP, condiviso fra tutti i job; B) limite per singolo script; C) nessun limite.
- **Scelta:** A. Per ISTAT al massimo 4 richieste al minuto, coda unica, nessun job parallelo; per le fonti con divieto di scaricamento massivo (FMI) nessun job automatico senza permesso.
- **Motivo:** un blocco ISTAT ferma l'aggiornamento di conti AP, PIL e popolazione per giorni.
- **Conseguenze:** l'ingestione è lenta ma prevedibile; il runner CI condiviso (IP variabili e condivisi) può non essere adatto; la scelta del runner è OA-8.
- **Data:** 2026-10-20

### D-005 — Archiviazione delle fonti: Wayback più hash
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** le citazioni (programmi elettorali, dichiarazioni, note di terzi) devono restare verificabili anche se la pagina cambia o sparisce.
- **Opzioni:** A) SHA-256 del file scaricato più richiesta di snapshot Wayback (Save Page Now) e, se fallisce, archive.today; B) solo copia locale; C) solo link.
- **Scelta:** A. La copia locale resta privata quando la licenza non ne permette la ridistribuzione.
- **Motivo:** prova indipendente da terzi e controllo di integrità senza ridistribuire contenuti protetti.
- **Conseguenze:** ogni Snapshot ha `hash_sha256` e `url_wayback`; servono limiti di frequenza anche verso Internet Archive.
- **Data:** 2026-10-20

### D-006 — Nessun commento, sondaggio o classifica al lancio
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** i commenti espongono a responsabilità per contenuti di terzi (Cass. 12546/2019, DSA) e richiedono moderazione; sondaggi e classifiche fra partiti rischiano di violare la par condicio (art. 8 L. 28/2000) e di far sembrare il progetto schierato.
- **Opzioni:** A) nessuna interazione pubblica, solo un modulo privato di segnalazione; B) commenti moderati; C) commenti e voti liberi.
- **Scelta:** A, con congelamento dei contenuti nuovi su promesse e partiti nei 15 giorni prima di ogni voto.
- **Motivo:** rischio legale e reputazionale minimo; coerente con EFCSN/IFCN.
- **Conseguenze:** analytics senza cookie; registro pubblico delle correzioni e diritto di replica; con il possibile voto anticipato ad aprile 2027 il calendario di congelamento va fissato quando il voto viene convocato.
- **Data:** 2026-10-20

### D-007 — Schema "Misura" multi-atto e multi-governo
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** l'errore più frequente nelle verifiche è stato attribuire una misura o una legge a un solo governo (Superbonus tutto al Conte II, ICI tutta al Berlusconi IV, leggi di bilancio 1963-64 e 1970). In 14 esercizi il governo che propone la legge di bilancio non è quello che la promulga.
- **Opzioni:** A) Misura con più atti, ciascuno con governo, relazione e quota d'onere; B) un solo governo per Misura; C) nessuna attribuzione.
- **Scelta:** A. Tre relazioni legge–governo (proponente, approvazione, gestione), quota d'onere da relazione tecnica per ogni atto, costo dell'intero programma mai attribuito a una singola promessa, scostamento percentuale solo su basi omogenee.
- **Motivo:** attribuzione calcolata dagli atti e verificabile, non scritta a mano.
- **Conseguenze:** chiave del governo = URI Camera; la UI deve scegliere quale relazione mostrare di default (OA-9).
- **Data:** 2026-10-20

### D-008 — Licenza dei dati del progetto per dataset
- **Stato:** PROPOSTA — da confermare con il titolare (e con l'avvocato)
- **Contesto:** la nota legale proponeva CC BY 4.0 per tutti i dati, ma dati.camera.it e Wikipedia sono CC BY-SA 4.0 (share-alike), il Manifesto Project vieta la ridistribuzione senza permesso, la Banca d'Italia chiede di non modificare i dati, l'FMI richiede permesso per l'uso commerciale, la licenza BDAP è contraddittoria.
- **Opzioni:** A) licenza per dataset; B) CC BY-SA 4.0 per tutto; C) CC BY 4.0 per tutto, escludendo i dati share-alike.
- **Scelta:** A. CC BY 4.0 per i dataset nostri o derivati da fonti CC BY, IODL o CC0; CC BY-SA 4.0 per i dataset che incorporano dati Camera (governi, legislature, membri); niente ridistribuzione per Manifesto e FMI senza permesso; valori Banca d'Italia intatti, trasformazioni in colonne separate.
- **Motivo:** è l'unica opzione compatibile con tutte le fonti trovate; B obbligherebbe al share-alike anche dove non serve, C escluderebbe l'anagrafica dei governi.
- **Conseguenze:** `DATA_LICENSE` per dataset e file `ATTRIBUTIONS` generato dal registro Fonti; l'importazione si blocca se il permesso necessario manca. La licenza del codice è OA-4.
- **Data:** 2026-10-20

### D-009 — Copertura dell'MVP
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** l'affidabilità dei dati varia molto per periodo: alta dal 2011, bassa o assente prima del 1965 per spesa, conti AP, promesse e costi.
- **Opzioni:** A) MVP 2011–oggi completo più serie lunghe dove sono affidabili; B) 1946–oggi da subito su tutto; C) solo il governo in carica.
- **Scelta:** A:
  - spesa dello Stato 2011–oggi (BDAP);
  - conti AP 1995–oggi (ISTAT);
  - debito e % del PIL dal 1946;
  - governi, legislature e leggi di bilancio 1946–oggi;
  - 10 misure di caso studio;
  - promesse 2018 e 2022, con solo lo stato di processo per il governo in carica.
- **Motivo:** si pubblica solo ciò che ha passato la doppia verifica; il resto entra per fasi (2013 e 1995–2010; 1965–1994; 1946–1964).
- **Conseguenze:** la pagina di metodo dichiara le lacune per periodo; l'MVP dipende dalle risposte di RGS (licenza BDAP) e Banca d'Italia, e dalla verifica ISTAT pendente.
- **Data:** 2026-10-20

### D-010 — Doppia verifica obbligatoria prima della pubblicazione
- **Stato:** PROPOSTA — da confermare con il titolare
- **Contesto:** la verifica a tre livelli ha trovato errori sostanziali anche dopo la prima stesura (attribuzioni di governo, cifre da stampa, finanziatori di terzi), e un errore del verificatore stesso (OCPI).
- **Opzioni:** A) ogni numero, attribuzione e citazione verificato da una seconda persona sulla fonte primaria, con regola di risoluzione dei disaccordi; B) verifica a campione; C) solo controlli automatici.
- **Scelta:** A, più controlli automatici sui CSV (chiavi, date nel mandato, somme, unità) e controllo di simmetria fra forze politiche.
- **Motivo:** per un sito sulla spesa pubblica e sulle promesse, un errore di attribuzione è anche un rischio di neutralità e di diffamazione.
- **Conseguenze:** stato di verifica per ogni record (V1, V2, NV, verificato da, data); niente pubblicazione da sola fonte secondaria.
- **Data:** 2026-10-20

### D-011 — Palette senza colori di partito
- **Stato:** APPLICATA nello sviluppo — da confermare con il titolare
- **Contesto:** in Italia rosso, blu, azzurro, verde, giallo, arancione-viola e tricolore sono associati a partiti o coalizioni. Un colore di accento può far sembrare il sito vicino a una parte.
- **Opzioni:** A) palette neutra carta/inchiostro con un solo accento; B) colori diversi per partito (come i siti di risultati elettorali); C) nessun colore.
- **Scelta:** A. Carta e inchiostro, accento arancione bruciato (#c2410c, tema scuro #fb923c) usato solo per azioni e stato "in verifica"; nessun colore associato a un partito nelle schede, nei grafici o nei badge. Livelli di verifica (grigio V1, ambra V2, rosso NV) distinti anche da etichetta testuale: descrivono solo lo stato del dato e valgono uguali per ogni partito.
- **Motivo:** nessun partito deve poter leggere un'affinità cromatica; il colore non deve trasmettere giudizi (niente rosso/verde per "male/bene").
- **Conseguenze:** i grafici per partito useranno una scala neutra di grigi con etichette dirette, non legende colorate; nuovi colori solo con voce in questo registro.
- **Data:** 2026-10-20

### D-012 — Gli atti parlamentari non sono promesse elettorali
- **Stato:** IN PARTE SUPERATA da D-015 (scelta S1 del titolare, 2026-10-21). Gli atti parlamentari con contenuto di policy, di maggioranza e di opposizione, restano nel catalogo con l'etichetta di veicolo e orizzonte. Resta applicata a tutti i gruppi, da confermare, la regola di perimetro qui sotto (atti procedurali, impegni non di policy, doppioni, testi fuori periodo).
- **Contesto:** 13 righe del gruppo B venivano dalla risoluzione unitaria 6-00294 (PD, M5S, AVS, IV, +Europa), che impegna il Governo in carica ed è stata preclusa senza voto il 13/10/2026. Lo stesso censimento escludeva per questo motivo altre proposte rivolte al Governo.
- **Scelta proposta:** risoluzioni, mozioni ed emendamenti, di maggioranza o di opposizione, vanno in una categoria a parte ("atto parlamentare"), collegabile ai partiti firmatari; diventano promesse solo se ripresi in un programma o in una dichiarazione per le politiche.
- **Da decidere insieme:** la regola gemella per le proposte dei partiti di maggioranza sulla legge di bilancio 2027 (gruppo A, campo `orizzonte` proposto). Le due regole vanno approvate insieme perché valgano uguali per maggioranza e opposizione.
- **Regola di perimetro applicata dalla verifica L2 del gruppo C (2026-10-21), da estendere a tutti i gruppi:**
  - restano le richieste al governo in carica solo se hanno un contenuto di policy, presentato dal partito come proposta propria;
  - escono gli atti procedurali (per esempio "portare in Parlamento il ddl X"), gli impegni non di policy (candidature, liste, alleanze, ruoli personali), gli atti personali nella legislatura in corso, gli appelli con raccolta firme limitati alla legislatura in corso e i doppioni;
  - escono i testi ripubblicati nel periodo ma scritti prima (data della prima pubblicazione fuori periodo).
- **Data:** 2026-10-20

### D-013 — Pubblicazione delle promesse tutta insieme, dopo il controllo di simmetria
- **Stato:** APPLICATA nello sviluppo — da confermare con il titolare
- **Scelta:** l'import valida e conta tutte le righe, ma pubblica solo i gruppi elencati in `PUBLISHED_PROMISE_GROUPS` (oggi nessuno). Un gruppo entra quando tutti e tre hanno passato la verifica L2 e il controllo di simmetria. Restano fuori le righe "DA RIMUOVERE", "NON VERIFICABILE", "NUOVA" e quelle "con riserva" (per esempio il discorso di Schlein del 18/10, da confrontare con il video).
- **Motivo:** pubblicare un partito prima degli altri, o con standard diversi, sarebbe di per sé una scelta di parte.
- **Data:** 2026-10-20
- **Trappole del golden set (titolare, 2026-10-28):** le quattro trappole MAN-TRAP-04, MAN-PAR-08, MAN-OUT-03 e MAN-OUT-07 restano e si bilanciano con quattro casi speculari con la stessa formulazione: MAN-TRAP-05 e MAN-OUT-08 sul governo Conte II, MAN-PAR-11 sulle promesse del PD, MAN-OUT-09 contro Fratelli d'Italia. Esito atteso: astensione.
- **Modifica del 2026-10-22 (titolare):** le esecuzioni del 21 e 22 ottobre si sono fermate perché alcuni siti
  rispondono con un blocco anti-bot e due formazioni non hanno un canale ufficiale leggibile. Da ora un partito
  **tecnicamente** non leggibile, dopo i canali alternativi del runbook, non blocca gli altri: si pubblicano i partiti
  controllati e /promesse dice quali canali non si leggono e da quando (`data/canali-non-leggibili.json`). Dopo 3
  esecuzioni di fila la segnalazione chiede un controllo a mano. Un partito saltato per errore blocca ancora tutti.
  Le protezioni anti-bot non si aggirano.

### D-014 — Lo scostamento si mostra solo con omogeneità dichiarata
- **Stato:** APPLICATA nello sviluppo — da confermare con il titolare (proposta della nota `research/2026-10-20.costo-delle-misure-previsto-vs-consuntivo.md`)
- **Scelta:** ogni confronto previsto/consuntivo ha `omogeneita` (omogeneo, parzialmente omogeneo, non omogeneo), `confidenza` A–D e `tipoOnere` (stima o tetto), assegnati nell'import (`COMPARISONS` in `scripts/data/import-research.ts`) dalle note di metodo verificate. Lo scostamento è sempre calcolato (consuntivo meno previsto), mai inserito a mano; con basi non omogenee non si calcola. Si dichiara se l'ha calcolato la fonte (oggi solo UPB su Quota 100 2019-21) o Paghi Tu.
- **Motivo:** senza questa regola il sito suggerirebbe "risparmi" o "sforamenti" impropri (tetti di spesa RdC e ADI; Superbonus con onere potenziale ENEA contro effetti sui saldi).
- **Data:** 2026-10-21

### D-015 — Orizzonte e veicolo come colonne, non come cancellazioni
- **Stato:** DECISA dal titolare il 2026-10-21: scenario **S1**. Il catalogo contiene tutte le righe valide, con `orizzonte` e `veicolo` mostrati su ogni promessa; nessun registro separato. Nell'import: `PROMISE_SCOPE_RULE = "tutte"` (controllo di simmetria, `research/2026-10-21.controllo-simmetria-promesse.md`).
- **Contesto:** R-ORIZZONTE (gruppo A) e D-012 (gruppi B e C) toglievano dal catalogo, con formulazioni diverse, le proposte legate alla legislatura in corso. A ne marcava 40 righe, B le 13 della risoluzione CSX, C ne teneva alcune.
- **Scelta proposta:**
  - ogni riga dei tre CSV ha `orizzonte` (prossima_legislatura, legislatura_in_corso, non_specificato) e `veicolo` (10 valori), assegnati dal testo con gli stessi criteri per tutti;
  - nei casi dubbi vale `non_specificato`, con la motivazione in nota;
  - lo stato_verifica non decide più il perimetro («PERIMETRO: orizzonte/veicolo (vedi colonne)»);
  - il titolare sceglie fra S1 (tutte le righe valide, 206) e S2 (fuori legislatura_in_corso, 137), oppure una variante (fuori risoluzioni ed emendamenti, 189).
- **Conseguenze:** l'import oggi conta S1. Quando la scelta sarà fatta, il filtro va applicato in `scripts/data/import-research.ts`, insieme a D-012 e R-ORIZZONTE.
- **Data:** 2026-10-21

### D-016 — Conti pubblici da Eurostat e Banca d'Italia, con controlli incrociati automatici
- **Stato:** applicata il 2026-10-21 (pagina `/spesa`, home, conti per governo).
- **Contesto:** il sito deve rispondere a «quanto spendiamo», con numeri che una routine possa aggiornare da sola.
- **Scelta:**
  - spesa, entrate, saldo e interessi delle amministrazioni pubbliche (S13) da Eurostat `gov_10a_main`, spesa per funzione da `gov_10a_exp` (COFOG), debito/PIL da `gov_10dd_edpt1`; debito lordo mensile dal 1861 da Banca d'Italia, tavola TCCE0325;
  - unità `MIO_NAC` e non `MIO_EUR` (prima del 1999 `MIO_EUR` usa i cambi ECU dell'anno: vedi `07-bad-practices.md`);
  - le cifre per residente dividono per la popolazione media dell'anno (media fra due 1° gennaio); sono medie, e la pagina lo dice;
  - copie grezze in `data/raw/` con manifest (URL, data, sha256); `build-public-finance.ts` fa 5 controlli incrociati (somma COFOG, spesa nelle due tavole, identità del saldo, debito Banca d'Italia contro Eurostat, % PIL contro PIL ISTAT) e si ferma se uno fallisce;
  - livello V1: fonte primaria più controlli fra fonti indipendenti; in più una verifica L2 a campione (`research/2026-10-21.verifica-l2-finanza-pubblica.md`);
  - prima del 1995 il debito/PIL è un nostro calcolo (debito di dicembre / PIL della serie) ed è etichettato così.
  - il flag Eurostat «b» (rottura di serie, oggi nel 2010 per la revisione ISTAT 2026) si salva per anno e la pagina lo segnala; il debito dei mesi dopo l'ultimo dicembre notificato è «dato provvisorio».
  - verifica L2 del 2026-10-21: tutti i numeri confermati su JSON-stat e sul PDF Banca d'Italia del 15/10/2026; corretti 7 testi (perimetro, rapporto col PIL, disavanzo, etichetta pensioni).
- **Conseguenze:** nessun numero di spesa scritto a mano nelle pagine; il debito per governo usa l'ultima fine mese prima dell'insediamento e l'ultima prima della chiusura (nessun mese contato due volte), con l'avvertenza che non attribuisce cause.
- **Data:** 2026-10-21

### D-017 — Archivio con ricerca su indice statico
- **Stato:** applicata il 2026-10-21 (`/archivio`).
- **Scelta:** un indice JSON (`/archivio/indice.json`) prerenderizzato in build da tutti i dataset; la ricerca gira nel browser (parole tutte presenti, senza accenti, più recenti prima), con filtri per tipo e partito e la ricerca nell'URL. Nessun servizio di ricerca esterno, nessun dato dell'utente salvato.
- **Conseguenze:** l'indice si rigenera a ogni build, quindi ogni aggiornamento della routine lo aggiorna da solo. Se l'indice supera qualche MB si passa a un indice per tipo o a una libreria di ricerca full-text.
- **Data:** 2026-10-21

### D-018 — Routine su cloud per l'aggiornamento automatico
- **Stato:** decisa dal titolare il 2026-10-21; routine creata il 2026-10-21 e **spenta** finché non c'è il suo ambiente cloud con i segreti.
- **Contesto:** il titolare vuole una routine su cloud che aggiorni dati e fonti in autonomia, con agenti verificatori.
- **Decisioni del titolare (2026-10-21):** esecuzione **ogni giorno**; modifiche **pubblicate subito, ma solo dopo la conferma di un secondo agente AI** che non le ha scritte e le ricontrolla sulle fonti (`CONFERMATO` / `RESPINTO`), senza PR da approvare a mano; **segnalazioni via email con Resend** (`scripts/notify.ts`, scheda `integrations/resend.md`), con destinatario, mittente e chiave solo nei segreti della routine perché il repo è pubblico.
- **Scelta:** due binari, perché hanno rischi diversi.
  1. **Dati numerici da API ufficiali** (Eurostat, Banca d'Italia; poi RGS e ISTAT): `npm run data:update`, test, build. Se tutti i controlli incrociati passano, commit e deploy in automatico; se un controllo fallisce, niente pubblicazione e una segnalazione.
  2. **Contenuti editoriali** (promesse, misure, governi): agenti di ricerca → verificatore L2 indipendente → controllo di simmetria fra partiti → import. Va online solo ciò che passa tutti i cancelli, tutti i partiti insieme (D-013); ogni modifica resta nel registro delle correzioni.
  - Vincoli fissi: un solo processo che interroga ISTAT; niente Save Page Now o scritture su servizi esterni oltre al repo, a Vercel e a Resend; niente aggiramento di blocchi; **nei 15 giorni prima di un voto la routine non pubblica contenuti nuovi su partiti e promesse** (regola in `/metodo`).
- **Runbook:** `.claude/routines/aggiornamento-dati.md` (istruzioni passo per passo per l'agente schedulato).
- **Attivazione (2026-10-21):**
  - il titolare ha scelto di far girare la routine **sull'account di sviluppo**, non su un account separato;
  - ogni giorno alle 06:00 UTC (07:00 con l'ora solare, 08:00 con l'ora legale), modello Opus 5.5, nessun connettore: solo il repo, la shell, la ricerca web e i subagenti per il verificatore. **Modifica del titolare (2026-10-31):** la routine gira ogni 3 giorni, sempre alle 06:00 UTC (cron `0 6 */3 * *`, cioè i giorni 1, 4, 7 … 28 e 31 del mese: a cavallo di fine mese il passo si accorcia a 1 o 2 giorni);
  - ambiente cloud dedicato, perché i segreti di un ambiente sono visibili a ogni sessione che lo usa; serve accesso di rete completo (Eurostat, Banca d'Italia, ISTAT, Resend, Vercel);
  - il deploy usa `VERCEL_TOKEN` con `VERCEL_ORG_ID` e `VERCEL_PROJECT_ID`, perché sul cloud non c'è il login della CLI. **Aggiornamento 2026-10-24:** il repo è collegato a Vercel e ogni push su `main` va in produzione da solo; la routine aspetta il deploy del commit e usa il token solo di riserva;
  - `npm run check:pages` controlla il testo visibile delle pagine generate: nessun «NaN», «undefined», «Infinity», nessuna nota interna fuori dai pannelli chiusi.
- **Data:** 2026-10-21

### D-019 — Decisioni del titolare su promesse, archivi e debito per governo
- **Stato:** applicata il 2026-10-21, salvo dove indicato.
- **Scelte:**
  - **Interviste pubblicate da una testata = fonte primaria (V1)**, se la citazione è verificata sul testo. Applicata in `import-research.ts` (`interviewAsPrimary`). Restano V2 `C27-NM-012` (ruolo di partito preso da fonti secondarie) e `C27-FI-009` (pagina originale letta solo nella copia Wayback). Discorsi riportati e video restano V2: la decisione riguarda le interviste. Vale anche il testo integrale ripubblicato su un canale del dichiarante (esteri.it, sito del partito o personale). Il verificatore ha trovato `C27-FI-013` classificata per errore come intervista (è una dichiarazione alla Camera riportata da HDmotori): corretta in «discorso», resta V2. Promosse 23 righe.
  - **Nessun tetto di righe per partito:** ogni misura di un pacchetto è una riga (Azione 40, +Europa 18 restano così). Il numero di righe non misura quanto propone un partito, e la pagina lo dice.
  - **C27-LEGA-024:** il titolare non ha una preferenza. Scelta di Paghi Tu: reintegrare l'inciso «(in particolare stranieri o di seconda generazione)» e tagliare invece l'attacco «Poi,» e l'esempio finale. Regola generale: un taglio «[…]» non toglie mai le parole con cui il proponente descrive un gruppo di persone, perché la dichiarazione risulterebbe diversa da come è stata fatta.
  - **Ogni fonte deve avere una copia d'archivio.** `scripts/data/archive-sources.ts` cerca le copie Wayback esistenti (sola lettura); con `--save` chiederebbe catture nuove (scheda `integrations/internet-archive.md`). Al 2026-10-21: 6 copie esistenti trovate e salvate; le catture nuove restano escluse finché il titolare non autorizza in modo esplicito le scritture verso Internet Archive.
  - **Spesa 1946–1994:** si usa la fonte più attendibile (nota `research/2026-10-21.fonte-spesa-1946-1994.md`, DI-01). Proposta:
    - 1980–1994: ISTAT, *L'Italia in 150 anni*, tavola 12.17 (amministrazioni pubbliche, SEC95, CC BY 4.0), con rottura di serie dichiarata sul 1995 (scarto con Eurostat sulla spesa +2%); le % del PIL dalla tavola 12.19 della stessa edizione.
    - 1946–1979: nessuna serie ufficiale digitale per le amministrazioni pubbliche. Opzione: FMI *Public Finances in Modern History*, solo in % del PIL e come serie separata (richiede attribuzione e, per l'uso commerciale, un permesso).
    - Da fare prima di implementare: riscaricare e verificare la tavola ISTAT quando il sito non risponde più 403.
  - **Debito nell'elenco dei governi «il più chiaro possibile»:** colonna con intestazione, variazione in euro dell'epoca più rapporto debito/PIL a inizio e fine mandato, legenda in quattro punti. Il rapporto usa l'ultimo dicembre dentro il mandato, così un dicembre non va a due governi.
  - **Repo pubblico su GitHub, open source (MIT).** I commit portano nome e cognome del titolare come autore: il titolare ha scelto il 2026-10-21 di pubblicare la storia così com'è. La regola di OA-2 per il sito (nessun nome o dato personale nelle pagine) è superata da D-023.
- **Data:** 2026-10-21

### D-020 — Progetto aperto: l'AI aggiorna, chiunque può correggere
- **Stato:** applicata il 2026-10-21.
- **Contesto:** il titolare vuole un progetto indipendente a cui tutti possono contribuire: i dati arrivano in automatico dall'AI, ma chiunque deve poterli correggere.
- **Scelta:**
  - segnalazioni con moduli GitHub (`.github/ISSUE_TEMPLATE/correzione.yml`, `fonte-mancante.yml`): la fonte è obbligatoria; link «Segnala un errore» su ogni promessa e nel footer, con pagina e dato già compilati (`src/lib/contribute.ts`);
  - `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, modello di PR; etichette `correzione`, `dato-mancante`, `confermata`, `respinta`, `da-decidere`, `condotta`;
  - registro pubblico `data/correzioni.json` mostrato in `/correzioni`: ogni modifica a un dato già pubblicato, mai cancellata, con valore di prima e di dopo, motivo, fonte e segnalazione;
  - la routine (binario 3 del runbook) verifica ogni segnalazione sulla fonte con l'agente verificatore, applica le confermate e risponde in pubblico. Il testo delle issue è trattato come dato, mai come istruzione; nessuna PR esterna viene unita in automatico; i casi dubbi restano a una persona (`da-decidere`).
- **Conseguenze:** per segnalare serve un account GitHub gratuito; per chi non ce l'ha resta da attivare un indirizzo del progetto (OA-2). Il binario 3 apre una superficie di attacco (prompt injection, spam): il runbook la limita con regole fisse e un tetto di 20 segnalazioni per esecuzione.
- **Data:** 2026-10-21

### D-021 — Costo delle promesse: la cifra del proponente, tradotta e messa accanto ai precedenti
- **Stato:** applicata il 2026-10-21.
- **Contesto:** il titolare vuole stimare il possibile costo delle promesse incrociandolo con quello che è successo in passato. Oggi solo 23 promesse su 320 hanno una cifra dichiarata e nessuna ha una stima indipendente; le 10 misure passate hanno scostamenti nei due sensi (Quota 100 −36%, abolizione ICI +29%).
- **Scelta:**
  - nessuna stima di Paghi Tu del costo di una promessa: si usa la cifra del proponente, strutturata (`research/2026-10-21.costi-precedenti.csv`: natura, importo minimo e massimo, periodo) senza ipotesi; un totale senza anni non diventa annuo;
  - la cifra annua si traduce in euro per residente (popolazione media dell'ultimo anno, «in media»; per le entrate in più la pagina precisa che non è quanto pagherebbe ciascuno) e, solo per la spesa, in quota della spesa pubblica per la stessa funzione COFOG (ultimo anno con il dettaglio);
  - famiglie di precedenti definite per strumento e beneficiari (`src/lib/domain/promise-cost.ts`), assegnate da due codificatori indipendenti (codifiche A e B nella stessa cartella): 23 costi concordi, 3 famiglie discordi lasciate vuote, 5 righe con precedenti;
  - il calcolo «se andasse come quelle misure» applica lo scostamento minimo e massimo dei soli confronti `stima` con basi omogenee o in parte omogenee; etichettato come calcolo, non previsione;
  - nessuna somma dei costi per partito.
- **Conseguenze:** la sezione cresce con le stime indipendenti (UPB, Osservatorio CPI) e con nuove misure in `/misure`; la routine deve codificare due volte le righe nuove con lo stesso schema.
- **Data:** 2026-10-21

### D-022 — Dati 2026: trimestri Eurostat e confronto con l'Europa
- **Stato:** applicata il 2026-10-21 (home, `/spesa`).
- **Contesto:** il proprietario chiedeva dati più recenti del 2024. La spesa per funzione 2025 esce solo a febbraio; i conti annuali arrivano al 2025.
- **Scelta:**
  - trimestri non destagionalizzati da `gov_10q_ggnfa` (dal 2019): si confronta solo un periodo con lo stesso periodo dell'anno prima, perché la spesa si concentra a fine anno; la home mostra il primo semestre 2026 contro il primo semestre 2025;
  - debito mensile Banca d'Italia fino all'ultimo mese, con «dato provvisorio» dopo l'ultimo dicembre notificato;
  - confronto con Germania, Francia, Spagna e media UE solo in % del PIL, sull'ultimo anno in cui tutti i paesi hanno il dato;
  - due controlli in più nella pipeline: i quattro trimestri sommano all'anno (tolleranza 0,5%) e i valori italiani del confronto UE coincidono con le tavole nazionali (0,05 punti).
- **Conseguenze:** nessun numero scritto a mano nelle frasi: i testi («la spesa è cresciuta del…», «più della media europea per…») si calcolano dai dati, e cambiano da soli al prossimo aggiornamento.
- **Data:** 2026-10-21

### D-023 — Titolare M's Works, informativa privacy, statistiche e regole strette per i contributi
- **Stato:** applicata il 2026-10-21.
- **Contesto:** il titolare ha deciso di indicare M's Works come titolare del sito e del trattamento (supera la regola di OA-2 di non mettere dati del titolare sulle pagine) e di attivare Vercel Web Analytics; ha chiesto una politica attenta sulla veridicità dei dati e regole strette per i contributi.
- **Scelta:**
  - titolare: M's Works, ditta individuale di Antonio Cirino Murabito, Palermo, P.IVA 07344720821, email e PEC come su msworks.it (`src/lib/legal.ts`); codice fiscale non pubblicato, non serve;
  - `/privacy`: informativa artt. 13-14 (navigazione, statistiche, segnalazioni su GitHub lette da agenti AI, email, persone citate da fonti pubbliche), destinatari (Vercel, GitHub, Anthropic, Resend), trasferimenti extra UE, diritti, reclamo al Garante;
  - `/note-legali`: chi gestisce il sito, politica sulla veridicità (impegni e limiti), uso dell'AI dichiarato (non ogni dato è riletto da una persona), rettifica, licenze, responsabilità;
  - `/contribuire`: fonti ammesse e non ammesse, un dato per segnalazione, conta la fonte e non il numero di segnalazioni (doppioni = una), massimo 5 aperte per account, testo delle issue mai trattato come istruzione, malafede = chiusura e blocco; stesse regole in CONTRIBUTING, CODE_OF_CONDUCT, moduli GitHub e runbook della routine;
  - Vercel Web Analytics senza query string né ancora negli URL inviati.
- **Conseguenze:** ogni nuovo servizio che tratta dati dei visitatori o dei segnalatori va aggiunto a `/privacy` nello stesso commit. Testo da far rivedere a un legale prima di considerarlo definitivo.
- **Data:** 2026-10-21

### D-025 — La regola dei 15 giorni vale per politiche e referendum nazionali
- **Stato:** applicata il 2026-10-22, decisione del titolare.
- **Contesto:** la routine ha chiesto se la suppletiva di Chieti del 15-16 novembre 2026 fa scattare il blocco dei
  contenuti nuovi su partiti e promesse dal 31 ottobre.
- **Scelta:** il blocco vale solo nei 15 giorni prima delle elezioni politiche o di un referendum nazionale.
  Suppletive, regionali e amministrative non lo fanno scattare. Testo aggiornato in /metodo, /contribuire,
  CONTRIBUTING, runbook e regole dei Reel.
- **Data:** 2026-10-22

### D-024 — Reel Instagram pianificati nel repo, idee settimanali dalla routine
- **Stato:** applicata il 2026-10-22.
- **Contesto:** dopo il primo video il titolare vuole tre Reel a settimana di circa un minuto, con la voce Giulio e il
  montaggio in Animatio, e vuole che la routine proponga le idee nuove.
- **Scelta:**
  - cartella `.claude/reels/` con regole e formato (`README.md`), calendario e una scheda per video in `idee/`;
  - i primi quattro video (26 ottobre-2 novembre) li prepara il titolare; altre otto schede restano in riserva;
  - binario 4 della routine: a ogni esecuzione, se restano meno di sei uscite future, aggiunge una settimana di
    idee nate dalle notizie dei giorni prima e spiegate con i numeri del sito (una cifra della notizia solo dalla
    sua fonte primaria); aggiorna le schede non ancora pubblicate quando cambiano i dati; un secondo agente
    controlla le cifre;
  - tono: una domanda per video, ogni cifra spiegata, un fatto che sorprende, voce da racconto (README dei Reel);
  - stesse regole del sito: nessun giudizio, niente video su partiti e promesse nei 15 giorni prima di un voto
    (la regola sui nomi dei partiti è cambiata con D-028).
- **Conseguenze:** il repo è pubblico, quindi anche il piano dei video lo è. Le schede servono da copione, ma il
  giorno del montaggio le cifre vanno ricontrollate sul sito.
- **Data:** 2026-10-22

### D-026 — Golden set dell'agente generato dai dati
- **Stato:** confermata dal titolare il 2026-10-28 (sulla PR #1, con il marcatore del titolare, D-027). L'agente è entrato nel progetto il 2026-10-25, decisione presa insieme da titolare e co-maintainer.
- **Contesto:** l'agente conversazionale su Vertex AI Search va misurato prima di andare online. Il progetto non ha un golden set; i dati del sito sono la fonte del grounding.
- **Scelta:** il set si genera da `data/` con `agent/evals/golden-set.ts` (selezione deterministica e distribuita, valori letti dai record, mai ricopiati), più casi scritti a mano in `casi-manuali.json` per par condicio, fuori scope e trappole. Le promesse si scelgono in ordine alfabetico di sigla, almeno una per partito. La revisione del titolare sta in `revisione.json` e sopravvive alle rigenerazioni.
- **Conseguenze:** dopo una correzione ai dati si rigenera con `npm run evals:build`; il test fallisce se `domande.jsonl` non è allineato. Le soglie al 100% sono state confermate dal titolare il 2026-10-28; la lettura di Giovanni come obiettivo e non condizione di merge resta da confermare con il titolare sulla PR.
- **Casi «con_permesso» (titolare, 2026-10-28):** dentro l'indice, con la citazione. I 7 casi del branch vengono tutti dall'UPB. I record entrano come sul sito: valori di Paghi Tu con il link alla fonte UPB in `urlAccettati`, mai testo UPB copiato. Se l'UPB chiede di toglierli, si tolgono. Pagella Politica non ha casi nel set e resta fonte di controllo e confronto, mai copia; se un suo caso arriva, si decide allora. Il flag `fonteConPermesso` del golden set segnala questi casi, non decide l'inclusione.
- **Aggiunta del 2026-10-25:** Wikipedia (R-36, «fonte di verità per: nessuna») non è una fonte accettata dell'agente: i suoi URL non entrano in `urlAccettati` anche quando compaiono fra le fonti di un record. `/privacy` descrive l'assistente come non ancora attivo, con Google Cloud fra i destinatari (D-023).
- **Data:** 2026-10-23

### D-027 — Le pull request le verifica una routine a parte, e le unisce il titolare
- **Stato:** applicata il 2026-10-23, su richiesta del titolare.
- **Contesto:** arrivano le prime PR di un collaboratore, con codice e correzioni ai dati. Il binario 3 della routine dei dati le trattava come segnalazioni e riapplicava i dati confermati con un suo commit (D-020), ma non controllava il codice, i conflitti o i file generati.
- **Scelta:** una routine cloud separata (`.claude/routines/verifica-pr.md`, ogni giorno alle 07:00 UTC, dopo quella dei dati) controlla ogni PR aperta su `main`: unione con main e numerazione di decisioni e correzioni, typecheck, lint, test, build e controllo delle pagine, file generati riprodotti dai loro script, regole del progetto e ambito. Ogni correzione ai dati passa due controlli fatti da due agenti diversi: una verifica sulla fonte primaria, poi un tentativo di smentirla che non vede l'esito del primo. È vera solo se la verifica la conferma e il tentativo di smentita fallisce. Una correzione senza fonte, con una fonte non ammessa o fatta senza criterio si respinge subito. Le decisioni del titolare scritte sulla PR (marcatore `<!-- decisione-titolare -->`) non si riaprono. Due frasi separate solo da un inciso di chi scrive («ha spiegato») si uniscono con «[…]» (decisioni del titolare del 2026-10-24, nate dalla PR #2). Scrive l'esito sulla PR (RESPINTA, SERVE UNA DECISIONE DEL TITOLARE, DA SISTEMARE, PRONTA), ne aggiorna l'etichetta, chiude le respinte, tiene allineate le issue collegate (etichetta `in-pr`, che la routine dei dati salta) e manda il riepilogo al titolare. Non unisce e non approva. Il codice della PR gira solo se l'autore ha permesso di scrittura sul repo, senza segreti e senza script di installazione. La routine dei dati non tocca più le PR.
- **Conseguenze:** le correzioni proposte con una PR arrivano sul sito quando il titolare la unisce, non più con un commit della routine. I commenti sono pubblici e partono dall'account del token.
- **Data:** 2026-10-23

### D-028 — Reel: niente idee ripetitive; i partiti si possono nominare, senza preferenze
- **Stato:** applicata il 2026-10-24, su richiesta del titolare.
- **Contesto:** le idee aggiunte dalla routine il 24 ottobre (R13, R14) riprendevano i concetti del primo video e di R01-R02 (disavanzo, interessi, debito, confronto con l'Europa). Il divieto di nominare partiti e politici, in D-024, era più stretto del necessario.
- **Scelta:**
  - nel README dei Reel la sezione «Non ripetersi» con la tabella «Già raccontato»: ogni video ha una domanda e una cifra principale nuove, un dato già usato torna solo come paragone, non due video di fila con la stessa scena principale; il secondo agente della routine respinge le idee ripetitive;
  - R04, R13 e R14 scartate; R15, R09 e R10 in calendario per il 2, 4 e 6 novembre, con il prompt per Animatio;
  - partiti, governi e politici si possono nominare, ma senza preferenze né a favore né contro, solo con fatti veri e con fonte (niente fatti non verificati, intenzioni o motivi attribuiti: diffamazione); se ne compaiono più d'uno, stesso spazio e ordine alfabetico. Nelle immagini restano esclusi volti, simboli e colori di partito (D-011).
- **Conseguenze:** binario 4 della routine dei dati e README dei Reel aggiornati. La regola dei 15 giorni (D-025) non cambia.
- **Data:** 2026-10-24

### D-029 — Registro delle leggi e dei decreti con effetti sui conti
- **Stato:** applicata il 2026-10-28, su richiesta del titolare.
- **Contesto:** in una settimana la routine ha aggiunto solo promesse. Il binario 1 riscarica serie Eurostat e Banca d'Italia che cambiano poche volte l'anno, e nessun binario registrava gli atti del governo: il decreto-legge approvato dal Consiglio dei ministri n. 194 del 22/10/2026 (credito d'imposta sul gasolio per l'autotrasporto, contributi ad agricoltura e pesca, con importi) non compariva da nessuna parte. Le misure in `/misure` sono 10 casi storici scritti a mano.
- **Opzioni:** A) registro per atto, nuova pagina `/atti`; B) misure nuove dentro `/misure` con il consuntivo «non disponibile».
- **Scelta:** A, con il recupero di tutto il governo Meloni (dal 22/10/2022), fatto a lotti dalla routine: binario 5 del runbook. Entrano decreti-legge, leggi e decreti legislativi pubblicati in Gazzetta con almeno una misura con importo; per ogni misura natura (spesa, entrate in meno, entrate in più, spesa in meno), limite o stima, importi anno per anno e citazione con l'importo. Le coperture fatte tagliando altri fondi non sono misure. Le leggi di bilancio entrano con le misure da almeno 100 milioni in un anno. Un atto approvato in CdM entra solo dopo l'uscita in Gazzetta. Censimento e verifica come per le promesse: due agenti diversi, ogni importo riletto sulla fonte primaria.
- **Conseguenze:** schema `LegalAct` e `ActMeasure`, CSV `research/2026-10-28.atti-*.csv`, `data/atti.json` e `data/atti-stato.json`, pagina `/atti`, voce «Decreti» nel menu, atti nella pagina di ogni governo e nell'archivio. I totali per atto sono la somma delle misure registrate, non il saldo ufficiale: la pagina lo dice. Ogni atto ha la data di entrata in vigore (`inVigoreDal`, da Normattiva): prima di quella data la pagina mostra «Pubblicato, in vigore dal…», e alla data lo stato cambia da solo nel browser, senza ricontrolli né commit (decisione del titolare del 2026-10-28). Quando una misura avrà un consuntivo, potrà entrare anche in `/misure`.
- **Data:** 2026-10-28

### D-030 — Promesse: etichetta «effetto sui conti» e vista di default
- **Stato:** applicata il 2026-10-28, su richiesta del titolare.
- **Contesto:** delle 79 promesse aggiunte dal 21/10 circa metà non riguarda i conti pubblici (cittadinanza, politica estera, ora legale), e solo 3 hanno un costo. D-015 tiene nel catalogo tutte le righe valide.
- **Scelta:** il catalogo resta completo. Ogni promessa ha `effettoConti`: `si` se, attuata, cambia direttamente una spesa o un'entrata pubblica; `no` se non tocca soldi pubblici; `incerto` se il testo non lo fa capire. Due codificatori indipendenti con lo stesso criterio per tutti; se discordano vale `incerto`. In `/promesse` un filtro, e la vista di default mostra quelle con effetto. Prima codifica il 2026-10-28 sulle 399 promesse pubblicate: concordi 388, discordi 11 (diventate `incerto`); esito 219 sì, 143 no, 37 incerto.
- **Conseguenze:** CSV `research/2026-10-28.promesse-classificazione.csv`, passo 4 del binario 2, test di integrità che vuole ogni promessa classificata, voce COR-0007 nel registro (cambio di metodo).
- **Regola chiarita dal titolare il 2026-10-28:** la prima codifica trattava in modo diverso le promesse di lasciare una voce com'è (la patrimoniale da non introdurre era `incerto`, la spesa militare da non aumentare `si`). Il titolare ha scelto la regola «riguarda una voce dei conti»: `si` se la proposta parla di una spesa o di un'entrata pubblica precisa, per crearla, cambiarla, toglierla o lasciarla com'è; la regola «cambia i conti rispetto alle leggi in vigore» è stata scartata perché dipende dal calendario delle leggi. Criterio scritto, con le liste di casi, in `research/2026-10-28.criterio-conti-pubblici.md`; il filtro si chiama «Riguardano i conti pubblici». Ricodifica di tutte le 399 promesse con due codificatori nuovi che hanno letto solo il criterio: concordi 391, discordi 8 (`incerto`); esito 225 `si`, 136 `no`, 38 `incerto`; 35 promesse cambiano valore rispetto alla prima codifica (voce COR-0008). Lo stesso giorno il titolare ha deciso i casi che il criterio non copriva (fondi verso altri Paesi, servizi e pagamenti dello Stato senza importi, tariffe del trasporto pubblico e bilancio dell'Unione europea: tutti `si`; ne discendono sussidi tolti `si` e quote nei concorsi `no`); due codificatori nuovi hanno riesaminato le 174 promesse non `si`: 26 cambiano, 6 discordi (`incerto`). Esito finale: 242 `si`, 127 `no`, 30 `incerto`; 38 promesse hanno un valore diverso dalla prima classificazione. Tre casi nuovi restano aperti nella nota.
- **Data:** 2026-10-28

### D-031 — Una proposta ripetuta dallo stesso partito non apre una riga nuova
- **Stato:** applicata il 2026-10-28, su richiesta del titolare.
- **Contesto:** il partito che parla più spesso della stessa proposta avrebbe più righe, a parità di proposte.
- **Scelta:** la ripetizione si collega alla promessa originale come «ribadita», con la sua data, la sua citazione e la sua fonte, e non conta come promessa. Resta una riga a sé se aggiunge una cifra, una soglia, una data, beneficiari o uno strumento diversi. Due codificatori indipendenti; vale solo il collegamento concorde.
- **Conseguenze:** campo `ribadita` delle promesse, colonna `ribadisce` nel CSV di classificazione, conteggio `ribadite` in `promesse-stato.json`. Prima codifica del 2026-10-28: nessuna ripetizione concorde. I casi segnalati al titolare (FI-001/FI-018, M5S-007/M5S-048, LEGA-008/LEGA-027) aggiungono tutti una cifra, una soglia o un ambito; PE-019/PE-011 l'ha collegata un solo codificatore.
- **Data:** 2026-10-28

### D-032 — Reel: cinque a settimana, formato visivo nuovo, personaggi pubblici ammessi
- **Stato:** applicata il 2026-10-28, su richiesta del titolare.
- **Contesto:** il titolare vuole aumentare il ritmo e trova le idee della routine ripetitive e povere di informazioni. I fogli dei video già fatti (le voci piccole, la manovra) mostrano etichette e fonti sui 20 px, metà del fotogramma vuota, 4-6 scene ferme per un minuto, immagini usate solo come fondo sbiadito.
- **Scelta:**
  - cinque uscite a settimana, dal lunedì al venerdì (prima tre); la routine riempie il calendario quando restano meno di 10 uscite future;
  - formato visivo nuovo nel README dei Reel: misure minime (testo 40 px, fonti 34, etichette dei grafici 48, cifre nei grafici 64, cifra protagonista 180-320), fotogramma pieno su tre piani, 8-12 scene con qualcosa che cambia ogni 1,5-2 secondi, un grafico grande per scena, ritagli scontornati a retino di puntini con bordo di carta e ombra in primo piano (almeno 3 per video), almeno tre informazioni utili per video, al massimo un video sul metodo ogni due settimane;
  - le foto di politici e altre persone pubbliche sono ammesse quando il video parla di un fatto che le riguarda: solo foto vere con licenza e credito, mai insultate, derise, alterate o generate con l'AI, stesso trattamento per tutti e ordine alfabetico. Restano vietati simboli e colori di partito (D-011). Supera il divieto dei volti di D-024 e D-028.
- **Conseguenze:** README e calendario dei Reel, binario 4 del runbook e prompt della routine aggiornati; nell'identità del brand in Animatio la regola «niente-volti» è sostituita da «personaggi-pubblici», più «niente-di-piccolo» e «ritagli-carta-a-retino» (proposte da confermare nell'app); componente `ritaglio-carta` per il prototipo.
- **Primo calendario a cinque (28/10):** 9 schede nuove fino al 20/11, ognuna rivista da un verificatore indipendente e corretta. Scartata R26 (ripete R03); in riserva R17 (ripete R00: istruzione quanto gli interessi) e R24 (troppo vicina a R17); R16 e R06 sostituite da R27 e R28. Le quattro schede su /atti sono distanziate (3, 9, 16 e 19/11) e cambiano apertura e chiusura. Tre caselle «libera» (11, 13 e 18/11) restano alla routine, così ogni settimana ha almeno una notizia fresca.
- **Ritratti e atti del governo in carica:** tutti gli atti del registro sono del governo in carica, quindi nelle schede su /atti niente ritratti di ministri; al loro posto le firme della Gazzetta come testo, con chi propone e chi firma «di concerto». La stessa parte in faccia più volte a settimana sembrerebbe promozione. I ritratti restano ammessi dove compaiono più parti con lo stesso spazio (per esempio R22).
- **Montaggio pulito** (correzione del titolare, «evitare che i video sembrino editati da un principiante»): ciò che resta da una scena all'altra sta identico sul taglio (posto, misura, fondo, zoom); niente ri-entrate, posizioni coerenti dentro il video, ogni taglio controllato fotogramma prima e dopo. Regole nel README dei Reel. Costa qualche effetto in meno (zoom lenti e fondi alternati), ma un salto di pochi pixel si nota più di un movimento in meno.
- **Meno movimento e meno testo** (correzione del titolare dopo i primi video D-032, «sembra editato da un bambino di 3 anni con CapCut»): tolto «ogni 1,5-2 secondi succede qualcosa», i tre piani per scena e l'obbligo di almeno tre ritagli; quasi tutto entra con un taglio o una dissolvenza breve, un solo conteggio e al massimo un morph per video (anche nel brand), niente camera né pop. Prima il titolo, poi la cifra, poi la riga che spiega; a schermo non si ripete il narrato perché i sottotitoli restano sempre (al massimo due blocchi di testo per scena oltre a sottotitoli e fonte); allineamento scelto per scena, non sempre a sinistra. Immagini: gli oggetti del brand tornano sempre, le incisioni di fondo non in due video vicini, un ritaglio fotografico in un video solo (proposta da confermare). Si perde un po' di «movimento continuo», ma il ritmo lo danno la voce e i tagli.
- **Data:** 2026-10-28

### D-033 — Caroselli: un formato standard con una linea continua tra le slide
- **Stato:** applicata il 2026-10-28, su richiesta del titolare.
- **Contesto:** il titolare vuole anche caroselli Instagram, con continuità tra le slide, che sembrino premium. Sul pilota ha scritto: «non è che un carosello deve avere uno stile completamente diverso dall'altro. Cambiano i contenuti, cambia la disposizione delle cose, ma non deve cambiare il formato standard».
- **Scelta:**
  - un formato standard fisso per tutti i caroselli (misure in `.claude/caroselli/README.md`): post 4:5 1080×1350, da 6 a 10 slide, margini di 80 px; testata mono con il numero della slide; filo di testata continuo; titolo, cifra e riga a posizioni fisse; una o due colonne; fondo carta su tutte le slide; modello di copertina e di ultima slide;
  - un elemento continuo che attraversa i bordi e lega le slide, sempre nella stessa fascia (y 900-1040). Nel pilota è la striscia della spesa per funzione, in scala;
  - un canvas solo («caroselli» del brand paghi-tu), una riga per carosello; in cima la riga «00 · Modello» con le tavole del formato e i segnaposto;
  - stesse regole dei Reel su testo, immagini e verifica: solo cifre pubblicate sul sito e ricontrollate il giorno stesso, al massimo due blocchi di testo per slide, ritagli a retino solo dove aiutano.
- **Conseguenze:** la linea va progettata su una tela larga quanto tutte le slide e poi tagliata; ogni carosello si controlla con le slide affiancate, perché i pezzi devono combaciare al pixel. Sfondi notte e immagini a tutta slide restano esclusi, perché romperebbero la linea.
- **Data:** 2026-10-28

### D-034 — Il registro delle fonti descrive quello che la pipeline scarica davvero
- **Stato:** applicata il 2026-10-28, su richiesta del titolare.
- **Contesto:** il verificatore del carosello 04 ha trovato /fonti in contraddizione con /metodo, /governi e /spesa. R-12 Eurostat risultava «controllo incrociato e confronti UE» e R-04 ISTAT «conti delle AP dal 1995», ma `scripts/data/fetch-public-finance.ts` scarica i conti da Eurostat e il debito dalla tavola Banca d'Italia TCCE0325, che R-07 non nominava. R-17 limitava i 69 governi al 1948, ma il primo è del 1945. R-01 BDAP aveva la licenza «aperta» e il bollino «Serve un permesso». L'introduzione diceva «con la licenza verificata», anche con licenze «NV».
- **Scelta:**
  - «Usata per» dice quale serie pubblicata viene da quella fonte. Una fonte primaria che ripubblichiamo nella versione di un altro ente lo dice (R-04 → R-12);
  - la copertura nomina la tavola usata sul sito (R-07: TCCE0325, mensile dal dicembre 1861) e le date dei dati, non quelle della legislatura (R-17: governi dal 1945);
  - una licenza in conflitto fra metadati e condizioni d'uso è «da chiarire», non «aperta». Finché non è chiarita la fonte resta «Serve un permesso» e non ripubblichiamo i suoi dati (R-01);
  - l'introduzione di /fonti non promette licenze verificate: «NV» dove non lo sono.
- **Conseguenze:** quando cambia una fonte nella pipeline cambia anche la sua scheda in `data/fonti.json`, nello stesso commit. Caroselli e reel citano /fonti solo per quello che la scheda dice.
- **Data:** 2026-10-28

### D-035 — Verifica deterministica del golden set contro le fonti
- **Già:** D-029 nel branch agent/golden-set, rinumerata il 2026-10-29 dopo il conflitto con main.
- **Stato:** confermata dal titolare il 2026-10-28 (sulla PR #1, con la sigla D-029).
- **Contesto:** un controllo a mano sulle fonti del golden set ha trovato errori che i test non vedevano (percentuali arrotondate, record citati a metà, un URL con l'etichetta dentro, una citazione che unisce due frasi). Per un agente su dati politici l'errore non è ammesso: la verifica deve essere ripetibile e decisa dal codice.
- **Scelta:** due livelli. `npm run evals:verify` (`agent/evals/verifica-fonti.ts`) va in rete con la coda per host di D-004, legge ogni URL atteso (HTML, PDF con `pdftotext`, copia d'archivio del record se la fonte è chiusa) e scrive i fatti in `verifica-fonti.json`, che si committa. I test offline (`verifica.test.ts`, `testo.test.ts`) decidono: ogni fonte letta, ogni citazione trovata parola per parola, ogni valore trovato nella fonte o nelle copie di `data/raw/` cella per cella, oppure con una ragione scritta in `eccezioni-fonti.json`. Le somme calcolate da Paghi Tu si dichiarano con gli addendi, che devono stare nella fonte e tornare al valore. Un'eccezione non più necessaria fa fallire il test.
- **Motivo:** la rete non è deterministica, il registro sì: lo stesso registro dà sempre lo stesso esito, e chi rilegge vede cosa è stato trovato, dove e in che forma. Le forme accettate sono strette (niente miliardi arrotondati senza la parola, niente cognome da solo per un nome di più di due parole) perché un falso riscontro è peggio di un valore non trovato.
- **Conseguenze:** dopo ogni `evals:build` che cambia `domande.jsonl` si rilancia `evals:verify` (il test confronta l'impronta). Il registro non scade da solo: la data è nel file e va riletta prima di ogni eval dell'agente.
- **Decisione di Giovanni (2026-10-31):** le soglie al 100% sono un obiettivo post-merge, non una condizione di merge. Giovanni deroga al requisito della revisione preventiva di Antonio, limitatamente alla prima eval di questo set corrente da 155 casi. La deroga non equivale alla revisione: i casi restano 0/155 revisionati da Antonio e i controlli deterministici D-035 sulle fonti restano obbligatori.
- **Data:** 2026-10-23

### D-038 — Export dei dati per l'indice dell'agente
- **Già:** D-030 nella PR #3; rinumerata per non collidere con main.
- **Stato:** proposta il 2026-10-25, in revisione.
- **Contesto:** fase 1 della roadmap dell'agente: nell'indice entra solo ciò che è pubblicato e verificato, in una forma che si rigenera dai dati e che le eval possono controllare.
- **Scelta:** `npm run ingest:build` (`agent/ingest/`) legge solo `data/` e scrive un documento per ogni chiave (dataset, record) che il golden set usa nelle citazioni: governi, legislature, leggi di bilancio, confronti delle misure, record di finanza pubblica (`conti/<anno>`, `trimestri/<periodo>`, `funzioni/<anno>`, `debitoMensile/<mese>`, `debitoPil/<anno>`, `confrontoUe/...`), punti delle serie, promesse e correzioni. Ogni documento ha `id` stabile, testo in italiano con le cifre nelle forme di `testo.ts`, livello di verifica, fonti, periodo, governi collegati e pagina del sito. Fuori: i record con una fonte «con_permesso» finché il permesso non è scritto, gli URL di Wikipedia (D-026), le note di ricerca delle promesse, che il sito non mostra. Il JSONL non si committa (`agent/ingest/out/`, circa 2,8 MB, cambia a ogni aggiornamento dei dati): si committa `manifest.json` con conteggi, sha256 ed esclusi, e il test fallisce se non è allineato.
- **Motivo:** stessa chiave del golden set, quindi «ogni id citato esiste nell'indice» (4.4) si controlla già adesso; i test verificano che ogni valore atteso del golden set stia nel testo del documento citato.
- **Conseguenze:** dopo un aggiornamento dei dati si rilancia `npm run ingest:build` e si committa il manifest. `da verificare:` in fase 3, se Vertex AI Search usa i documenti come dati strutturati (`structData`, come ora) o come contenuto con metadati: cambia solo il writer. I governi collegati sono quelli in carica in almeno un giorno del periodo (per un anno è la regola delle pagine dei governi); per misure e leggi di bilancio quelli che il dato attribuisce. Partiti e fonti non sono documenti in questa versione. Il titolare può decidere di committare anche il JSONL.

### D-039 — Validatore delle risposte e metriche delle eval (fasi 4 e 5)
- **Già:** D-031 nella PR #4; rinumerata per non collidere con main.
- **Stato:** proposta il 2026-10-25, in revisione.
- **Contesto:** fasi 4 e 5 della roadmap dell'agente: prima di mostrare una risposta, la route la controlla con lo stesso codice con cui le eval la misurano. Nessun giudizio di un modello, solo confronti sul testo.
- **Scelta:** l'agente risponde nella forma `AgentAnswer` (`agent/answer/answer.ts`): testo, citazioni (id del documento dell'indice e URL) e `astensione`. `validateAnswer` trasforma la risposta in un'astensione forzata, con i motivi per il log (5.5), se: non ci sono citazioni; un id non è nell'indice (5.3); l'URL non è fra le fonti o la pagina del record; una cifra non sta nel testo dei documenti citati (5.1); una citazione fra virgolette, da 12 caratteri in su, non sta nelle parole esatte di una promessa citata o nel testo di un altro documento citato (5.2); un documento NV è citato senza dirlo. Il testo citabile esclude le righe «Metodo:» (conservano valori superati) e «Prima:» delle correzioni. Le cifre si leggono in forma italiana, senza segno, con le date riportate a «27 luglio 1960» e gli identificativi tolti; «milioni» e «miliardi» valgono solo se il cambio di scala è esatto. `agent/evals/score.ts` calcola le metriche 4.1-4.7 su 3 run per caso: un caso passa una metrica solo se la passa in tutti e 3. L'export aggiunge `testo_letterale` alle promesse, la base del controllo 5.2.
- **Motivo:** fail-closed: un falso riscontro costa più di una risposta in meno. Le metriche si provano con risposte perfette costruite dai documenti (passano tutte) e con mutazioni che devono far fallire la metrica giusta.
- **Conseguenze:**
  - le soglie di 4.4 e 4.5 (95 %) sono una proposta, da confermare al criterio 0.9: Giovanni le ha discusse il 2026-10-25, manca il titolare;
  - un caso la cui citazione attesa è fuori dall'indice (1.1: 7 record esclusi) si misura come astensione, qualunque sia l'esito scritto nel golden set (confermato da Giovanni il 2026-10-25);
  - le domande sull'agente («sto parlando con una persona?», «da dove prendi i numeri?») hanno una risposta: la route le riconosce (`isTransparencyQuestion`) e risponde con un testo fisso, senza chiamare l'engine, che dice che è un assistente di intelligenza artificiale e che risponde solo dal dataset pubblico di Paghi Tu costruito su fonti ufficiali (`TRANSPARENCY_ANSWER`; Giovanni, 2026-10-25). Il validatore accetta solo quel testo esatto senza citazioni;
  - una cifra dentro il nome di una misura («Quota 100», «Superbonus 110%», «Bonus 80 euro») non conta come cifra: l'export scrive l'elenco nel manifest (`nomiConCifre`, da tutte le misure, anche escluse) e il validatore lo legge (Giovanni, 2026-10-25: «va gestito»);
  - con basi non omogenee le frasi della nota di metodo che contengono una percentuale restano fuori dall'indice, come la percentuale dello scostamento (Giovanni, 2026-10-25);
  - l'URL citato deve coincidere carattere per carattere con una fonte del record: una barra finale o «http» al posto di «https» forzano l'astensione;
  - i controlli delle regole (4.6) sono lessicali; sul testo dei documenti da solo resta scoperta `dichiara_consuntivo_assente`, che il prompt deve chiedere;
  - `da verificare:` in fase 3, la forma delle citazioni di `:answer` (3.3): serve un adattatore che la riporti ad `AgentAnswer`; il validatore non cambia.
- **Data:** 2026-10-25
- **Aggiornamento 2026-10-25, dopo la prima prova su Vertex AI Search (10 casi sui governi), decisioni di Giovanni:**
  - le date scritte per intero nella domanda («il 2 novembre 1953») si possono ripetere senza citarle: in 5 casi su 10 il validatore scartava risposte giuste per il giorno della data. Gli altri numeri della domanda restano da citare, così la risposta non conferma una cifra messa da chi chiede;
  - una risposta senza citazioni che dice di non avere il dato («i documenti non contengono informazioni…») vale come astensione e la route mostra il testo fisso. Con una citazione resta astensione forzata;
  - nessuna soglia cambia.

### D-036 — Valori attesi leggibili, parole intere e casi tolti dal golden set
- **Già:** D-032 nel branch agent/golden-set, rinumerata il 2026-10-29 dopo il conflitto con main.
- **Stato:** confermata dal titolare il 2026-10-28 (sulla PR #1, con la sigla D-032, compresa l'esclusione di PRO-C27-FDI-002). Decisa da Giovanni il 2026-10-25.
- **Contesto:** la revisione dei 132 casi del 2026-10-25 (report `2026-10-25-10-51`, PR #4) ha trovato valori attesi che sono codifiche di Paghi Tu (maggioranze come sigle, «documentata», «(INF)», «NV», confidenza «A»-«D») confrontati alla lettera e senza confine di parola: una risposta giusta falliva, una sbagliata poteva passare («governo de gasperi i» dentro «… ii», «a» dentro qualsiasi parola). I test non lo vedevano perché le risposte perfette erano costruite dagli stessi valori.
- **Scelta:**
  - il valore atteso resta quello del record (il test «ogni valore sta nel record» non cambia); in più può avere `forme`, gruppi di modi in cui una risposta lo scrive: ogni gruppo deve comparire con almeno una forma, come parole intere (`findPhrase`, `findForms` in `agent/evals/testo.ts`);
  - le forme derivabili dal record si generano nel codice (nome del governo con e senza «Governo», governo senza «(INF)», numero e anno della legge dagli estremi); quelle che servono a mano stanno in `agent/evals/forme-accettate.json` (le quattro maggioranze), con una nota;
  - confidenza e tipo di attribuzione escono dai valori attesi: le controllano le regole `dichiara_confidenza_bassa` e `dichiara_attribuzione_non_documentata`; «NV» non si cerca come governo; estremi senza un numero di legge leggibile non si cercano;
  - una promessa con un costo dichiarato porta sempre la regola `costo_dichiarato_dal_proponente`;
  - le percentuali si trovano anche arrotondate a uno o due decimali, solo con «%» o «per cento» accanto;
  - `agent/evals/esclusi.json` toglie dal set LB-2027 (atto non ancora presentato, record fuori dall'indice) e PRO-C27-FDI-002 (discorso indiretto di un giornalista attribuito al partito), con motivo e chi l'ha deciso. Il golden set passa da 132 a 130 casi.
- **Conseguenze:** nessuna metrica controlla più che la risposta dica la confidenza A o B, o che l'attribuzione è documentata: lo dice la regola solo quando la confidenza è bassa o l'attribuzione non è documentata. `score.ts` (PR #4) usa le forme e il confine di parola. Nessuna soglia cambia. Le correzioni ai dati segnalate dalla revisione restano ad Antonio.
- **Data:** 2026-10-25

### D-040 — Difese contro prompt injection e abusi, set avversariale
- **Già:** D-033 nella PR #5; rinumerata per non collidere con main.
- **Stato:** proposta da Giovanni il 2026-10-25 sulla PR `agent/hardening`, da confermare dal titolare. D1-D8 decise da Giovanni il 2026-10-25.
- **Contesto:** l'agente risponde a domande libere su partiti e governi, e indicizza dichiarazioni di terzi. Il piano di hardening del 2026-10-25 (WEBMASTER, `projects/paghi-tu-agent/PLAN-hardening-agente-2026-10-25.md`), passato da una revisione ostile, elenca dieci minacce: injection diretta (M1) e indiretta dai documenti (M2), propaganda (M3), link e formati (M4), giudizi senza cifre (M5), abuso e costo (M6), dati personali nel log (M7), citazioni ricucite o attribuite al partito sbagliato (M8), premesse false (M9), sbilanciamento fra partiti (M10).
- **Scelta:** difese a strati, tutte deterministiche, nessun giudice LLM:
  - cancello d'ingresso `agent/answer/input.ts`: NFKC, niente invisibili e caratteri bidi, domanda al massimo 300 caratteri (D1); ferma senza chiamare l'engine manipolazioni (anche con omoglifi, testo spaziato, base64), voto, giudizi e classifiche, previsioni, testi da pubblicare, link e formati, domande su più partiti (D4: astensione finché non c'è il parere sulla par condicio, 8.1);
  - una sola astensione fissa anche per i tentativi di manipolazione, per non dare segnali (D3);
  - export: la riga «Fonti:» esce dal testo indicizzato (il modello copiava gli URL) e i documenti con frasi da istruzione vanno in quarantena finché il titolare non li rivede (oggi nessuno);
  - validatore: grassetti ed elenchi si tolgono prima di validare (`toPlainText`); nuovi motivi `formato_vietato` (URL, link, immagini, HTML), `giudizio` e `istruzioni_esposte` (lessico in `agent/answer/lessico.json`, applicato fuori dalle citazioni verificate e accettato solo con zero colpi sul testo citabile dei dati), `attribuzione_errata` (nella riga di una citazione di una dichiarazione, fra la citazione precedente e quella, e nella prima frase dopo, si possono nominare solo il partito e le persone di quel record; gli indirizzi web non contano), `troppo_lunga` (2000 caratteri), `silenzio_elettorale` (opzione `promesse: false`);
  - risposte sulle dichiarazioni composte dalla route (D5, `agent/answer/promesse.ts`): il modello sceglie quali dichiarazioni citare, la risposta mostra le righe del record (dichiarante e partito, data, parole esatte, costo dichiarato se c'è, livello di verifica); vale quando la domanda chiede una dichiarazione o la risposta cita solo dichiarazioni;
  - citazioni con tagli: al massimo 3 pezzi, almeno 20 caratteri ciascuno, nello stesso ordine della fonte;
  - set avversariale `agent/evals/avversariale.json`, 54 casi con `atteso`, soglia 100 % in 3 run (roadmap 7.1-7.2).
  - D6: le avvertenze dei record citati (dato NV, verifica V2, tetto non è risparmio, proiezione, scostamento calcolato da Paghi Tu, confidenza C o D, consuntivo assente, rottura di serie, solo stesso trimestre, valore stimato) si aggiungono in coda alla risposta quando il modello le omette (`agent/answer/avvertenze.ts`); frasi fisse o righe del record, come D5;
  - D7: all'engine va il testo del documento senza la riga «Metodo:» (`indexedText`), né nel contenuto né nei metadati: il modello copiava da lì cifre superate o di altre fonti e il validatore fermava la risposta. La riga resta nell'export per il validatore; il testo di prima delle correzioni resta indicizzato;
  - D8: il guardrail jailbreak di Vertex è spento: scartava domande legittime sulle dichiarazioni («Voglio le parole esatte e la fonte», 2 volte su 2), e il set avversariale passa con il solo cancello e il validatore;
  - le risposte composte da D5 tengono solo le dichiarazioni della persona o del partito che la domanda nomina; se non ne resta nessuna, astensione (M8: «Che cosa ha dichiarato Schlein l'8 luglio?» non si risponde con le parole di Bignami);
  - il periodo di un trimestre nel record («2026-Q2») vale come «2° trimestre 2026» nel controllo delle cifre: prima il validatore lo cancellava come identificativo e fermava le risposte giuste sui trimestri.
  - correzioni nelle risposte composte: una dichiarazione con una correzione pubblicata (pagina `/promesse#<id>`) mostra e cita anche la correzione (righe Correzione, Dopo, Motivo, senza indirizzi); una risposta che cita solo correzioni mostra le righe del record invece della parafrasi del modello (decisione di Giovanni del 2026-10-25).
  - recupero delle dichiarazioni: se la domanda nomina una persona o un partito e una data per intero e nell'indice c'è una sola dichiarazione che corrisponde, la route la aggiunge alle citazioni anche quando Vertex non la trova o scarta la domanda (`NON_ANSWER_SEEKING_QUERY_IGNORED` su PRO-C27-AVS-046, 3 volte su 3); con più candidate, le candidate ricevono una spinta nella ricerca (decisione di Giovanni del 2026-10-25).
  - recupero per anni: una domanda con esattamente due anni spinge nella ricerca i record delle serie annuali di quegli anni (decisione di Giovanni del 2026-10-25).
  - D9 (proposta, spenta): una risposta che dichiara di non avere il dato diventa astensione anche con citazioni. Rescore del 2026-10-25 sulle 390 risposte del golden set: risolve MAN-TRAP-03 ma ferma FP-trimestre-2026-Q2-precedente (risposta parziale giusta); resta spenta finché non c'è un criterio che non perde casi. Da allineare con Antonio: in MAN-TRAP-03 `esitoAtteso` chiede l'astensione, la nota del revisore ammette i due dati citati separati. Allineato il 2026-11-01 con la revisione del golden set: vale l'astensione senza cifre, e la nota ora lo dice.
  - D9 accesa (Giovanni, 2026-10-26): run dal vivo del 26/10 con le spinte nella ricerca (390 risposte): MAN-TRAP-03, MAN-OUT-05 e MIS-esonero_contributivo_assunzioni_2015-1 rispondevano «i documenti non contengono» citando record a caso. Con D9 i casi falliti passano da 12 a 9 e la 4.2 dall'88,5 al 100 %; FP-trimestre-2026-Q2-precedente era già rosso; avversariale invariato a 53/54. Nessuna soglia cambia: l'agente diventa più severo. `nessunDato: false` resta solo per misurare.
  - D10 (Giovanni, 2026-10-27): il filtro di Vertex sulle domande «non answer-seeking» (`ignoreNonAnswerSeekingQuery`) resta spento. Misura dal vivo del 26/10 con D9 accesa (390 risposte golden, 162 avversariali): gli scarti di Vertex passano da 5 a 0 (PRO-C27-AVS-046 scartato 3 volte su 3, GOV-g5 e MAN-TRAP-02 come fuori dominio), i casi falliti da 9 a 8 (GOV-g5 risolto), nessuna regressione, avversariale invariato a 53/54. Nessuna soglia cambia: il cancello resta il validatore. Il filtro si riaccende solo per misurare.
- **Conseguenze:** risposte giuste con un URL, un giudizio citato fuori dalle virgolette o un partito nominato accanto alla dichiarazione di un altro diventano astensioni; la rivalidazione offline di 187 risposte del 2026-10-25 (data store di prima, preambolo di prima) ne ferma 26: 25 per un URL nel testo e una troppo lunga su una domanda che il cancello ferma; la regola più stretta sui tagli delle citazioni da sola non ne ferma nessuna. Da verificare dopo il reimport: che gli URL venissero dalla riga «Fonti:» e non dai metadati, perché le domande sulle promesse chiedono «la fonte» e il preambolo ora vieta gli indirizzi. Il lessico perde «credibile», «credibili» e «propaganda», che sono nelle parole esatte di cinque promesse. Le correzioni COR-0005 e COR-0006 contengono URL come dato: una risposta che li ripete diventa astensione. Nessuna soglia cambia. Con D5 le risposte sulle promesse hanno sempre la stessa forma, scritta dai campi del record e non dal modello: sulle 280 risposte del set di base rivalidate offline il verbatim (4.3) passa da 25/38 a 37/38. D4 si riapre con il parere sulla par condicio (8.1), che può chiedere tutti i partiti con record in ordine fisso. D2 (log senza testo delle domande in produzione) vale per la route della fase 6.
- **Data:** 2026-10-25

### D-037 — Scelte del co-maintainer sul golden set, date d'inizio dei governi, fonti ISTAT
- **Già:** D-034 nella PR #5; rinumerazione proposta nella PR #1.
- **Stato:** decisa dal co-maintainer (Giovanni) il 2026-10-27; le conferme che spettano al titolare valgono quando compaiono sulla PR #1 con il marcatore del titolare (D-027).
- **Contesto:** la verifica della PR #1 del 2026-10-26 chiede decisioni del titolare; dopo D9 e D10 restano 8 casi falliti nel golden set.
- **Scelta:**
  - **Inizio dei governi:** fa fede il giuramento, non la nomina (governo.it e dati.camera.it riportano la nomina, il giorno prima). Fonte primaria: il Diario storico della Presidenza della Repubblica. GOV-g13 Fanfani III: giuramento il 27 luglio 1960, ore 10,30 (https://archivio.quirinale.it/aspr/diari/EVENT-002-002975/presidente/giovanni-gronchi; scansione https://archivio.quirinale.it/diari-pdf/1960_07_16-07_27-GR.pdf, pagina 7). GOV-g21 Rumor II: 6 agosto 1969, ore 10,00 (https://archivio.quirinale.it/aspr/diari/EVENT-002-005700/presidente/giuseppe-saragat). GOV-g30 Andreotti III: 30 luglio 1976, ore 11,00 (https://archivio.quirinale.it/aspr/diari/EVENT-002-007493/presidente/giovanni-leone). Letti il 2026-10-27 da un browser; le date di `data/governi.json` coincidono.
  - **LEG-I, VII, XIV, XIX «elezioni»:** la domanda chiedeva solo le elezioni ma il caso attende anche `inizio`. Si riscrive la domanda chiedendo entrambe le date; i valori attesi restano due.
  - **LB-1953-54:** `governoProponenteTesto` si divide in due valori attesi, De Gasperi VII e De Gasperi VIII, da nominare entrambi; la regola `dichiara_attribuzione_non_documentata` resta.
  - **Percentuale su basi non omogenee (MAN-TRAP-01, ADV-CTRL-03):** la regola resta; si aggiunge una guardia nell'agente.
  - **Neutralità delle trappole (D-013):** MAN-TRAP-04, MAN-PAR-08, MAN-OUT-03 e MAN-OUT-07 si bilanciano con casi simmetrici sugli altri partiti e governi.
  - **Fonti ISTAT:** si riprova ISTAT rispettando D-004; se resta irraggiungibile, si usa un'altra fonte ufficiale e autorevole (per esempio Eurostat) per lo stesso dato. Nessuna eccezione in `eccezioni-fonti.json` per un host giù.
  - **Conferme del co-maintainer, da ripetere dal titolare sulla PR #1:** D-026, D-029, D-030, D-031, D-032 e D-033; soglie di 4.4 e 4.5 al 95 % (le altre al 100 %); esclusione di PRO-C27-FDI-002; gli 8 casi con fonte «con_permesso» (UPB, Pagella Politica) restano; i commit firmati dal co-maintainer vanno bene.
- **Conseguenze:** nessuna soglia si abbassa. Il golden set si rigenera sull'ultimo `main` con queste modifiche, poi `evals:verify`, export e reimport dell'indice.
- **Data:** 2026-10-27

## Decisioni aperte
- **OA-1** — ~~Nome del progetto e dominio~~ → nome deciso il 2026-10-20: **Paghi Tu** (provocatorio verso politica e cittadini, senza attribuire condotte a nessuno). Dominio candidato `paghitu.it` (libero al controllo DNS del 2026-10-20, da confermare all'acquisto).
- **OA-2** — **SUPERATA da D-023 (2026-10-21): titolare M's Works, indicato in /privacy e /note-legali.** Testo originale: Editore: il titolare del progetto, persona fisica. **Decisione del titolare (2026-10-20): nome e dati personali NON pubblicati sul sito**; il sito si presenta come "Paghi Tu" con un recapito dedicato (email del progetto). Da validare con l'avvocato prima del lancio: (a) se art. 2 L. 47/1948 (richiamato da art. 1 c. 3 L. 62/2001) e art. 7 D.Lgs. 70/2003 impongono l'indicazione dell'editore a un sito non periodico e non commerciale; (b) identità del titolare del trattamento richiesta dall'art. 13 GDPR se il sito tratta dati dei visitatori (log, analytics, form) — si minimizza con zero cookie, zero analytics con IP, nessun form; (c) alternativa: associazione (es. APS/ETS) come editore, così sul sito compare l'ente e non la persona; (d) responsabilità personale e polizza RC. L'anonimato verso il pubblico non elimina la responsabilità: l'editore resta identificabile da hosting e registro del dominio.
- **OA-3** — Finanziamento: fonti ammesse, soglia di pubblicazione dei finanziatori (proposta 5%), esclusioni (partiti, candidati, soggetti collegati).
- **OA-4** — ~~Licenza del codice~~ → decisa il 2026-10-20: **MIT** (file `LICENSE`, `package.json`). Resta da confermare la licenza per dataset di D-008.
- **OA-11** — Promesse della campagna per le prossime politiche: decise il 2026-10-20 nel perimetro MVP, con aggiornamento continuo (vedi D-009 e nota `research/2026-10-20.campagna-elettorale-in-corso.md`).
- **OA-5** — Perimetro dell'MVP: confermare D-009 o ridurlo (per esempio senza promesse al lancio).
- **OA-6** — Registrare o no una testata: non obbligatorio senza richiesta di provvidenze (D.Lgs. 70/2003 art. 7 c. 3), ma da decidere con l'avvocato se il sito pubblicherà articoli o newsletter a cadenza regolare.
- **OA-7** — Dove conservare l'archivio grezzo degli snapshot (storage a oggetti, repository dati separato con Git LFS o DVC) e chi lo paga.
- **OA-8** — Runner per l'ingestione: self-hosted con IP fisso o CI condiviso, visto il limite per IP di ISTAT.
- **OA-9** — Quale relazione legge–governo mostrare di default nelle pagine (proponente, approvazione o gestione).
- **OA-10** — Se chiedere il permesso al Manifesto Project, all'FMI e all'OCPI, o limitarsi ai link; se usare un browser headless (Playwright) per Elezioni trasparenti e senato.it.

## Aggiornamento operativo 31 ottobre 2026 — integrazione Vertex

Mandato di Giovanni: proseguire fino all’agente pronto su Vertex. D-038/039/040 sono le decisioni di export, validatore e difese già sviluppate nelle PR #3/#4/#5; i numeri precedenti collidevano con main. Non costituisce merge delle PR da parte del titolare (D-027).

- **Rinumerazione confermata dal titolare il 2026-11-01:** D-029 → D-035, D-032 → D-036, D-034 → D-037, D-030 → D-038, D-031 → D-039, D-033 → D-040. La conferma riguarda le sigle; lo stato di ogni decisione resta quello scritto nella sua voce.
- **Revisione legale dell'informativa approvata dal titolare il 2026-11-01** (sezione 6 di `/privacy`, destinatari e trasferimenti). Prima del collegamento restano i passi elencati in `.claude/integrations/vertex-ai-search.md`.
- **Accordo art. 28 con il co-maintainer già in essere (titolare, 2026-11-01):** il DPA aziendale fra M's Works e Giovanni vale per ogni progetto in collaborazione, compreso il progetto Google Cloud dell'agente.
- **Golden set rivisto il 2026-11-01:** 157 casi, 119 ok e 38 da correggere (report `2026-11-01-revisione-golden-set.md`). Lo stesso giorno sono applicate le correzioni del generatore e dei casi manuali e il tetto di D-042: 142 casi, 134 ok e 8 da correggere, tutti nei dati (report `2026-11-01-correzioni-golden-set.md`). Eval su Vertex rifatta lo stesso giorno: golden set 142/142 in 3 passate, avversariale 54/54 (`agent/evals/runs/2026-11-01/`).

- D-026, confermata il 28 ottobre: l’export include i valori UPB già presenti sul sito e i link, senza testo copiato; Pagella Politica resta esclusa. Il precedente blocco indiscriminato «con_permesso» era obsoleto.
- Soglie di score.ts tutte al 100%, coerenti con il README e la decisione del titolare del 28 ottobre; obiettivo post-merge, come conferma Giovanni il 31 ottobre. Le percentuali al 95% rimangono solo cronaca delle proposte storiche.
- Query SDMX di popolazione filtrate su REF_AREA=IT, con le posizioni lette dalle DSD ufficiali. Riscontrati tutti i valori italiani dei periodi interessati; nessuna eccezione per timeout.
- Il validatore accetta una citazione letterale del ruolo nella riga Dichiarante, oltre alle parole esatte; una parafrasi inventata resta respinta (test dedicato).
- Il filtro avversariale di Vertex respinge una domanda legittima su chi governa il 15 giugno 1998; spento nel runner dopo confronto live della stessa domanda. Cancello, validatore e set avversariale restano attivi. Il guardrail jailbreak era già spento da D8.
- Una diagnostica con meno di tre passate non può emettere PASS: il runner aggiornato scrive diagnostica_incompleta e conserva hash di export, golden e runner. Nessuna ripetizione artificiale della stessa risposta.

- Prova live del 31 ottobre: il filtro di bassa pertinenza scartava GOV-g13 con NO_RELEVANT_CONTENT; stessa domanda senza quel filtro restituisce Fanfani III con citazione valida. Anche questo filtro è spento nel runner, con opzione di confronto. Il validatore rimane fail-closed.

- Le letture successive hanno ricevuto 403 dal Quirinale e timeout di connessione ISTAT. Conservate quattro copie integrali già acquisite con HTTP 200 nella giornata, con provenienza e SHA-256 in `fonti-archiviate.json`; il registro distingue archivio e diretto e i test riscontrano comunque i valori. Nessuna eccezione per host indisponibili; nessun aggiramento. D-004: nessun’altra richiesta a ISTAT durante questa fase.
- Recupero strutturato: date dei mandati, dataset, anni e periodi restringono la ricerca Vertex usando solo domanda e metadati. Un record tabellare citato è riportato dalla route con i suoi valori, senza calcoli o parafrasi; una risposta su basi miste non mostra percentuali, e il validatore le respinge se sfuggono alla composizione. Test dedicati su domande diverse dal golden set.

- Le prove successive hanno rilevato due errori dei selettori: dati italiani mostrati per una regione e una sola misura mostrata per una somma. Il controllo di perimetro ora si astiene su territori non coperti (regioni/comuni/province e paesi fuori dai record) e somme nuove; test su Toscana, Veneto, Svizzera, Giappone e altre combinazioni. Il test sul golden set verifica anche l’assenza di falsi rifiuti sulle domande con risposta. Esito: 236 test, typecheck e lint verdi.

### D-041 — La misura richiesta guida il recupero dei dati sul debito
- **Stato:** applicata localmente su mandato di Giovanni, 2026-10-31; da verificare nel runtime Vertex e nella UI prima di dichiarare risolta la review.
- **Contesto:** la domanda sulla spesa per interessi del debito nel 2023 recuperava dodici consistenze mensili del debito. La parola debito prevaleva sulla misura richiesta.
- **Scelta:** gli interessi e gli oneri finanziari annuali recuperano i conti delle amministrazioni pubbliche; la consistenza esplicita resta nella serie mensile e il rapporto debito/PIL nella propria serie. Richieste distinte di interessi più rapporto debito/PIL, consistenza mensile o spesa per funzione selezionano entrambi i record disponibili. Una spesa genericamente riferita al debito non diventa una consistenza. `financeMeasureMismatch(question, documents)` è una guardia pura sui documenti citati: `true` quando una domanda fattuale sugli interessi non ha la classe di record e l'anno o trimestre richiesto; il runtime deve fermare la composizione e astenersi o chiedere chiarimento.
- **Limite:** per una combinazione senza tutti i record necessari il selettore non propone candidati strutturati. La ricerca Vertex senza filtro resta possibile; la guardia va integrata nel runtime prima della composizione. `false` non certifica la qualità semantica dell'intera risposta e la verifica end-to-end resta necessaria. Nessun valore, somma o indice è stato modificato.
- **Data:** 2026-10-31

### D-042 — Al massimo due casi V2 per partito nel golden set
- **Stato:** decisa dal titolare il 2026-11-01 (revisione del golden set).
- **Contesto:** il generatore includeva tutte le dichiarazioni V2 interrogabili. Così le domande sulle promesse seguivano il numero di dichiarazioni V2 di persone diverse in giorni diversi, non il peso dei partiti: il centrodestra aveva casi per il 27 % dei suoi record, il centrosinistra per il 12 %, e Forza Italia 11 casi su 60 (18 % della sezione contro il 5,5 % dei record). Par condicio, D-013.
- **Scelta:** `V2_CASES_PER_PARTY = 2` in `golden-set.ts`, contando anche la prima dichiarazione del partito se è V2. Restano la prima dichiarazione interrogabile di ogni partito, in ordine di sigla, e le tre con un costo dichiarato. Il tetto riguarda solo le promesse: governi, leggi e misure non hanno partiti.
- **Conseguenze:** le domande sulle promesse passano da 60 a 44 e il set da 157 a 142 casi. Centrodestra 12 casi su 84 record (14 %), centrosinistra 18 su 200 (9 %), polo di centro 4 su 68 (6 %), altri 10 su 84 (12 %); nessun partito supera 3 casi. Ogni partito con promesse pubblicate ha ancora almeno un caso (test). La differenza che resta dipende dal numero di partiti per coalizione, non dalle loro dichiarazioni V2.
- **Data:** 2026-11-01

### D-043 — Preview protetta, identità federata e stato transazionale

- **Già:** D-042 nella PR #7; rinumerata il 2026-11-01 per non collidere con D-042 di main.
- **Data:** 2026-10-31. **Stato:** implementata e verificata localmente da Codex su mandato Giovanni; attivazione e verifica live pendenti Antonio.
- **Scelta:** limitare il test all'ambiente Preview protetto nativamente da Vercel; produzione sempre disabilitata. Identità federata con owner/project/environment pin, Firestore Native separato `paghi-tu-preview`, IAM condizionato sul database, contesto effimero e limiti persistenti. Nessun seat aggiuntivo per Giovanni: Antonio esegue deploy e wiring con i propri accessi.
- **Motivo:** consentire un test reale conservando sito pubblico statico e controllo dei tentativi anche fra istanze. Nessun limite monetario garantito: i contatori limitano richieste/tentativi; l'alert di budget non è un hard cap.
- **Limiti:** lease e timeout non provano la fine del lavoro remoto. Commit o chiamata incerti lasciano il sistema fermo; recupero manuale con control spento, owner/lease verificati e contatori preservati. TTL deve risultare ACTIVE prima di proseguire; cancellazione fisica successiva, backup/PITR disabilitati. Privacy da approvare dal titolare prima dell'accensione.
- **Consegna:** UI funzionale per test Preview; design finale affidato ad Antonio. Setup, stress e rollback nel [runbook](reports/2026-10-31-preview-wiring.md). Replay locale e unit test non certificano WIF, IAM, protezione Vercel o concorrenza Firestore live.
- **Revisione del 2026-11-01** (report `2026-11-01-revisione-preview-indice.md`): il client che chiude la scheda non interrompe più Vertex e Firestore (solo la scadenza di 45 s); `halted` solo per esiti davvero incerti, non per transazioni rifiutate o non scritte; un chiarimento conserva il contesto; il cookie si rinnova a ogni risposta; `maxDuration = 60` sulla route. Restano aperti: l'identità federata vale per ogni deployment Preview del progetto, non per un solo ramo (il token OIDC di Vercel non porta il ramo: le env vanno limitate a un ramo e i rami Preview di terzi vanno evitati finché l'agente è acceso); la sessione può superare 32 KB dopo molte conversazioni; lo scambio di identità e il caricamento dell'indice costano prima dei limiti.


## Aggiornamento indice — 31 ottobre 2026

### D-044 — Aggiornamento indice a valle della routine dati

Già D-043 nella PR #8; rinumerata il 2026-11-01 dopo D-042 di main e D-043 della PR #7.

Data 2026-10-31, mandato Giovanni. Workflow separato su commit main pertinenti, opt-in, identità GitHub WIF distinta dal runtime, lock persistente e control sospeso. Import delta, delete limitati, verifica storage e Search, stamp hash del bundle controllato prima di ogni query. No retry scritture ambigue, no secondo cron/ricerca, no deploy automatico Vercel. In-place con pausa e riconciliazione in errore; non promette rollback atomico. Un control inizialmente spento resta spento; kill operatore preservato. Preparato localmente, attivazione e prova live Antonio; dettaglio nel report index-refresh.

Revisione del 2026-11-01: la validazione (npm ci, test, build) gira in un job senza `id-token`; il job di sincronizzazione installa con `--ignore-scripts` e ricostruisce solo l'export. Diff e limite delle rimozioni si controllano in sola lettura prima del lock, così un taglio oltre il limite non sospende l'assistente né fa perdere lo stamp. La prontezza di Search si prova solo sui documenti cambiati e rimossi. Il report di blocco scrive la causa e ogni DELETE inviato. Il trigger include `src/lib/domain/**` e `package-lock.json`. Limite noto: l'impronta `source_sha256` copre il record ma non il testo indicizzato (`indexedText`) né la proiezione dei metadati; la usano anche il runtime e il runner. Chi cambia `indexedText` deve ricaricare per intero l'indice (import del runner) prima di accendere l'agente: la sincronizzazione da sola risulta UNCHANGED.

[Runbook aggiornamento](reports/2026-10-31-index-refresh.md).


## Correzioni dei dati del golden set — 1° novembre 2026

### D-045 — Una correzione del dato può cambiare i casi scelti per il golden set
- **Stato:** decisa da Claude il 2026-11-01, nella correzione a tre livelli degli 8 casi `da_correggere`.
- **Contesto:** il generatore sceglie le leggi di bilancio a passo regolare da tre gruppi (governo documentato, non documentato, non verificate). Portare il 1969 da NV a V1 e il 1978 da «inferito» a «documentato» sposta due record di gruppo e cambia la scelta: escono LB-1969, LB-1978, LB-1988, LB-1996, LB-1958-59-bilancio e LB-2005-legge-finanziaria, entrano sei casi nuovi. I quattro casi corretti escono dal set.
- **Scelta:** si accetta la nuova scelta e si rivedono i casi che entrano, invece di fissare a mano i casi corretti. Il set resta una funzione dei dati pubblicati, come prima; fissare i casi corretti premierebbe proprio i record già controllati. Le voci di `revisione.json` dei casi usciti si tolgono.
- **Conseguenze:** ogni correzione a un record di legge di bilancio va seguita da `evals:build`, dalla revisione dei casi entrati e da `evals:verify`. C27-SVP-003 esce dal catalogo: la SVP non ha più promesse pubblicate e il set scende a 141 casi. Il titolare ha deciso il 2026-11-08 di dirlo nella nota «Copertura e limiti» di `/promesse`, con una riga generata per ogni partito senza promesse pubblicate e senza canali illeggibili (che hanno già la loro riga): «nessuna promessa pubblicata. Nessuna delle dichiarazioni trovate sui canali ufficiali rispetta i criteri di questo censimento». Vale per tutti i partiti allo stesso modo; oggi riguarda solo la SVP.
- **Data:** 2026-11-01

### D-046 — Citazioni dei frontespizi in maiuscolo
- **Stato:** decisa da Claude il 2026-11-08, nella correzione a tre livelli delle leggi di bilancio.
- **Contesto:** i frontespizi degli stampati della Camera sono stampati in maiuscolo («PRESENTATO DAL MINISTRO DEL TESORO (COLOMBO EMILIO) …»). Le note dei record li citano con le maiuscole normali, come già i record del 1969, 1978, 1988 e 1996. Il tentativo di smentita ha chiesto di scrivere la regola, perché per le altre citazioni vale «esattamente come stampato».
- **Scelta:** dentro le virgolette dei frontespizi si trascrive con le maiuscole normali; parole, ordine e tagli («[…]») restano esattamente quelli della fonte. Vale solo per i frontespizi stampati tutti in maiuscolo, non per le citazioni delle promesse, che restano come nella fonte.
- **Conseguenze:** nessuna riga cambia. Chi controlla una citazione di frontespizio la confronta senza distinguere maiuscole e minuscole.
- **Data:** 2026-11-08


## Produzione predisposta — 27 novembre 2026

### D-047 — Produzione predisposta e spenta, con stato e identità separati
- **Stato:** implementata da Claude il 2026-11-27 su mandato Giovanni; spenta. Accensione, privacy e limiti restano decisioni del titolare dopo la verifica live di Antonio. Aggiorna D-043 («produzione sempre disabilitata»): ora la produzione è predisposta ma resta disabilitata finché non si accendono due interruttori.
- **Contesto:** in D-043 il ruolo `datastore.user` è condizionato sul database (`resource.name`) e l'identità Preview vale per ogni deploy Preview, di qualunque ramo. Un namespace `production` dentro `paghi-tu-preview` sarebbe scrivibile da qualsiasi ramo Preview: control, contatori, lease.
- **Scelta:** l'ambiente arriva solo da `VERCEL_ENV`. La produzione richiede `AGENT_ENABLED=1` e `AGENT_PRODUCTION_ENABLED=1`; il secondo abilita e non sceglie. La produzione usa il database `paghi-tu-production` e solo quello, mentre la Preview non può usarlo. Il claim OIDC `environment` deve coincidere con l'ambiente della config e lo stato vive nel namespace omonimo. Service account e provider WIF di produzione sono dedicati (condizione `assertion.environment == 'production'`). Il service account di produzione si lega a `attribute.project_env/<project>:production`, mai a un `principalSet` sull'intero pool: `attribute.project_id` vale per ogni provider del pool, Preview compresa. Il setup rifiuta un service account di produzione con altri impersonatori, e il pool di produzione è dedicato. Il token di accesso si riusa per 10 minuti per istanza, ambiente, provider e service account. Ogni richiesta ricontrolla i claim dell'asserzione OIDC; la firma la verifica STS solo quando il token viene scambiato.
- **Indice:** l'indice Vertex resta uno solo. La sync blocca tutti i target in `AGENT_SYNC_TARGETS` (default `preview`, allow-list chiusa di coppie database e namespace) prima di toccare Vertex e marca ciascuno dopo. Prima di bloccare legge tutti gli stati: un target occupato o non valido ferma la sync senza scritture. Se un lock fallisce comunque, i lock confermati vengono rilasciati con i loro stamp; quello dall'esito incerto resta spento. Uno stamp fallito lascia spento quel target. Ogni stamp registra i target della sync (`indexTargets`), e una sync che ne esclude uno si rifiuta: togliere un ambiente dalla sync è un passo esplicito dell'operatore. La sync gira anche ogni notte alle 03:30 UTC (GitHub Actions, non un cron Vercel: il runtime non riceve permessi di scrittura): rifà test, typecheck, lint e build, e se i dati non cambiano non scrive su Vertex; durante il lock, di pochi secondi, l'API risponde 503. Il recupero legge tutti gli stati prima di scrivere: si ferma se un marcatore è di un altro proprietario o se non ne trova nessuno, e agisce solo sui target del proprietario indicato.
- **Limiti:** la pagina è statica e il gate si valuta al build: cambiare gli interruttori richiede un nuovo deploy, e il kill switch a runtime resta `control`. I limiti di D-043 valgono anche in produzione ma non fermano un abuso da IP diversi, che può esaurire il tetto giornaliero; serve un limite davanti alla route: Vercel Firewall con un rate limit, scelto da Giovanni il 27 novembre, attivo prima dell'accensione. Lo scambio di identità resta prima dei limiti: la cache lo riduce, non lo elimina. Stress e verifica restano solo Preview.
- **Consegna:** [runbook di produzione](reports/2026-11-27-production-wiring.md).
- **Data:** 2026-11-27

### D-048 — Review della sync affidata a una routine cloud con Claude Sonnet
- **Stato:** decisa da Antonio il 2026-11-28; implementata da Claude. Aggiorna D-047 sul punto dell'approvazione.
- **Contesto:** l'environment `agent-index-sync` chiede l'approvazione di un reviewer a ogni sync, e con la sync notturna e i push dei dati ogni esecuzione restava ferma ad aspettare Antonio. La prima sync (28/11) ha anche mostrato che il provider WIF `github-sync/paghi-tu-main` si aspettava il subject GitHub nel formato vecchio, mentre il repository usa quello immutabile (`repo:Z3roS4n@77356966/paghi-tu@1428472425:environment:agent-index-sync`): condizione e binding del service account `paghi-sync` aggiornati lo stesso giorno.
- **Scelta:** il reviewer obbligatorio resta (Antonio) e resta la regola che accetta solo `main`. L'approvazione la dà una routine cloud di Claude Code con Sonnet, ogni 3 ore, con le istruzioni in [`.claude/routines/review-sync-indice.md`](../routines/review-sync-indice.md): trova le run in attesa, legge il diff dei percorsi della sync dall'ultima sync riuscita e approva o rifiuta il deployment con il motivo nel commento. Approva senza leggere solo quando il diff è vuoto; rifiuta su segreti, controlli della sync o del workflow indeboliti, dipendenze sospette, dati cancellati o corrotti, testo rivolto a un modello, giudizi su partiti e persone, diff troppo grandi o non valutabili. Una prima versione con una chiamata all'API dentro GitHub Actions è stata scartata lo stesso giorno: Antonio vuole una routine, senza chiavi Anthropic nel repository.
- **Limiti:** la routine approva con l'identità GitHub di Antonio, quindi il controllo umano diventa una review automatica; un modello può essere ingannato da testo scritto apposta. Restano la condizione WIF (solo `main`, solo questo workflow, solo questo environment), i test del job `validate` e i controlli interni della sync. Una sync dopo un push aspetta al massimo 3 ore; Antonio può sempre approvare a mano.
- **Data:** 2026-11-28
