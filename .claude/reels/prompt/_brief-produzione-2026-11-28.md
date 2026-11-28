# Brief di produzione dei reel R42-R46 e R48-R52 (28/11/2026)

Brief comune per le conversazioni di Animatio (brand `paghi-tu`) che montano un reel a testa. La scheda del reel è in
`/Users/z3ros4n/Documents/github/paghi-tu/.claude/reels/idee/`; il numero del reel e il progetto sono nel messaggio
che ti ha mandato qui. Le scelte sono già fatte dal titolare: non usare «chiedi», esegui.

## Prima di fare qualsiasi cosa, leggi tutto
1. `/Users/z3ros4n/Documents/github/paghi-tu/.claude/reels/README.md`: formato, formato visivo D-032, montaggio
   pulito, tono, immagini, regole che non si saltano. **Sono le regole di montaggio in vigore.**
2. La scheda del tuo reel, per intero.
3. L'identità del brand `paghi-tu` in Animatio: tutte le regole `confermata`, più le quattro `proposta` sulla voce
   (voce-naturale-imperfetta, voce-sporcata-in-post, voce-chiusura-fonti, musica-sotto-udibile). Le quattro
   proposte sono approvate dal titolare con la prova su R32 e valgono come confermate.
4. Come riferimento della resa attesa, i progetti `paghi-tu/24-tasse` e `paghi-tu/29-energia-2027` (stessa ricetta di
   voce e musica). Non modificarli.

## Ricontrollo delle cifre (oggi, prima della voce)
- Riapri le pagine del sito e le fonti primarie indicate nella scheda, e ricontrolla ogni cifra. Il video dice quello
  che dicono il sito e la fonte oggi.
- Reel sulla legge di bilancio 2027 (R42, R43, R44, R45, R46, R52): controlla lo stato dell'esame dell'A.C. 3174-bis
  in Commissione Bilancio della Camera e se gli emendamenti approvati hanno cambiato l'articolo del reel. Se è
  cambiato, il video racconta il testo aggiornato e dice a che punto è l'esame.
- Se una cifra non torna o la fonte non si apre, non inventare e non arrotondare a schermo: togli la scena o la cifra,
  e scrivilo nella risposta finale.
- Non modificare i file del repo `paghi-tu`: le correzioni alla scheda le scrivi nella risposta finale.

## Montaggio
- Un solo progetto, quello indicato nel messaggio: `paghi-tu/NN-nome`. I sottotitoli sono la fascia Parole, accesi.
  Mai una copia «senza sottotitoli».
- Voce: Giulio, eleven_v3, stabilità 0, stile 0,6, una sola traccia. Copione parlato dalla «voce per Giulio» della
  scheda: raccordi parlati («Allora», «Quindi, ricapitolando»), un solo MAIUSCOLO, «…» prima della cifra chiave, cifre
  in lettere, la cifra chiave intera e le altre arrotondate, mai decimali a voce. Chiusura: «Le fonti le trovi in
  didascalia».
- Voce sporcata in post con la catena ffmpeg della regola voce-sporcata-in-post, prima di importarla nei media.
- Musica generata per il video, a volume circa 0,3 fino all'ultimo fotogramma (la fine si controlla con
  silencedetect).
- Formato visivo D-032: niente di piccolo, fotogramma pieno, 8-12 scene che cambiano con la voce, poche animazioni,
  un solo conteggio, al massimo un morph, prima il titolo e poi la cifra, continuità sui tagli, fonte sempre alla
  stessa altezza, «medie per residente» dove serve.
- Ritagli a carta con retino (componente `ritaglio-carta`), almeno 3, con fonte e licenza; nessun volto generato o
  modificato con l'AI; personaggi pubblici solo con foto vere con licenza, nome e ruolo. Niente ritagli già usati in
  altri video (regola immagini-per-video).
- Neutralità: nessun giudizio, nessuna causa che il sito non dà; partiti e persone in ordine alfabetico e con lo
  stesso spazio.
- Copertina del reel come per i precedenti.

## Prima di consegnare
- Consegna (render) del progetto, poi `video_guarda` sul video consegnato: trascrizione, tempi delle cifre, tagli. A
  ogni taglio, il fotogramma prima e quello dopo: se qualcosa salta senza motivo, correggi e rifai la consegna.
- Il testo dentro una barra che si disegna entra dopo la barra, mai prima.
- Durata 55-75 secondi.

## Limiti
- Le spese ElevenLabs e delle immagini per voce, musica, effetti e ritagli sono autorizzate.
- **Non programmare e non pubblicare su Instagram**: lo fa il titolare dopo aver visto il video.
- Altri reel di Paghi Tu si producono in parallelo nei progetti da `paghi-tu/31` a `paghi-tu/40`: non toccare
  progetti che non sono il tuo.

## Risposta finale
Progetto e percorso del render, durata, copertina; tabella delle cifre a schermo con valore, fonte e data del
controllo; cosa è cambiato rispetto alla scheda e perché; didascalia pronta con il blocco «Fonti:»; avvisi del
controllo del brand accettati; problemi aperti.
