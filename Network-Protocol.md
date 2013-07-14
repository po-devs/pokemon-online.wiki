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

The message the client would send would look like: 
>&lt;Login Command>&lt;Protocol Version Info>&lt;format flags: 0x00 if no channel is specified, 0x01 if a channel is specified>&lt;player name>&lt;? If channel flag, channel name to join, else nothing?>&lt;other info....>> 

###Version Control
The current version number of the protocol as of now is **2**, and the subversion is **0**.

The protocol version number is supposed to increase if and if only either:
* A backward-incompatibility with the previous version of the protocol is created, that can't be solved with simply adding Network Flags and appending data to packets.
* The version number of a version controlled datatype changes.

The subversion number should increase every time there's a change or a combination of changes in the protocol. Both the version number and subversion number range from 0 to 65535.

Version controlled data types also exist. Those dataypes are transferred with this format: 
>&lt;length: quint16>&lt;Version number: quint8>&lt;Data: length - 1 bytes>

The version number of a version controlled datatype is supposed to change only and if only:
* An backward-incompatibility with the previous version of the protocol is created, that can't be solved with simply adding Network Flags and appending data to packets.

Example on how this should be done from the [Team][Team] format:
>&lt;NetworkFlags>&lt;teamGen:uint8>&lt;pokes:PokePersonal*6>. 

If we need to add a `<mode>` argument (several modes for a gen), it would make more sense to put it between `<teamGen>` and `<pokes:Personal*6>`. Even though we would associate a network flag to it (would we?), as we don't put the data at the end of the structure we would break compatibility. Hence, the version number of the Team format would increase and the version number of the protocol too. If we decided to put the `<mode>` argument after the list of Pokémon, we wouldn't change the version number. It's more of a "compatibility number" than "version number".

The reason why version number is specified to increase that way is to give servers the possibility to send data differently according to the client if you want to support older client, while limiting the version number change at the maximum.

If you're a client, version control on datatypes can help you ignore higher version datatypes, while still being able to read same-version data-types which evolved through the use of network flags/appending. This is another reason to limit the version number changes to what's possible: old client will ignore the contents of version controlled datatypes if the version is too high for them, so if there's a way they can still make sense of the data we should avoid increasing the version number.

##Data Structures

###TrainerInfo
TrainerInfo is [version controlled][Version Control].

**Format:** &lt;Network Flags>&lt;avatar: uint16>&lt;info: string>&lt;?&lt;winning message: string>&lt;losing message: string>&lt;Tie message: string>?>&lt;<br/>
**Network Flags:** hasBattleMessages

###Team
Team is [version controlled][Version Control].

**Format:** &lt;NetworkFlags>&lt;? defaultTier: string ?>&lt;teamGen:{{anc|generation}}>&lt;? numberOfPokemon:uint8?>&lt;pokes:{{anc|PokePersonal}}*hasNumberOfPokemon?numberOfPokemon:6><br/>
**Network Flags:** hasDefaultTier, hasNumberOfPokemon