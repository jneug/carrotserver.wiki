In diesem Tutorial werden wir anhand eines einfachen Protokolls die Grundlagen von Erweiterungen für **CarrotServer** kennenlernen. Wir implementieren das textbasierte "Hello World Protokoll" (kurz `HEWO`), das nur einen Befehl kennt und wie folgt definiert ist:

> Sobald sich ein Client am Server anmeldet sendet dieser zur Begrüßung den String "Hello World!" gefolgt vom Terminatorsymbol `<CRNL>`. Auf alle weiteren Sendungen des Clients, die mit `<CRNL>` abgeschlossen werden, antwortet der Server wieder mit demselben String. Sendet der Client den Befehl `QUIT<CRNL>` beendet der Server die Verbindung.

`QUIT`: Beendet die Verbindung serverseitig.

Eine Erweiterung ist eine Klasse, die zwei Bedingungen erfüllen muss:
1. Implementieren des Interface `schule.ngb.net.carrot.protocol.ProtocolHandler`.
2. Annotiert mit `schule.ngb.net.carrot.protocol.Protocol`.

`ProtocolHandler` werden von einer Farbrikklasse pro Client-Verbindung erstellt. [[Sofern keine speziellen Aufgaben beim Initialisieren einer Handlers nötig sind|Erweiterungen mit komplexerem Verhalten]], wird eine Standard-Fabrik verwendet. Diese benötigt einen Konstruktor, der ein `java.net.Socket` und ein `org.ini4j.Ini` Objekt erhält.

Das Grundgerüst einer Erweiterungsklasse kann so aussehen:

```java
import schule.ngb.net.carrot.protocol.ProtocolHandler;
import schule.ngb.net.carrot.protocol.Protocol;

@Protocol
public class HEWOProtocol implement ProtocolHandler {

    private Socket clientSocket;

    private Ini config;

    public HEWOHandler( Socket clientSocket, Ini config ) {
        this.clientSocket = clientSocket;
        this.config = config;
    }

    // Implementierung des ProtocolHandler Interface
}
```

Ein `ProtocolHandler` ist für die Bearbeitung der Verbindung zu genau einem Client zuständig. Dazu bekommt er im Konstruktor den `Socket` übergeben und kann von diesem direkt den Bytestrom lesen. Um die Entwicklung zu erleichtern, gibt es Basisklassen, die `ProtocolHandler` implementieren und die Entwicklung vor allem textbasierter Protokoll zu erleichtern. Daher nutzen wir für unseren `HEWOHandler` die Klasse `schule.ngb.net.carrot.protocol.StringProtocolHandler`. Diese definiert drei abstrakte Methoden, die für die Bearbeitung der Client-Verbindung implementiert werden müssen:

- `public abstract void handleConnect();`
- `public abstract void handleMessage( String message );`
- `public abstract void handleDisconnect();`

Unsere Klasse sieht dann so aus:

```java
import org.ini4j.Ini;
import schule.ngb.carrot.protocol.Protocol;
import schule.ngb.carrot.protocol.StringProtocolHandler;

import java.net.Socket;

@Protocol
public class HEWOHandler extends StringProtocolHandler {

    public HEWOHandler( Socket clientSocket, Ini config ) {
        super(clientSocket, config);
    }

    @Override
    public void handleConnect() {
        send("Hello World!");
    }

    @Override
    public void handleMessage( String message ) {
        if( message.equalsIgnoreCase("QUIT") ) {
            close();
        } else {
            send("Hello World!");
        }
    }

    @Override
    public void handleDisconnect() {
    }

}
```

Wie man sieht, übernimmt `StringProtocolHandler` die wesentlichen Aufgaben zum Senden und Empfangen von Textzeilen, die in den drei Handler-Methoden nur noch interpretiert werden müssen. Das Senden einer Textzeile kann über die `send` Methoden vorgenommen werden. Der Terminator `<CRNL>` wird automatisch angehängt bzw. entfernt.

In `handleMessage` wird eine empfangene Nachricht verarbeitet. `handleConnect` und `handleDisconnect` werden jeweils einmalig beim Aufbauen bzw. Schließen der Verbindung aufgerufen.

Der `HEWOHandler` stellt schon eine vollständige, lauffähige Erweiterung da, die in **CarrotServer** geladen werden kann. Im [[nächsten Schritt|Erweiterungen konfigurieren]] werden wir das Protokoll mit zusätzlichen Einstellungen konfigurieren.