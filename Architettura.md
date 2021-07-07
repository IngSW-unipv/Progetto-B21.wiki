L'architettura utilizzata a livello concettuale per questo progetto è del tipo MVC (Model - View - Controller)
Nello schema architetturale MVC l'applicazione viene suddivisa in tre gruppi principali di componenti: modelli, visualizzazioni e controller. Questo schema consente di realizzare la separazione delle competenze. Grazie all'uso di questo schema, le richieste dell'utente vengono indirizzate a un controller responsabile di interagire con il modello per eseguire le azioni dell'utente e/o recuperare i risultati delle query.

**Modello:**
Il modello è diviso in due modalità di gioco, singleplayer e multiplayer.

**Controller:**
Il controller gestisce l'accoppiamento tra GUI e modello.

**View:**
Gestisce la GUI


L'architettura RMI la usiamo per far comunicare due oggetti remoti tramite l'interfaccia. 

**Server:**
Il server usa un handler, unico per ogni client.

**Client:**
Il client invece usa un client.



L'architettura del progetto è basata su uno schema RMI. [Documentazione RMI](https://docs.oracle.com/javase/6/docs/technotes/guides/rmi/)


Il singleplayer è composto di 4 thread, ognuno per ogni giocatore che partecipa alla partita (Human o Bot che sia). I thread interagiscono tra di loro, andando a modificare lo stato del game, ovvero la board di gioco.

# Gestione SinglePlayer
[![singleplayer.png](https://i.postimg.cc/g268MYnT/singleplayer.png)](https://postimg.cc/sMsMxCPY)


# Gestione MultiPlayer


In pratica l'rmi serve a fare comunicare due oggetti remoti tramite un'interfaccia.

[![multiplayer.png](https://i.postimg.cc/CLYwr0mx/multiplayer.png)](https://postimg.cc/23cp3Pss)
