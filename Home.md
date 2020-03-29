# Semplice CHAT TCP
**TCP** <br>
In telecomunicazioni e informatica il **Transmission Control Protocol (TCP)** è un protocollo di rete a pacchetto di livello di trasporto che si occupa di controllo della trasmissione ovvero rendere **affidabile** la comunicazione dati in rete tra mittente e destinatario. <br>Definito nella RFC 793, su di esso si appoggia gran parte delle applicazioni della rete Internet, è presente solo sui terminali di rete (host) e non sui nodi interni di commutazione della rete di trasporto, implementato come strato software di rete all'interno del sistema operativo di un host, e il terminale in trasmissione o in ricezione vi accede attraverso l'uso di opportune chiamate di sistema definite nelle API di sistema.<br>

***
## Caratteristiche principali
* TCP è un protocollo orientato alla connessione, ovvero prima di poter trasmettere dati deve stabilire la comunicazione;
* TCP è un protocollo affidabile: garantisce la consegna dei segmenti a destinazione attraverso il meccanismo degli acknowledgements(riscontri);
* TCP garantisce che i dati trasmessi, se giungono a destinazione, lo facciano in ordine;
* TCP offre funzionalità di controllo di errore sui pacchetti pervenuti grazie al campo checksum contenuto nella sua PDU(Protocol Data Unit);
* TCP possiede funzionalità di controllo di flusso tra terminali in comunicazione e controllo della congestione sulla connessione, attraverso il meccanismo della finestra scorrevole;
***
## Descrizione generale
**Chat** <br>
Sistema di comunicazione in tempo reale che permette a più utenti di scambiarsi brevi messaggi scritti, emulando una conversazione o chiacchierata.
***
## Componenti principali <br>
**Server**
* ServerTCP - esemplifica l'uso del server che sta sempre in ascolto sulla porta indicata(1234) e riceve le richieste di connessione da parte degli utenti<br>
`int portNumber = 1234`<br>
* ServerSocket - Questa classe implementa i socket per server. Un socket per server attende le richieste che arrivano attraverso la rete<br>
`ServerSocket server = new ServerSocket(portNumber)`<br>
* SocketWorker - e' l'oggetto che si occupa di gestire il client connesso, un worker = un client<br>
`SocketWorker w= new SocketWorker(Socket)`<br>
* * MessageManager - permette ai vari worker di comunicare tra loro
`private  static final  MessageManager gestoreMessaggi = new MessageManager()`
* Socket - Un socket è un oggetto software che permette l'invio e la ricezione di dati, tra host remoti (tramite una rete) o tra processi locali (Inter-Process Communication). I componenti principali per una socket sono: IPaddress -32bit, Porta - 16 bit<br>
`Socket newSocket = server.accept() ` - Il metodo accept() della classe ServerSocket è usato per accettare la richiesta in arrivo al socket<br>
* Thread - ogni worker e' un thread(flusso di esecuzione indipendente e concorrente)<br>
`Thread t = new Thread(w)`<br>
<br>

**Client**
* InetAddress - permette di rappresentare un indirizzo di Internet Protocol(IP)<br>
* Listener - un oggetto che permette di ricevere i messaggi da altri utenti, ogni listener e' un thread, perche' l'utente puo' contemporaneamente ricevere e spedire i messaggi<br>
`Listener l= new Listener(clientSocket)`<br>

***
## Commandi principali
### Lato Server
* `ServerSocket server = new ServerSocket(portNumber);` - server in ascolto alla porta desiderata per clients che richiedono connessione;<br>
* `Socket newSocket = server.accept()` - restituisce il nuovo socket; <br> 
* `gestoreMessaggi.addClient(this);` - aggiunge un nuovo client alla collezione(ArrayList);<br>
* `gestoreMessaggi.sendNewMessaggio(m);` - spedisce ad ogni client il messaggio, questo metodo e' **synchronized**, per evitare conflitti tra worker;<br>
* **IMPORTANTE**: MessageManager contiene in se due interfaccie _RiceviMessaggio_ e _InviaMessaggio_, entrambe le interfaccie devono essere implementate in modo che il client possa inviare e ricevere i messaggi, in piu', ogni client deve implementare i metodi _sendMessaggio(String m)_ e _messaggioReceived(String m)_ rispettivamente. <br>

### Lato Client

* `Socket clientSocket = new Socket(address, portNumber)` - creazione socket; <br>
* `Listener l = new Listener(clientSocket)` - connessione per ricevere i dati da server;<br>

***

### Quadro generale
Il linguaggio di implementazione del progetto e' stato scelto JAVA, percio' la gestione(invio e ricezione) dei flussi di byte(i dati trasportati tramite TCP) e' affidata alle seguenti classi:
* `PrintWriter out =  new PrintWriter(clientSocket.getOutputStream(), true)` - Stampa rappresentazioni formattate di oggetti in un flusso di testo in uscita. Come parametro accetta _OutputStream_, questa classe astratta è la superclasse di tutte le classi che rappresentano un flusso di output di byte;<br>
* `BufferedReader stdIn = new BufferedReader(new InputStreamReader(System.in));` - Legge il testo da un flusso di caratteri, bufferizzando i caratteri in modo da fornire una lettura efficiente di caratteri, array e linee, come parametro accetta InputStreamReader() che legge i byte e li decodifica in caratteri utilizzando un set di caratteri specificato; <br>
<br>

**Descrizione piu' dettagliata** dei commandi e dei metodi: <br>
[clientTCP](https://github.com/Boris-Turcan-Peano-5A/client_server_TCP/tree/master/clientTCP) <br>
[serverTCP](https://github.com/Boris-Turcan-Peano-5A/client_server_TCP/tree/master/serverTCP) <br>


***


## La GUI
**La GUI e' arrivata al posto della console**

### La GUI del [Server](https://github.com/Boris-Turcan-Peano-5A/client_server_TCP/blob/master/chatTCP_GUI/Server.java) <br>
* **Button START** - avvia il server
* **TextArea** - puo' essere utilizzare per visualizzare eventuali collegamenti/scollegamenti con i client <br>

### La GUI del [Client](https://github.com/Boris-Turcan-Peano-5A/client_server_TCP/blob/master/chatTCP_GUI/Client.java)<br>
* **Button SEND** - per spedire i messaggi inseriti nel **text field**
* **Text Area** - per visualizzare i messaggi dei vari client
* **Text Field IP** - IP del server
<br>

![image1](https://github.com/Boris-Turcan-Peano-5A/client_server_TCP/blob/master/chatTCP_GUI/image1.png)

<br>

![image2](https://github.com/Boris-Turcan-Peano-5A/client_server_TCP/blob/master/chatTCP_GUI/image2.png)

