# Un client
Un client indica genericamente un qualunque componente che accede ai servizi o alle risorse di un'altra componente detta server. In questo contesto si può quindi parlare di client riferendosi all'hardware oppure al software. Esso fa parte dunque dell'architettura logica di rete detta client-server.
# Un server
Un server è un componente o sottosistema informatico di elaborazione e gestione del traffico di informazioni che fornisce, a livello logico e fisico, un qualunque tipo di servizio ad altre componenti che ne fanno richiesta attraverso una rete di computer, all'interno di un sistema informatico o anche direttamente in locale su un computer.
## Il Socket
Il Socket è una combinazione di porte e indirizzi Ip che permette di stabilire una connessione tra client e server.
# Classi utilizzate
DatagramSocket= permette di utilizzare un Socket in linguaggio Java per inviare e ricevere dei pacchetti

HashMap= permette di salvare un oggetto in base a un valore specifico, in questo caso HashMap<String, Clients>.

Linked List= è una lista doppiamente concatenata che memorizza la posizione in cui è stato inserito l'oggetto.

Thread= permette di realizzare la concorrenza dei più flussi di esecuzione contemporaneamente, così è possibile ricevere e inviare i messaggi allo stesso tempo.

# Comandi utilizzati
DatagramSocket socket= new DatagramSocket()- serve per creare la socket, sia il SERVER sia il CLIENT devono istanziare il socket, un'unica differenza sostanziale è che server ha bisogno di una porta specificata nel costruttore (... new DatagramSocket(int PORT)) in modo da poter rimanere "in ascolto" sulla porta stabilita, mentre per il client non c'è tale definizione della porta, perchè il Sistema Operativo si occupa di provvedere (e quindi gestire) la porta al client.
DatagramPacket(Byte[] buffer, int length, InetAddress address, int Port)- un pacchetto da inviare e/o da ricevere è composto da vari campi: buffer - un'area di memoria dedicata nella RAM per contenere i dati da ricevere e/o da mandare, length - lunghezza del buffer, address - l'indirizzo IP del server, porta alla quale si dovono inoltrare i pacchetti.
socket.send(DP)- viene inviato un pacchetto al server.
socket.receive(DP)- il client sta in ascolto per ricevere un pacchetto, nel DP è specificato il buffer, ovvero lo spazio di memoria nella RAM, dove verra salvato il pacchetto ricevuto(lo spazio dedicato).
