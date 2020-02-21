SpaceInvaders:

Si crea una classe SpaceInvaders che conterrà il main, e estende la classe JFrame.
JFrame crea una finestra grafica dove possiamo metterci tutte le nostre immagine stringhe ecc...


Tra le sue funzionalità c'è quella che ci permette di chiudere la finestra e terminare il programma
this.setDefaultCloseOperation(WindowConstants.EXIT_ON_CLOSE);


Si crea una classe dove dobbiamo mettere lo spazio, uno sfondo un immagine di background.
Estendiamo la classe Canvas che ci permette di disegnare, come se fosse una tela (Canvas = tela).


Step1:

Creiamo una classe intro che estende la classe Space. Inseriamo un metodo chiamato disegna(),
all'interno ci disegniamo due stringhe con il metodo drawString() ma prima ancora dobbiamo settare
il colore e il Font delle scritte che vogliamo inserire.

Nel main() creiamo un oggetto di tipo intro.


Step2:

Possiamo migliorare l'esecuzione del programma della scritta SpaceInvaders:

Se creiamo un metodo run() nella classe intro() e richiamiamo il metodo repaint()
che esegue il metodo update(), che di default chiama il metodo paint() cancellando
l'immagine precedente. Tutto questo in un for loop, dove i viene decrementata di 1 ogni volta.
Alle scritte che abbiamo messo nello step precedente, aggiungiamo alla posizione x e y, il valore della i.
Così 