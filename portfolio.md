---
name: Complete Maze
tagline: Disegna un labirinto, e la BFS trova la via
description: Editor di labirinti in Tkinter con risolutore BFS animato, dove disegni i muri, scegli partenza e arrivo e vedi il percorso colorarsi passo per passo. Il primo progetto con interfaccia grafica.
highlight: BFS animata · Tkinter · prima GUI
stack:
  linguaggi: [Python]
types: [game, tool]
priority: 5
status: finished
start_date: 2019-09
end_date: 2019-12
---

Un editor di labirinti in Tkinter con un risolutore BFS che mostra il percorso mentre lo trova.

## Contesto

L'ho scritto al secondo anno di superiori: il primo progetto in cui provavo a costruire qualcosa con un'interfaccia grafica vera, e non solo un programma che stampa righe.

L'idea era semplice e completa: un editor dove disegni il labirinto, e un risolutore che trova la strada. Tutto in una finestra, senza file da caricare.

È il primo progetto ufficiale che ho creato: l'ho scritto dopo sei mesi di programmazione, ed è il punto da cui si capisce quanto è cambiato il resto.

## Il mio ruolo

Progetto personale, interamente mio: l'interfaccia, la griglia, l'editor e l'algoritmo di ricerca.

## Video

La dimostrazione registrata all'open day: https://www.youtube.com/watch?v=YonsX9rwZJw

![Editor di labirinti con il percorso trovato](https://raw.githubusercontent.com/TechAle/CompleteMaze/master/docs/screenshots/demo.gif)

## Cosa fa

- **Disegna**: si clicca su una cella per alternare muro e spazio libero, con una griglia che parte da 10×10.
- **Scegli gli estremi**: `z` mette la partenza, `x` l'arrivo, `c` pulisce tutto.
- **Ridimensiona**: si scrive un numero e si preme Invio per cambiare la dimensione della griglia.
- **Risolvi**: `p` avvia la ricerca; le celle visitate diventano verdi una dopo l'altra, e quando l'arrivo viene raggiunto il percorso diventa rosso.
- **Muovi la partenza**: con `w`, `a`, `s`, `d` si sposta il punto di partenza di una cella.

## Architettura

Un file solo, `main.py`, con la classe `main` che costruisce la finestra Tkinter e il canvas. La griglia è una lista di dizionari, uno per cella, con coordinate e colore; le celle sono indicizzate con `riga × righe + colonna`, così i quattro vicini sono quattro somme: `+1`, `−1`, `+rows`, `−rows`.

Il risolutore è una **BFS**: una coda di celle da visitare, un dizionario che ricorda da dove si è arrivati, e la ricostruzione del percorso all'indietro quando si tocca l'arrivo. Il disegno viene aggiornato a ogni cella visitata, ed è quello che rende visibile la ricerca.

## Perché è interessante

**BFS invece di DFS, e la differenza si vede.** Con una ricerca in profondità il primo percorso trovato sarebbe stato uno qualsiasi; con la BFS il primo che arriva è il più corto. In un labirinto disegnato a mano la differenza è evidente, e scegliere l'algoritmo giusto è stata la prima decisione di questo tipo che ho preso.

**L'animazione non è decorazione.** Colorare le celle visitate mentre la ricerca procede serve a capire come lavora l'algoritmo: si vede l'esplosione a onde, e si vede quando la strada si chiude. È la stessa cosa che oggi farei in un debugger, fatta con un canvas.

**Un progetto intero, piccolo.** Interfaccia, input da mouse e tastiera, struttura dati, algoritmo e disegno: tutto in un file da dieci kilobyte, scritto da chi programmava da sei mesi.

## Scelte tecniche

- **Griglia come lista piatta**: un solo array con indice calcolato, invece di una matrice: i vicini si trovano con quattro somme e non serve gestire due dimensioni.
- **Colore come stato**: la cella è muro, spazio, visitata o percorso, e il colore è lo stato. Semplice da leggere e da disegnare.
- **Ricostruzione all'indietro**: ogni cella visitata salva da dove è arrivata, quindi il percorso si ricava risalendo, senza tenere traccia di tutti i cammini.
- **Aggiornamento del canvas durante la ricerca**: `update_idletasks` a ogni passo, per vedere l'avanzamento invece di attendere la fine.

## Stato e limiti

Progetto concluso: ha funzionato per l'open day e per imparare.

I limiti, onesti: è un file unico da dieci kilobyte con variabili globali, e oggi lo dividerei in classi; l'ho commentato io stesso come "funziona ma è ottimizzato male", perché ridisegna tutta la griglia a ogni cella visitata; nel repository è finita anche la cartella `venv`, che non andrebbe versionata; e non ci sono test, perché la verifica era disegnare un labirinto e guardare.
