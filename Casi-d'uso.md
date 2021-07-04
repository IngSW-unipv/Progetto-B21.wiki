## UC1: Creazione ed inserimento nickname

Il giocatore avvia il gioco, inserisce un nickname (che dovrà essere reinserito ad ogni futuro avvio del gioco) e seleziona la modalità con la quale vorrà giocare.

**SCENARI ALTERNATIVI**: 

  1. Il giocatore non inserisce il proprio nickname prima di selezionare un pulsante relativo alle due modalità di gioco(singleplayer o multiplayer):

      Viene mostrato un messaggio di errore, in cui si invita il giocatore a inserire il proprio nickname prima di continuare.


***

## UC2: Creazione o accesso ad una lobby

Il giocatore accede all'account, decide la modalità della partita e crea una lobby pubblica o accede ad una lobby esistente, inserendo l'indirizzo IP della partita.

***

## UC3: Gioca in modalità Singleplayer

**PORTATA:** Gioco "scopone scientifico".

**LIVELLO:** Obiettivo Utente.

**ATTORE PRIMARIO**: Giocatore.

**PARTI INTERESSATE**: Il giocatore.

**PRE-CONDIZIONI**: Il gioco deve essere aggiornato all'ultima versione disponibile e il giocatore deve aver inserito il proprio nickname.

**GARANZIA DI SUCCESSO**: Vengono mostrate le mosse del giocatore e dei tre bot e alla fine viene calcolato e mostrato il punteggio finale, definendo il team vincitore.

**SCENARIO PRINCIPALE DI SUCCESSO**: 
  1. Il giocatore inserisce il proprio nickname nell'apposita area di testo.
  2. Il giocatore fa un click sulla scritta "SINGLEPLAYER".
  3. Vengono creati automaticamente 3 bot, di cui uno farà squadra con il giocatore.
  4. La partita ha inizio.
  5. Il giocatore effettua la propria mossa facendo un click sulla carta e, se presente, sulla/e carta/e da prendere premendo il pulsante "INVIO" sulla destra (entro 20 secondi dall'inizio del proprio turno)
  6. I restanti 3 bot effettuano le proprie mosse.
  7. Una volta terminate le carte in gioco, la _smazzata_ termina.
  8. Viene calcolato il punteggio parziale delle due squadre.
  9. Viene avviato un timer di 10 secondi, dopo il quale viene avviata la prossima _smazzata_

  _Vengono ripetuti i punti 5,6,7,8,9 finché una delle due squadre non raggiunge il punteggio prestabilito._

  10. La partita termina e viene mostrata la squadra vincitrice.

**SCENARI ALTERNATIVI**: 

  1. Il giocatore non fa click sulla carta che vuole giocare prima di premere il pulsante "INVIO":

      Viene mostrato un messaggio di errore, in cui si invita il giocatore a cliccare sulla carta che si vuole giocare prima di premere il pulsante.

  2. Il giocatore seleziona una carta che non può prendere:

      Viene mostrato un messaggio di errore, indicando che quella mossa non la può effettuare.

**REQUISITI SPECIALI:** 
* Interfaccia utente grafica e testuale.


## UC3: Gioca in modalità Multiplayer

**PORTATA:** Gioco "scopone scientifico".

**LIVELLO:** Obiettivo Utente.

**ATTORE PRIMARIO**: Giocatore.

**PARTI INTERESSATE**: 4 Giocatori.

**PRE-CONDIZIONI**: Il gioco deve essere aggiornato all'ultima versione disponibile e i giocatori devono essere 4.

**GARANZIA DI SUCCESSO**: Viene calcolato e mostrato il punteggio finale, definendo la coppia di giocatori vincitrice.

**SCENARIO PRINCIPALE DI SUCCESSO**: 

  1. Il giocatore inserisce il proprio nickname nell'apposita area di testo.
  2. Il giocatore fa un click sulla scritta "MULTIPLAYER".
  3. Vengono creati automaticamente 3 bot, di cui uno farà squadra con il giocatore.
  4. La partita ha inizio.
  5. Il giocatore effettua la propria mossa facendo un click sulla carta e, se presente, sulla/e carta/e da prendere premendo il pulsante "INVIO" sulla destra (entro 20 secondi dall'inizio del proprio turno)
  6. I restanti 3 giocatori effettuano le proprie mosse.
  7. Una volta terminate le carte in gioco, la _smazzata_ termina.
  8. Viene calcolato il punteggio parziale delle due squadre.
  9. Viene avviato un timer di 10 secondi, dopo il quale viene avviata la prossima _smazzata_

  _Vengono ripetuti i punti 5,6,7,8,9 finché una delle due squadre non raggiunge il punteggio prestabilito._

  6. La partita termina e viene mostrata la squadra vincitrice.

**SCENARI ALTERNATIVI**: 

  1. Almeno uno dei 4 giocatori chiude la connessione (per qualsiasi motivo):

      Il sistema continua a decrementare il timer e dunque, per il/i giocatore/i in questione, viene effettuata la mossa automatica (come dei bot).

**REQUISITI SPECIALI:** 
* Interfaccia utente grafica e testuale.


