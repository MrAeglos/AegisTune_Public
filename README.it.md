<p align="center"><img src="img/icon.png" width="96" alt="AegisTune"></p>

<h1 align="center">AegisTune</h1>

<p align="center">
  <b>L'ottimizzatore di Windows per il gaming competitivo che dimostra quello che fa.</b><br>
  Un clic per tutti. Ogni singolo interruttore per gli esperti. Tutto si annulla, e si controlla.
</p>

<p align="center">
  <a href="https://github.com/MrAeglos/AegisTune_Public/releases/latest"><b>⬇ Scarica</b></a> ·
  <a href="README.md">English</a> ·
  <a href="https://github.com/MrAeglos/AegisTune_Public/issues/new/choose">Domande e problemi</a>
</p>

![AegisTune, Ottimizza in un clic](img/home-it.png)

*Dati di esempio: i risultati dipendono dal tuo PC e dal gioco.*

## Che cosa fa

AegisTune prepara un PC Windows per giocare: toglie ciò che rallenta il gioco o lo fa scattare, riduce la latenza e sistema driver video e impostazioni dei giochi. Ti dice anche che cosa frena davvero il tuo PC. È pensato per gli sparatutto competitivi, Call of Duty per primo, ma vale per qualsiasi gioco.

| | |
|---|---|
| **1. Analizza** | Legge processore, scheda video, memoria, Windows, giochi e anti-cheat, e prepara un elenco fatto per *quel* PC. Ciò che è già a posto non lo tocca |
| **2. Misura** | Una cattura di un minuto nel tuo gioco: è il punto di partenza |
| **3. Ottimizza** | Un clic, con il livello che scegli tu. Prima di ogni modifica salva il valore originale |
| **4. Controlla** | Una seconda cattura dice se va meglio. Se non ti convince, un clic rimette tutto com'era |

Per la maggior parte delle persone basta la prima pagina. La vista esperto apre il resto: ogni voce, una per una, con la spiegazione, il rischio e il suo interruttore.

## Perché è diverso

Molti ottimizzatori applicano un elenco di valori e chiedono di fidarsi. AegisTune fa il contrario:

- **Misura.** Cattura i frame nel tuo gioco prima e dopo e dice *meglio*, *peggio* o *nessuna differenza misurabile*, con un intervallo di confidenza al 95%. FPS, 1% low, 0,1% low, scatti, latenza vera.
- **Scrive solo ciò che Windows legge davvero.** Ogni valore di Windows e del driver NVIDIA nel catalogo è stato cercato nei file di sistema di Windows 11 e in quelli del driver. Decine di «tweak» famosi che nessun file legge sono fuori apposta.
- **Annulla tutto, e lo dimostra.** Il valore originale viene salvato *prima* di ogni modifica. Dopo «Annulla tutte le ottimizzazioni» AegisTune confronta il PC con la fotografia fatta alla prima apertura e dice se Windows è identico a prima. Restano installati solo i componenti Microsoft che mancavano ai giochi (Visual C++, DirectX, WebView2).
- **Conosce il tuo anti-cheat.** Ogni voce dice se va bene con Ricochet, Vanguard, FACEIT, EAC, EA Javelin e BattlEye. Quelle incompatibili con uno installato restano bloccate.
- **Guarda oltre Windows.** Driver video, impostazioni del gioco, BIOS, RAM, monitor, CPU sotto carico: spesso contano più di qualsiasi tweak.
- **Un solo file, piccolo.** Circa 12 MB, niente da installare prima, niente pubblicità, niente telemetria.

## Cosa c'è dentro

| | |
|---|---|
| **Ottimizza in un clic** | Windows, driver video e file dei giochi in un solo passo, con tre livelli: Sicuro, Competitivo, Estremo |
| **184 voci per Windows** | Energia, scheduler, interrupt, memoria, rete, input, servizi, privacy. Ognuna spiega cosa cambia, quanto è dimostrata e il rischio |
| **Pannello NVIDIA, AMD e Intel Arc** | Impostazioni scritte direttamente nel driver e rilette per conferma; su NVIDIA globali e per gioco |
| **I tuoi giochi** | Trova i giochi installati su tutti i dischi, con consigli per 24 titoli competitivi, e preset grafici per Call of Duty e quasi tutti gli altri, che prima fanno una copia del file |
| **Misura e confronta** | Catture con un tasto, analisi degli scatti che cerca il driver o il programma responsabile, storico di ciò che ha funzionato *sul tuo PC* |
| **Latenza DPC/ISR** | Quale driver occupa quale core, e un clic per bilanciare |
| **BIOS** | Vedi subito le voci consigliate per il tuo processore. Se scarichi il file del BIOS della tua scheda madre, AegisTune lo apre da solo e dice dove trovarle, con i valori di adesso dove la scheda li lascia leggere a Windows. Tensioni, frequenze e timing della RAM non si toccano mai |
| **Salute del PC** | RAM sotto la sua velocità, monitor non alla frequenza massima, Curve Optimizer instabile, reset del driver, Secure Boot mancante |
| **Game Booster** | Aiutante facoltativo: dà precedenza al gioco, calma i programmi in background e rimette tutto a posto quando esci |

![Ogni voce, una per una](img/windows-it.png)

| BIOS, letto e spiegato | Annulla, voce per voce |
|---|---|
| ![BIOS](img/bios-it.png) | ![Ripristino](img/restore-it.png) |

*Le immagini mostrano dati di prova, non un PC vero.*

## Scaricarlo e iniziare

