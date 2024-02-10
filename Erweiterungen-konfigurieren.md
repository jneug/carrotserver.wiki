Die Annotation `Protocol` ist nötig, damit **CarrotServer** Erweiterungen laden und initialisieren kann. Darüber hinaus erlaubt sie die Konfiguration der Erweiterung beim Laden.

Das `HEWO` Protokoll aus [[dem letzten Schritt|Grundstruktur einer Erweiterung]] hört im Moment bei jedem Start des Servers auf einem zufälligen freien Port. Dies soll nun immer auf den Port `4445` außerdem soll die Protokolldefinition zum "Extended Hello World Protocol" (ÈHEWO) erweitert werden:

> Sobald sich ein Client am Server anmeldet sendet dieser zur Begrüßung den **lokalisierten** String "Hello World!" **in der Landessprache des Servers** (de: "Hallo Welt!") gefolgt vom Terminatorsymbol `<CRNL>`. Auf alle weiteren Sendungen des Clients, die mit `<CRNL>` abgeschlossen werden, antwortet der Server wieder mit demselben String. Sendet der Client den Befehl `QUIT<CRNL>` beendet der Server die Verbindung.

Der lokalisierte String soll vom Server in der Konfigurationsdatei des Servers festgelegt werden können.

Um beide Anforderungen umzusetzen, ergänzen wir die Annotation des Protokolls wir folgt:

```java
@Protocol( name = "ehewo", port = 4445 )
```

Die `port`-Angabe ist selbserklärend. Der `name` definiert einen Namen für das Protokoll unter dem automatisch beim Laden der Erweiterung in der Konfigurationsdatei nach Einstellungen für das Protokoll gesucht wird. Die Einstellungen bekommt die Protokollklasse bei der Initialisierung im Konstruktor als `Ini`-Objekt übergeben und wird von `StringProtocolHandler` im `config` Attribut abgelegt.

Der vollständige `EHEWOHandler` sieht nun so aus:

```java
import org.ini4j.Ini;
import schule.ngb.carrot.protocol.Protocol;
import schule.ngb.carrot.protocol.StringProtocolHandler;

import java.net.Socket;

@Protocol( name = "ehewo", port = 4445 )
public class EHEWOHandler extends StringProtocolHandler {

    public EHEWOHandler( Socket clientSocket, Ini config ) {
        super(clientSocket, config);
    }

    @Override
    public void handleConnect() {
    }

    @Override
    public void handleMessage( String message ) {
        if( message.equalsIgnoreCase("QUIT") ) {
            close();
        } else {
            send(config.get("ehewo", "reply"));
        }
    }

    @Override
    public void handleDisconnect() {
    }

}
```

Den Standardwert für die Einstellung `ehewo.reply` legen wir in einer `.ini`-Datei im Ordner der Erweiterung ab:

```ini
[ehewo]
reply=Hello World!
```

Ein Server kann in der Server-Konfiguration einen analogen Eintrag ergänzen:
```ini
[carrot]
debug = true
host = ngb.schule

[users]
user1 = 123456

[ehewo]
reply=Hallo Welt!
```
