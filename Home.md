# Un client
Un client indica genericamente un qualunque componente che accede ai servizi o alle risorse di un'altra componente detta server. In questo contesto si può quindi parlare di client riferendosi all'hardware oppure al software. Esso fa parte dunque dell'architettura logica di rete detta client-server.
# Un server
un server è una componente di un sistema informatico che si occupa di fornire dei servizi, e ha come caratteristica quella di restare sempre in ascolto Come nel client, anche il server ha bisogno di un suo Datagram Packet ma in questo caso si occuperà di rispedire lo stesso messaggio. Necessito ugualmente del DatagramPacket con il buffer
## Il Socket
Alla base della creazione di una chat UDP tra client e server c'è l'utilizzo dei SOCKET. I socket sono un canale di comunicazione che permette di inviare e ricevere dati tra due o più host. Questo è possibile attraverso una combinazione di IP e PORTA.
# Classi utilizzate
DatagramSocket= permette di utilizzare un Socket in linguaggio Java per inviare e ricevere dei pacchetti

HashMap= permette di salvare un oggetto in base a un valore specifico, in questo caso HashMap<String, Clients>.

Linked List= è una lista doppiamente concatenata che memorizza la posizione in cui è stato inserito l'oggetto.

Thread= permette di realizzare la concorrenza dei più flussi di esecuzione contemporaneamente, così è possibile ricevere e inviare i messaggi allo stesso tempo.

# Modifiche effettuate
1.Prima dell'invio del messaggio viene richiesto all'utente un username, questo è possibile farlo modificando il client. Mi occorre una una stringa dove salvare la somma di altre due stringhe, una per il messaggio l'altra per il nome utente. Poi tramite la classe scanner potrò far inserire all'utente il contenuto delle stringhe quindi: -Creo le stringhe:
String messaggio; String nomeUtente; String messaggioFinale;

-Utilizzo la classe scanner per modificarle: Scanner tastiera = new Scanner(System.in) -nomeUtente = tastiera.nextLine(); -messaggio = tastiera.nextLine();

-Infine sommo le due stringhe,inserisco nel buffer il messaggio che sarà pronto per essere inviato al serve: messaggioFinale="username: "+nomeUtente+" messaggio: "+messaggio; buffer =messaggioFinale.getBytes();

2.La seconda modifica consisteva nel far visualizzare gli ultimi 10 messaggi inviati ad un nuovo utente che si collegava. Quindi è necessario creare una classe che contenga una lista dove poter salvare gli ultimi 10 messaggi con all'interno i metodi necessari a modificare la lista ogni volta che viene inviato un messaggio da un utente nuovo,aiutandomi anche con i threads
