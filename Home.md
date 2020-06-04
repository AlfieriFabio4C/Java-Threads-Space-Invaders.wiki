SpaceInvaders:

Si crea una classe SpaceInvaders che conterrà il main, e estende la classe JFrame.
JFrame crea una finestra grafica dove possiamo metterci tutte le nostre immagine stringhe ecc...


Tra le sue funzionalità c'è quella che ci permette di chiudere la finestra e terminare il programma
this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);


Si crea una classe dove dobbiamo mettere lo spazio, uno sfondo un immagine di background.
Estendiamo la classe Canvas che ci permette di disegnare, come se fosse una tela (Canvas = tela).


Step 1:

Creiamo una classe intro che estende la classe Space. Inseriamo un metodo chiamato disegna(),
all'interno ci disegniamo due stringhe con il metodo drawString() ma prima ancora dobbiamo settare
il colore e il Font delle scritte che vogliamo inserire.

Nel main() creiamo un oggetto di tipo intro.


Step 2:

Possiamo migliorare l'esecuzione del programma della scritta SpaceInvaders:

Se creiamo un metodo run() nella classe intro() e richiamiamo il metodo repaint()
che esegue il metodo update(), che di default chiama il metodo paint() cancellando
l'immagine precedente. Tutto questo in un for loop, dove i viene decrementata di 1 ogni volta.
Alle scritte che abbiamo messo nello step precedente, aggiungiamo alla posizione x e y, il valore della i.
Così avremo un effetto speciale dove la scritta si rimpicciolisce, fino a quando non si ferma al centro dello schermo.

Step 3:

Ora avremo un problema di sincronizzazione tra l'operazione di formazione dell'immagine e e la formazione della immagine da visualizzare nel canvas. 
Per risolvere questo problema, si costruisce un canvas su cui costruire la nuova immagine, e uno da visualizzare sullo schermo. 
Una volta che la nuova immagine viene completata, andremo a scambiare i due canvas, cosi' che la nuova immagine verrà visualizzata, mentre quella vecchia verrà cancellata per comporre l'immagine successiva.

Nel metodo run() inseriremo uno strumento chiamato BufferStrategy che automaticamente fa questo per noi. strategy = getBufferStrategy(2); Il 2 indica il numero di buffer che necessitiamo.
Il metodo disegna() richiediamo il buffer su cui comporre la nuova immagine.


E una volta finito di disegnare nel buffer g
g.dispose() per rilasciare le risorse create per la composizione di questa immagine.
strategy.show() per visualizzare la nuova immagine su schermo.

Richiamando di nuovo il metodo disegna() ci verrà fornito il buffer con l'immagine precedente.


Classe punto:
Questa classe servirà a creare le stelle. Ha solo due variabili, x e y che serviranno per la posizione randomica delle stelline. Un solo metodo setPoint() per settare i punti. 


Tra gli attributi dell'Intro, inseriamo gli array delle stelle, dove inseriremo il numero massimo di stelle che metteremo nello space. Nel metodo del run() avremo un ciclo for con cui creeremo le stelline 1x1 di colore grigio.