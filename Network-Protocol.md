This is the draft for the new Network protocol. For the network protocol of v1 see [Network Protocol v1](http://wiki.pokemon-online.eu/wiki/Network_Protocol_v1).
The network protocol is all you really need to know if you want to create your own PO servers/clients.
PO uses binary through **TCP** to network thing, serializing data following the Qt specification (http://doc.qt.digia.com/qt/datastreamformat.html). The only difference is strings being transferred in UTF-8 rather than UTF-16.

##Packet Format
###Format Description
* 4 bytes for the packet length `l`. First byte is `l/256*256*256`, last byte is `l modulo 256`
* 1 byte to tell which command it is (like `SendMessage`, `BattleStarted`, ...)
* `l-1` bytes of data, serialized with Qt's approach

When data is missing in the protocol, Pokémon Online assumes the default value for them. That means that when name, info, winmessage and losemessage are expected, you can send only your name and the 3 other strings will be defaulted blank (`""`). This is useful to know if you only want to write a minimal client.

###Flags
Flags are a series of bytes indicating boolean values.

The first boolean value will be encoded on the Least Significant Bit (`byte & 0x01`), and so on, until the 7th bit (`01000000`). The 8th and Most Significant Bit is used to tell if another byte of flags is coming up, it should never be used to store a boolean value. This is in case protocol evolves and more flags are needed in the future. If you expect more flags when receiving but get a 0 for the MSB, assume all remaining flags to be 0.

Flags can be used in two ways: to specify how the rest of the message will go or just as a data field. When used to specify how the rest of the message will go, they are used to say if an element is present or not in the protocol. Then when decoding the message, the receiver will use flags to read element by element if they are there. The order of the elements depending on flags and the order of the boolean values in the flags should always be the same.

**Example**: Suppose, on client login, we can specify a channel to log in instead of the main channel.

The message the client would send would look like: `<Login Command><Protocol Version Info><format flags: 0x00 if no channel is specified, 0x01 if a channel is specified><player name><? If channel flag, channel name to join, else nothing?><other info....>`
