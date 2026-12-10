# eserciziario-uni-release
Eserciziario da terminale per Programmazione, Architettura e Logica (macOS, Windows, Linux)

Ciao, sono Cesare e sono anche io uno studente del primo anno. In vista della sessione, sia per necessità sia per divertimento, ho creato un programma in cui ho raccolto 1.284 esercizi divisi tra Programmazione, Architettura e Logica. Tramite varie funzioni implementate nel programma sarete in grado di studiare ed esercitarvi su tutti gli argomenti affrontati in questi 3 mesi di corsi.

All'interno si trovano:
- Esercizi caricati su Virtuale (presi dalle slide, assegnati per casa ed estrapolati dalle prove d'esame)
- Esercizi svolti in aula rielaborati sotto forma di tracce da svolgere in stile esame e quelli tratti dai libri consigliati dai docenti a inizio corso (Problem Solving with C++ di Savitch, Architettura dei calcolatori un approccio strutturale di Tanenbaum). Per Architettura, oltre al materiale dei docenti, ho inserito anche le flashcard create dai miei appunti presi durante le lezioni, che coprono tutti gli argomenti affrontati.

Per quanto riguarda le soluzioni, buona parte degli esercizi contiene la soluzione direttamente dentro il programma.

In sostanza se tu pensi a un esercizio sicuramente lo trovi qua dentro. Gli esercizi coprono l'intero programma e per i più intraprendenti, ho incluso anche esercizi che alzano l'asticella oltre il livello d'esame.
La selezione degli esercizi è catalogata tramite diversi tipi di etichette, a mio parere le più utili sono le seguenti: Materia, Tipo (Esercizi/Domande di teoria), Argomento, Fonte (Esami, Esercitazioni, Libro...) e Difficoltà. Più altre etichette create per andare ancora più nello specifico. In fondo al file trovi la divisione delle materie in maniera dettagliata.


Se vi interessa provarlo, vi lascio una versione demo insieme a una guida in cui sono spiegate nel dettaglio tutte le funzioni del programma e i passaggi per avviarlo su Windows, Mac e Linux.


Per chi fosse interessato alla versione completa con tutti i 1.284 esercizi ho messo una cifra simbolica per coprire il costo dei libri, le diverse ore impiegate per lo sviluppo del programma e soprattutto la mega rottura di cazzo nel selezionare, recuperare e formattare gli esercizi.
I prezzi sono:
- 9.67 euro per la licenza singola
- 14.67 euro per l'acquisto in coppia
- 24.67 euro per un gruppo da 4 persone.
Se siete interessati scrivetemi pure in privato; come metodo di pagamento accetto PayPal.

In seguito vi verrà data una chiave per sbloccare gli esercizi: ogni chiave è legata a 1 singolo PC.



FILTRI COMBINABILI A CASCATA NEL PROGRAMMA:
Materia → Modulo → Tipo (Esercizio / Teoria) → Argomento → Tipologia → Fonte → Difficoltà (Tutte / Facile / Media / Difficile) → Modalità (Solo da completare / Tutti incluso ripasso)

1. PROGRAMMAZIONE (254)

Modulo: Corso Unico
├── [Esercizio]
│   ├── Alberi → Gestione di alberi binari
│   ├── Array → Algoritmi su array
│   ├── Classi → Classi e incapsulamento
│   ├── Ereditarietà → Ereditarietà e derivazione
│   ├── Fondamenti → Fondamenti e strutture
│   ├── Liste → Operazioni su liste concatenate
│   ├── Puntatori → Puntatori e memoria dinamica
│   ├── Ricorsione → Funzioni e algoritmi ricorsivi
│   └── Stringhe → Elaborazione di stringhe
├── [Teoria]
│   └── Teoria C++ → Domande teoriche su C++ e memoria
└── Fonti: Prof_DaSvolgere • Prof_Svolti • Libro_Savitch


2. ARCHITETTURA DEGLI ELABORATORI (713)

MODULO 1
├── [Esercizio]
│   ├── Rappresentazione dell'informazione
│   │   ├── Conversione numeri
│   │   ├── Operazioni di somma e sottrazione
│   │   ├── Rappresentazione Big-Endian e Little-Endian
│   │   ├── Rilevare e correggere errori
│   │   └── Schema interno ALU Hack e flag di controllo
│   ├── Porte logiche e circuiti combinatori
│   │   ├── Costruzione delle porte logiche
│   │   ├── Espressioni booleane
│   │   ├── Mappe di Karnaugh
│   │   ├── Progettazione Half Adder, Full Adder e comparatore
│   │   └── Tabelle di verità, mintermini e forme canoniche
│   ├── Organizzazione degli elaboratori
│   │   └── Ciclo Fetch-Decode-Execute e flusso sui bus
│   └── Microarchitettura
│       ├── Diagramma temporale di una pipeline
│       └── Simulazione accessi Direct-Mapped Cache
└── [Teoria]
    ├── Rappresentazione dell'informazione
    │   ├── Codici correttori
    │   ├── La ALU e l'Aritmetica dell'Architettura Hack
    │   ├── Numeri decimali
    │   └── Rappresentazione dell'informazione
    ├── Porte logiche e circuiti combinatori
    │   ├── Array logico programmabile (PLA)
    │   ├── Mappe di Karnaugh e Minimizzazione
    │   └── Porte logiche e circuiti combinatori
    ├── Circuiti sequenziali
    │   └── Circuiti sequenziali
    ├── Organizzazione degli elaboratori
    │   ├── Altri componenti Hardware
    │   ├── Control Unit
    │   └── Organizzazione degli elaboratori
    └── Microarchitettura
        ├── Microarchitettura
        ├── Pipeline
        ├── Richiamo sull'ALU
        └── Struttura della Cache, Coerenza e Paginazione

MODULO 2
├── [Esercizio]
│   ├── Il Livello ISA
│   │   ├── Calcolo capacità istruzioni con opcode espandibile
│   │   └── Ricezione di un interrupt o di un trap
│   ├── ISA Hack
│   │   └── Programmi in Assembly Hack (.asm)
│   ├── L'Assemblatore Hack
│   │   └── Costruire la Symbol Table
│   ├── CPU Hack
│   │   ├── Disegnare l'architettura del Program Counter
│   │   └── Disegnare l'architettura di CPU Hack
│   ├── Chip Memory Hack
│   │   └── Disegnare l'architettura del Chip Memory
│   ├── Computer Hack
│   │   └── Esercizi sull'architettura Computer Hack
│   ├── Virtual Machine Hack
│   │   ├── Evoluzione dello stack della Virtual Machine Hack
│   │   ├── Scrivere funzioni in linguaggio VM Hack (.vm)
│   │   └── Tradurre espressioni aritmetico-booleane sulla pila
│   └── Livello del Sistema Operativo (SO)
│       ├── Allocazione segmenti in memoria (First Fit vs Best Fit)
│       ├── Evoluzione record di attivazione sullo stack
│       ├── Rilocazione Linker e Dynamic Linking
│       ├── Simulazione memoria virtuale paginata (Page Fault, Swapping, Dirty Bit)
│       └── Traduzione indirizzi virtuali-fisici con MMU e Tabella Pagine
└── [Teoria]
    ├── Il Livello ISA
    │   ├── Instruction Set Architecture
    │   ├── Tipiche Istruzioni del Livello ISA
    │   └── Trap, Interrupt e Memoria virtuale
    ├── ISA Hack
    │   ├── Architettura, Linguaggio Assembly e Livello ISA
    │   ├── Assembly Hack
    │   └── Bit di Stato, Registro PSW e CPU Hack
    ├── L'Assemblatore Hack
    │   └── Symbol Table
    ├── CPU Hack
    │   └── Teoria su CPU Hack e Program Counter
    ├── Chip Memory Hack
    │   └── Teoria su Chip Memory Hack
    ├── Computer Hack
    │   └── Dalle Variabili Assembly alla Realizzazione del Computer Hack
    ├── Virtual Machine Hack
    │   └── Assembly VM Hack
    └── Livello del Sistema Operativo (SO)
        ├── Memoria Virtuale e Fisica, Pagine, MMU, Page Fault e Dirty Bit
        └── Segmentazione e Linking

Fonti complessive (Mod 1 e Mod 2): Esami • Libro • Mod1_DaSvolgere • Mod1_Svolti • Mod2_DaSvolgere • Mod2_Svolti • Checklist


3. LOGICA (317)

├── Logica (6 CFU)
│   ├── [Esercizio] → Proposizionale • Primo Ordine • Insiemi • Induzione • Ricorsione
│   └── [Teoria] → Teoria di Logica
├── Algebra (9 CFU — Extra)
│   ├── [Esercizio] → Tavole di Cayley • Gruppi e Morfismi • Vero / Falso
│   └── [Teoria] → Teoria di Algebra
├── Fuori Programma
│   └── Non Classificato → Altro Logica
└── Fonti: Esami_2023_2026 • Laboratori


=== LEGENDA DELLE ETICHETTE ===

[PROGRAMMAZIONE]
- Prof_DaSvolgere  -> Esercizi caricati su Virtuale dal docente da svolgere autonomamente (esercitazioni / compiti per casa).
- Prof_Svolti      -> Esercizi svolti e commentati a lezione dal docente, riformattati come tracce da risolvere in stile esame.
- Libro_Savitch    -> Esercizi tratti dal libro consigliato del corso ("Problem Solving with C++" di Walter Savitch).

[ARCHITETTURA DEGLI ELABORATORI]
- Esami            -> Tracce estrapolate dalle prove d'esame degli anni passati.
- Libro            -> Esercizi presi dal manuale consigliato (Architettura dei calcolatori, un approccio strutturale di Tanenbaum).
- Mod1_DaSvolgere  -> Esercizi del Modulo 1 caricati su Virtuale dai docenti da svolgere per allenamento.
- Mod1_Svolti      -> Esercizi del Modulo 1 svolti in aula dai docenti e trasformati in tracce da risolvere.
- Mod2_DaSvolgere  -> Esercizi del Modulo 2 caricati su Virtuale dai docenti da svolgere per allenamento.
- Mod2_Svolti      -> Esercizi del Modulo 2 svolti in aula dai docenti e trasformati in tracce da risolvere.
- Checklist        -> Flashcard e domande generali

[LOGICA]
- Esami_2023_2026  -> Tracce estrapolate dagli esami ufficiali svolti tra il 2023 e il 2026.
- Laboratori       -> Esercizi presi dalle schede di laboratorio / esercitazioni pratiche del corso.
- Non Classificato -> Altro Logica (sotto "Fuori Programma"): quesiti di vecchie raccolte o argomenti non più nel programma attuale da 6 CFU, lasciati come allenamento extra.
