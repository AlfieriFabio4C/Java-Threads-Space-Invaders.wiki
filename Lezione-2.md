Classe punto:
Questa classe servirà a creare le stelle. Ha solo due variabili, x e y che serviranno per la posizione randomica delle stelline. Un solo metodo setPoint() per settare i punti. 

Tra gli attributi dell'Intro, inseriamo gli array delle stelle, dove inseriremo il numero massimo di stelle che metteremo nello space. Nel metodo del run() avremo un ciclo for con cui creeremo le stelline 1x1 di colore grigio.

Dobbiamo rappresentare la navicella e gli alieni con una immagine per farlo dobbiamo caricarle in una cartella (possibilmente del progetto) per poterle poi implementare con il codice:
alien = ImageIO.read(new File("/root/NetBeansProjects/spaceInvaders/alien.png"));


Nella classe space() avremo un metodo chiamato imageCanvas() con cui inseriremo le immagini degli alieni e della navicella spaziale.


La classe keyInputHandler() ci servirà per muovere la navicella attraverso la tastiera. Abbiamo due metodi keyPressed() per eseguire una azione quando un tasto è premuto, keyReleased() invece per fermare l'azione quando si smette di premere quel tasto. Nella classe intro() avremo nel metodo disegna() il modo di far vedere il fuoco sparato.