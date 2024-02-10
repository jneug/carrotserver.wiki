Die bisherigen Protokoll-Erweiterungen basieren auf einer einfachen Server-Client-Kommunikation. Benötigt ein Protokoll eine Client-Client-Kommunikation, dann ist die Implementierung einer eigenen Fabrikklasse zum instanziieren der `ProtocolHandler` notwendig.

In diesem Beispiel entwickeln wir einen einfachen Chat-Server, der Nachrichten eines Clients an alle anderen verbundenen Clients verteilt.

Das Grundgerüst des `ChatHandlers` basiert auf der Klasse `CommandProtocolHandler`. In der `Protocol`-Annotation wird nun eine eigene `ProtocolHandlerFactory` Klasse definiert, die verwendet werden soll:
```java
@Protocol( name = "chat", port = 6666, factory = ChatFactory.class )
```

Eine Fabrikklasse muss das Interface `ProtocolHandlerFactory` implementieren. In der Regel wird aber die abstrakte Klasse `GenericProtocolHandlerFactory` als Oberklasse verwendet, die schon eine Grundimplementierung einer Fabrikklasse bereitstellt.

Das Grundgerüst sieht so aus:
```java
import org.ini4j.Ini;
import schule.ngb.carrot.protocol.GenericProtocolHandlerFactory;
import schule.ngb.carrot.protocol.ProtocolHandler;

import java.net.Socket;

public class ChatFactory extends GenericProtocolHandlerFactory {

    public ChatFactory( Ini config ) {
        super(config, ChatHandler.class);
    }

    @Override
    public ProtocolHandler create( Socket clientSocket ) {
        ChatHandler client = new ChatHandler(clientSocket, config, chatroom);
        chatroom.addClient(client);
        return client;
    }

}
```

Eine Fabrikklasse implementiert im Wesentlichen die Methode `create`, die ein Objekt des von dieser Fabrik erzeugten `ProtocolHandler`s zurückgibt, in diesem Fall der `ChatHandler`. Der Konstruktor bekommt die globale Konfiguration übergeben und  `create` den Socket des Clients, für den eine Verbindung erzeugt werden soll.

Unser Chat soll sich nun alle verbundenen Clients merken und Nachrichten unter ihnen verteilen. Dazu erstellen wir eine interne Klasse `Chatroom`, die diese Aufgaben übernimmt:
```java
import org.ini4j.Ini;
import schule.ngb.carrot.protocol.GenericProtocolHandlerFactory;
import schule.ngb.carrot.protocol.ProtocolHandler;

import java.net.Socket;
import java.util.LinkedList;
import java.util.List;

public class ChatFactory extends GenericProtocolHandlerFactory {

    static final class Chatroom {

        List<ChatHandler> clients;

        public Chatroom() {
            this.clients = new LinkedList<>();
        }

        public void addClient( ChatHandler client ) {
            this.clients.add(client);
        }

        public void broadcast( ChatHandler source, String message ) {
            // Cleanup first
            clients.removeIf(ChatHandler::isClosed);
            // Broadcast
            for( ChatHandler client : clients ) {
                client.send(source.getNickname() + ": " + message);
            }
        }

        public void broadcastOthers( ChatHandler source, String message ) {
            // Cleanup first
            clients.removeIf(ChatHandler::isClosed);
            // Broadcast
            for( ChatHandler client : clients ) {
                if( !client.equals(source) ) {
                    client.send(source.getNickname() + ": " + message);
                }
            }
        }

        public boolean isNicknameFree( String nickname ) {
            for( ChatHandler client : clients ) {
                if( nickname.equalsIgnoreCase(client.getNickname()) ) {
                    return false;
                }
            }
            return true;
        }

    }


    private final Chatroom chatroom;

    public ChatFactory( Ini config ) {
        super(config, ChatHandler.class);
        chatroom = new Chatroom();
    }

    @Override
    public ProtocolHandler create( Socket clientSocket ) {
        ChatHandler client = new ChatHandler(clientSocket, config, chatroom);
        chatroom.addClient(client);
        return client;
    }

}
```