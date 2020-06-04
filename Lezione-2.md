
Dobbiamo rappresentare la navicella e gli alieni con una immagine per farlo dobbiamo caricarle in una cartella (possibilmente del progetto) per poterle poi implementare nella classe space() nel metodo imageCanvas con il codice:
alien = ImageIO.read(new File("/root/NetBeansProjects/spaceInvaders/alien.png"));
Nel metodo disegna() si aggiungerà al canvas le due immagini.
g.drawImage(ship, Sx, 400, 160, 140, null);


Per realizzare una vera invasione aliena, avremo bisogno più di un alieno. Attraverso un for loop ne possiamo realizzare più di un alieno uno di fianco all'altro.
for (int k = 0; k < 400; k += 40) {
g.drawImage(alien, n * 4 + k, H, 50, 50, null);
        }


La classe keyInputHandler() ci servirà per muovere la navicella attraverso la tastiera. Abbiamo due metodi keyPressed() per eseguire una azione quando un tasto è premuto, keyReleased() invece per fermare l'azione quando si smette di premere quel tasto. Nella classe intro() avremo nel metodo disegna() il modo di far vedere il fuoco sparato.