1. Scarica `AegisTune.exe` dall'[ultima versione](https://github.com/MrAeglos/AegisTune_Public/releases/latest).
2. Aprilo. Windows può mostrare «PC protetto da Windows». Lo fa con i file che non conosce ancora, e questo non ha un certificato di firma a pagamento: non vuol dire che ha trovato un virus. Scegli **Ulteriori informazioni → Esegui comunque**, oppure controlla prima il file, vedi sotto.
3. Chiedi la licenza dalla prima pagina. Quando arriva premi **Ottimizza ora**, riavvia, gioca.

**Se *Esegui comunque* non c'è,** quasi certamente è acceso Controllo intelligente delle app, cioè Smart App Control (Sicurezza di Windows → Controllo delle app e del browser). Blocca ogni programma che Microsoft non conosce ancora e che non ha un certificato, quindi AegisTune si apre solo se lo spegni. Così però scende la protezione di tutto il PC. Con gli ultimi aggiornamenti di Windows poi si può riaccendere, ma non se i dati di diagnostica facoltativi sono spenti: in quel caso bisogna reimpostare Windows. La scelta è tua.

**Serve** Windows 10 o 11 a 64 bit, con diritti di amministratore. Vanno bene anche i Windows alleggeriti: AegisTune applica solo ciò che manca e ripara i danni più comuni, come servizi essenziali spenti e componenti mancanti.

**Licenza.** AegisTune funziona con una licenza personale legata al PC. Per chiederla scrivi un soprannome nella prima pagina e premi **Chiedi la licenza**: la richiesta è privata e, quando viene accettata, la licenza arriva nell'app e si attiva da sola. Quando una licenza scade, AegisTune annulla le sue modifiche e Windows torna com'era. Senza licenza puoi comunque annullare tutto.

**Controllare il file.** In PowerShell, `Get-FileHash .\AegisTune.exe` deve dare il valore in fondo alle note di versione, lo stesso di `SHA256SUMS.txt`. Maiuscole e minuscole non contano.

**Aggiornamenti.** AegisTune avvisa quando esce una versione nuova, dice che cosa cambia e la installa con un clic. Accetta solo file firmati dall'autore.

## Sicurezza

- Ogni valore originale viene annotato prima di cambiarlo. Se Ripristino configurazione di sistema è acceso, c'è anche un punto di ripristino di Windows.
- Dopo le modifiche che chiedono un riavvio, se Windows non arriva bene al desktop per due volte di fila si annullano da sole all'avvio dopo. Se Windows parte solo in modalità provvisoria, si annullano quando accedi lì.
- Secure Boot, TPM, firma dei driver, protezione in tempo reale di Defender e servizi degli anti-cheat non vengono mai spenti. Le poche voci che riducono una protezione lo dicono (Competitivo: integrità della memoria spenta, niente ispezione di rete di Defender, cartelle dei giochi fuori dalle sue scansioni; Estremo: mitigazioni del processore spente), e niente cambia finché non confermi.
- Windows Update continua a funzionare, ma dal livello Competitivo in su non cerca più gli aggiornamenti da solo a orari fissi: aprilo ogni tanto da Impostazioni. Il livello Sicuro lascia stare questi controlli. Si può anche mettere in pausa mentre giochi.
- Prima di ogni versione, tutte le voci che lì si possono provare vengono applicate e annullate su due Windows Server usa e getta (2022 e 2025). Ogni valore toccato nel registro, i servizi, l'avvio, i piani energetici e le attività pianificate devono tornare identici, altrimenti la versione non esce.

## Domande

**Quanti FPS guadagno?** Dipende dal PC. Se il limite è già la scheda video, nessun tweak di Windows sposta quel tetto: AegisTune lo dice e mostra che cosa lo sposta. Per questo misura invece di promettere.

**Rischio il ban?** AegisTune non legge e non cambia la memoria del gioco, non ci inserisce niente e non installa driver di sistema suoi. Cambia impostazioni di Windows, del driver e del gioco che potresti cambiare a mano. Nessuno può garantire che cosa decide chi fa l'anti-cheat, quindi le voci che danno problemi sono bloccate.

**E con una scheda AMD o Intel Arc?** I pannelli parlano con il driver attraverso le interfacce ufficiali dei produttori. Sono nuovi e provati solo con un driver simulato, non ancora su una scheda vera. Ogni modifica si annulla da Ripristino; se qualcosa non torna, [segnalalo](https://github.com/MrAeglos/AegisTune_Public/issues/new/choose).

**Manda dati da qualche parte?** Solo quando chiedi la licenza: il soprannome che scegli e il codice del PC, un'impronta della scheda madre senza dati personali. Vanno a un servizio privato, ospitato da Cloudflare, che può leggere solo l'autore; come ogni sito vede anche il tuo indirizzo IP, che non viene registrato. Una richiesta si cancella appena l'app ritira la risposta, e comunque dopo 90 giorni. Nient'altro esce dal PC. Per il resto va in rete solo per cercare la risposta alla tua richiesta, per cercare gli aggiornamenti, per elencare e scaricare il driver NVIDIA che scegli (e il programma che serve ad aprirlo), i componenti Microsoft che mancano ai giochi o un'app di Windows che rimetti, per la prova della linea che avvii tu e per il ping mostrato tra i dati del PC.

**C'è il codice sorgente?** No. Qui trovi il programma, le note di versione e l'assistenza.

---

<sub>© MrAeglos. Tutti i diritti riservati. Le licenze dei componenti di terze parti sono nell'app, in Impostazioni. Call of Duty, NVIDIA, AMD, Intel e gli altri nomi appartengono ai rispettivi proprietari, che non hanno rapporti con AegisTune.</sub>
