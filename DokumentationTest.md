Beleuchtung Klassenreferenz {#class_beleuchtung}
===========================

Öffentliche Methoden {#öffentliche-methoden .unnumbered}
--------------------

()

*Standardkonstruktor der Klasse.*

(int led\_pin, int read\_pin)

*Überladener Konstruktor, der ein Objekt erstellt und es mit led\_pin
initalisiert.*

()

*Klassendestruktor.*

void ()

*Initalisiert das Board bzgl. der Pinbelegung.*

void (int led\_pin)

*Setter Methode Setter Methode für Klassenmembervariable b\_pin.*

int () const

*Getter Methode für die Klassenmembervariable b\_pin.*

void (int read\_pin)

*Setter Methode für die Klassenmembervariable r\_pin.*

int () const

*Getter Methode für die Klassenmembervariable r\_pin.*

bool (bool einschalten)

*Schaltet das Licht an, wenn der übergebene Wert kleiner ist als die
Konstante KRITISCHER\_WERT. Dabei wird die Spannung an der LED/ dem
Leuchtmittel überprüft, um Fehler zuberücksichtigen.*

void ()

*Schaltet die an.*

void ()

*Schaltet die aus.*

Statische öffentliche Attribute {#statische-öffentliche-attribute .unnumbered}
-------------------------------

static const int [**KRITISCHER\_WERT**]{} = 400

static const int [**TEST\_LED\_PIN**]{} = 30

static const int [**TEST\_READ\_PIN**]{} = 33

Beschreibung der Konstruktoren und Destruktoren
-----------------------------------------------

### Beleuchtung()

Beleuchtung::Beleuchtung (

[led\_pin, ]{}

[read\_pin ]{}

)

Überladener Konstruktor, der ein Objekt erstellt und es mit led\_pin
initalisiert.

[Parameter]{} [*led\_pin*]{} & Integer Wert, der die Pinnummer der
anzusteuernden speichert. read\_pin: Integer Wert, der die Pinnummer
angibt, auf dem die Spannung gemessen wird.\

Dokumentation der Elementfunktionen
-----------------------------------

### getLedPin()

int Beleuchtung::getLedPin (

[ ]{}

) const

Getter Methode für die Klassenmembervariable b\_pin.

[Parameter]{} [*void*]{} &\

[Rückgabe]{} b\_pin: Integer Wert, der die Pinnummer der angeschlossenen
angibt.

### getReadPin()

int Beleuchtung::getReadPin (

[ ]{}

) const

Getter Methode für die Klassenmembervariable r\_pin.

[Parameter]{} [*void*]{} &\

[Rückgabe]{} r\_pin: Integer Wert, der die Pinnummer zum Auslesen der
Spannung angibt.

### init()

void Beleuchtung::init (

[ ]{}

)

Initalisiert das Board bzgl. der Pinbelegung.

[Parameter]{} [*void*]{} &\

[Rückgabe]{} void

### lichtAn()

void Beleuchtung::lichtAn (

[ ]{}

)

Schaltet die an.

[Parameter]{} [*void*]{} &\

[Rückgabe]{} void

### lichtAus()

void Beleuchtung::lichtAus (

[ ]{}

)

Schaltet die aus.

[Parameter]{} [*void*]{} &\

[Rückgabe]{} void

### schalteLicht()

bool Beleuchtung::schalteLicht (

[einschalten ]{}

)

Schaltet das Licht an, wenn der übergebene Wert kleiner ist als die
Konstante KRITISCHER\_WERT. Dabei wird die Spannung an der LED/ dem
Leuchtmittel überprüft, um Fehler zuberücksichtigen.

[Parameter]{} [*einschalten*]{} & Boolean Wert, der angibt ob die
eingeschaltet werden soll. Für true wird diese angeschaltet und für
false ausgeschaltet\

[Rückgabe]{} Die Funktion liefert true zurück, wenn die Aktion
ausgeführt wurden konnte, andernfalls false.

### setLedPin()

void Beleuchtung::setLedPin (

[led\_pin ]{}

)

Setter Methode Setter Methode für Klassenmembervariable b\_pin.

[Parameter]{} [*led\_pin*]{} & Integer Wert, der die Pinnummer angibt\

[Rückgabe]{} void

### setReadPin()

void Beleuchtung::setReadPin (

[read\_pin ]{}

)

Setter Methode für die Klassenmembervariable r\_pin.

[Parameter]{} [*read\_pin*]{} & Integer Wert, der die Pinnumer angibt.\

[Rückgabe]{} void

Die Dokumentation für diese Klasse wurde erzeugt aufgrund der Dateien:

Beleuchtung.hpp

Beleuchtung.cpp
