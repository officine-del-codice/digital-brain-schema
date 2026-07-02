# Digital Brain Schema

L'architettura cognitiva dietro gli agenti Officine del Codice.

Questo repo descrive concetti architetturali. Non contiene il codice sorgente del sistema in produzione. È deliberatamente il repo più leggero dei tre: comunica una visione di sistema al livello che serve a un partner tecnico per valutare la maturità architetturale, non un pacchetto da installare o clonare.

## I quattro livelli

```mermaid
flowchart TB
    subgraph L1["Livello 1 — Human-over-the-loop"]
        H["Persona che detiene la decisione finale.
        Definisce direzione, priorità, limiti.
        Non esegue il lavoro operativo."]
    end

    subgraph L2["Livello 2 — Digital Brain"]
        DB["Memoria persistente e stato condiviso.
        Ciò che il sistema sa, ha deciso,
        ha imparato nel tempo."]
    end

    subgraph L3["Livello 3 — Agenti AI"]
        A1["Agente ruolo A"]
        A2["Agente ruolo B"]
        A3["Agente ruolo C"]
    end

    subgraph L4["Livello 4 — Team human-in-the-loop"]
        T["Persone che verificano, integrano,
        intervengono sui casi che richiedono
        giudizio umano diretto nel flusso."]
    end

    H -- "direzione, priorità" --> DB
    DB -- "contesto, memoria" --> A1
    DB -- "contesto, memoria" --> A2
    DB -- "contesto, memoria" --> A3
    A1 -- "scrive stato" --> DB
    A2 -- "scrive stato" --> DB
    A3 -- "scrive stato" --> DB
    A1 -- "gate, verifica" --> T
    A2 -- "gate, verifica" --> T
    A3 -- "gate, verifica" --> T
    T -- "conferma, correzione" --> DB
    T -- "segnali, escalation" --> H
```

**Livello 1 — Human-over-the-loop.** La persona (o il piccolo gruppo) che tiene la direzione del sistema. Non esegue task operativi, decide cosa il sistema deve fare e dove sta il limite di ciò che può fare da solo. È il livello che risponde del risultato complessivo, non di ogni singola esecuzione.

**Livello 2 — Digital Brain.** Lo strato di memoria persistente che tutti gli altri livelli condividono: cosa è stato deciso, cosa è stato imparato, qual è lo stato corrente dei processi in corso. Senza questo strato, ogni agente riparte da zero a ogni esecuzione e il sistema non accumula niente nel tempo.

**Livello 3 — Agenti AI.** I ruoli agente che eseguono il lavoro operativo, ciascuno con un perimetro dichiarato. Leggono dal Digital Brain per avere contesto, scrivono al Digital Brain per lasciare traccia di ciò che hanno fatto, e passano al livello 4 nei punti dove serve un gate umano.

**Livello 4 — Team human-in-the-loop.** Persone che restano dentro il flusso operativo, non sopra di esso: verificano l'output di un agente prima che diventi definitivo, intervengono sui casi limite, e alimentano il Digital Brain con correzioni che gli agenti da soli non avrebbero prodotto.

## Principi

**La memoria è uno strato, non un dettaglio implementativo.** Un sistema multi-agente che non condivide uno stato persistente esplicito non è un sistema, è una collezione di esecuzioni isolate. Il Digital Brain esiste come livello a sé perché è ciò che rende un agente capace di sapere cosa è successo prima, non solo di eseguire un compito nel presente.

**Il gate umano si dimensiona sul rischio, non sulla sfiducia nel modello.** Il livello 4 non esiste perché gli agenti "non sono abbastanza bravi": esiste perché alcune decisioni hanno un costo di errore che giustifica una persona nel flusso, indipendentemente da quanto l'agente sia affidabile in media. Dimensionare i gate sul rischio reale, non applicarli ovunque per prudenza generica, è ciò che rende il sistema veloce dove può esserlo e sicuro dove deve esserlo.

**La direzione resta umana, l'esecuzione si automatizza.** Il livello 1 non scompare mano a mano che il sistema matura: la sua funzione (decidere cosa contare come successo, dove sta il limite, quali rischi sono accettabili) non è delegabile a un agente senza spostare altrove la responsabilità della decisione. Ciò che si automatizza è il lavoro operativo del livello 3, non il giudizio del livello 1.

**I quattro livelli comunicano attraverso contratti espliciti, non attraverso convenzioni implicite.** Ogni freccia nel diagramma è un'interfaccia dichiarata (cosa passa da un livello all'altro, in che forma), non un accoppiamento informale. Questo è ciò che permette a un livello di evolvere (nuovi agenti, nuove persone nel team, nuove priorità dal livello 1) senza dover riscrivere gli altri tre.

## Cosa questo repo non descrive

Non descrive quali agenti specifici esistono, come sono orchestrati tecnicamente, quali strumenti usano, o come è implementato il Digital Brain (database, formato, infrastruttura). Questi sono dettagli del sistema in produzione di Officine del Codice, non concetti architetturali generalizzabili.

## Licenza

CC-BY, vedi `LICENSE`. Puoi riusare e adattare questo materiale, anche a scopo commerciale, a condizione di attribuire la fonte.

---

[officinedelcodice.com](https://officinedelcodice.com)
