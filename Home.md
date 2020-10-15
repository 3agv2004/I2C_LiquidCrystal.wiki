Welcome to the I2C_LiquidCrystal wiki!

**begin(pin SDA, pin SCL);**
Con questa istruzione definiamo i pin a cui colleghiamo i display, se si omettono, si utilizzano quelli standard, per Arduino UNO per cui A4 per SDA e A5 per SCL
ES: lcd.begin();

**clear();**
Questa istruzione pulisce il display dai caratteri scritti in precedenza
ES: lcd.clear();

**backlight();**
Questa permette l'accensione della retroilluminazione
ES: lcd.backlight();

**home();**
Posiziona il cursore nella casella in alto a sinistra.
ES: lcd.home();

**setCursor(#colonne,#righe);**
Setta il cursore nella posizione che vogliamo, quindi dopo questa istruzione inizieremo a scrivere in un dato punto del display.
Es:lcd.setcursor(0,0); Equivalente di **home()**.

**write(data);**
Scrive sul display il carattere associato ad un certo codice HEX.

**print(data);**
Si usa per scrivere sul display, può essere usata anche con la sintassi print(data,base); in cui se data è esadecimale, base sarà 16, binario base 2 ecc ecc. Data può essere un int, byte, long int, char oppure string.
ES: lcd.print("Ni hao");

**cursor();** e **noCursor();**
cursor(); Mostra un carattere underscore nella casella in cui verrà scritto il prossimo carattere. noCursor(); nasconde il cursore.

**blink();** e **noBlink();**
blink(); mostra un cursore lampeggiante, mentre noBlink(); lo nasconde.

**createChar();**
Crea un carattere personalizzato, num varia da 0 a 7 e indicizza i caratteri personalizzati. Data è una mappa dei bit del nuovo carattere.
ES: lcd.createChar(num,data);