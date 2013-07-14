This is the draft for the new Network protocol. For the network protocol of v1 see [Network Protocol v1](http://wiki.pokemon-online.eu/wiki/Network_Protocol_v1).
The network protocol is all you really need to know if you want to create your own PO servers/clients.
PO uses binary through **TCP** to network thing, serializing data following the Qt specification (http://doc.qt.digia.com/qt/datastreamformat.html). The only difference is strings being transferred in UTF-8 rather than UTF-16.

==Packet Format==

===Format Description===
* 4 bytes for the packet length `l`. First byte is `l/256*256*256`, last byte is `l modulo 256`
* 1 byte to tell which command it is (like `SendMessage`, `BattleStarted`, ...)
* `l-1` bytes of data, serialized with Qt's approach

When data is missing in the protocol, Pokémon Online assumes the default value for them. That means that when name, info, winmessage and losemessage are expected, you can send only your name and the 3 other strings will be defaulted blank (`""`). This is useful to know if you only want to write a minimal client.
