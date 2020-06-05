Dobbiamo rappresentare la navicella e gli alieni con una immagine per farlo dobbiamo caricarle in una cartella (possibilmente del progetto) per poterle poi implementare nella classe space() nel metodo imageCanvas con il codice:
alien = ImageIO.read(new File("/root/NetBeansProjects/spaceInvaders/alien.png"));

Nel metodo disegna() si aggiungerà al canvas le due immagini.
g.drawImage(ship, Sx, 400, 160, 140, null);
Sx è la posizione della nave sull'asse x, 400 è posizione sull'asse y, poi ci sono la larghezza e l'altezza.


Per realizzare una vera invasione aliena, avremo bisogno più di un alieno. Attraverso un for loop ne possiamo realizzare più di un alieno uno di fianco all'altro.
for (int k = 0; k < 400; k += 40) { //qui si decide quanti alieni posizionare
g.drawImage(alien, n * 4 + k, H, 50, 50, null);
        }
k è la distanza che c'è tra gli alieni, mentre n * 4 è la posizione del primo alieno, visto che gli alieni successivamente si muoveranno a destra e sinistra.


Per far muovere la navicella, useremo la tastiera gestita dal sistema operativo.
addKeyListener(new KeyInputHandler()); riceviamo le notifiche dal sistema operativo gestite attraverso un keyInputHandler
requestFocus(); per ricevere le notifiche quando la finestra è attiva


La classe keyInputHandler() estenderà la classe keyAdapter() Abbiamo tre metodi che vengono implementati.


public void keyPressed(KeyEvent e) { } per eseguire una azione quando un tasto è premuto, ma non ancora rilasciato.
public void keyReleased(KeyEvent e) { } per eseguire una azione quando un tasto viene invece rilasciato.
public void keyTyped(KeyEvent e) { } per eseguire una azione dopo che un tasto viene premuto e poi rilasciato.
La variabile keyEvent e servirà a contenere le informazioni del tasto premuto.


Esempio:
if (e.getKeyCode() == KeyEvent.VK_RIGHT) {
    System.out.println("RIGHT");
    Space.rightPressed = true;
}
KeyEvent.VK_RIGHT e' una costante che rappresenta il tasto freccia destra.

Space.rightPressed invece è una variabile che permette di vedere quando un tasto viene premuto dal codice. TRUE quando è premuto o FALSE quando è rilasciato.


E per fare il movimento dell'astronave si aumenta e decresce il valore della Sx
if(leftPressed) Sx -= 10;
        if(rightPressed) Sx += 10;
        if(Sx > 750) Sx = 750;
        if(Sx < 0) Sx = 0;


