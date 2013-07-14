This is the draft for the new Network protocol. For the network protocol of v1 see [Network Protocol v1](http://wiki.pokemon-online.eu/wiki/Network_Protocol_v1).
The network protocol is all you really need to know if you want to create your own PO servers/clients.
PO uses binary through **TCP** to network thing, serializing data following the Qt specification (http://doc.qt.digia.com/qt/datastreamformat.html). The only difference is strings being transferred in UTF-8 rather than UTF-16.

##Packet Format
###Format Description
* 4 bytes for the packet length `l`. First byte is `l/256*256*256`, last byte is `l modulo 256`
* 1 byte to tell which command it is (like `SendMessage`, `BattleStarted`, ...)
* `l-1` bytes of data, serialized with Qt's approach

When data is missing in the protocol, Pokémon Online assumes the default value for them. That means that when name, info, winmessage and losemessage are expected, you can send only your name and the 3 other strings will be defaulted blank (`""`). This is useful to know if you only want to write a minimal client.

###<a id="flags"></a>Flags
Flags are a series of bytes indicating boolean values.

The first boolean value will be encoded on the Least Significant Bit (`byte & 0x01`), and so on, until the 7th bit (`01000000`). The 8th and Most Significant Bit is used to tell if another byte of flags is coming up, it should never be used to store a boolean value. This is in case protocol evolves and more flags are needed in the future. If you expect more flags when receiving but get a 0 for the MSB, assume all remaining flags to be 0.

Flags can be used in two ways: to specify how the rest of the message will go or just as a data field. When used to specify how the rest of the message will go, they are used to say if an element is present or not in the protocol. Then when decoding the message, the receiver will use flags to read element by element if they are there. The order of the elements depending on flags and the order of the boolean values in the flags should always be the same.

**Example**: Suppose, on client login, we can specify a channel to log in instead of the main channel.

The message the client would send would look like: 
>&lt;Login Command>&lt;Protocol Version Info>&lt;format flags: 0x00 if no channel is specified, 0x01 if a channel is specified>&lt;player name>&lt;? If channel flag, channel name to join, else nothing?>&lt;other info....>> 

###<a id="version-control"></a>Version Control
The current version number of the protocol as of now is **2**, and the subversion is **0**.

The protocol version number is supposed to increase if and if only either:
* A backward-incompatibility with the previous version of the protocol is created, that can't be solved with simply adding Network Flags and appending data to packets.
* The version number of a version controlled datatype changes.

The subversion number should increase every time there's a change or a combination of changes in the protocol. Both the version number and subversion number range from 0 to 65535.

Version controlled data types also exist. Those dataypes are transferred with this format: 
>&lt;length: quint16>&lt;Version number: quint8>&lt;Data: length - 1 bytes>

The version number of a version controlled datatype is supposed to change only and if only:
* An backward-incompatibility with the previous version of the protocol is created, that can't be solved with simply adding Network Flags and appending data to packets.

Example on how this should be done from the [Team](#team) format:
>&lt;NetworkFlags>&lt;teamGen:uint8>&lt;pokes:PokePersonal*6>. 

If we need to add a `<mode>` argument (several modes for a gen), it would make more sense to put it between `<teamGen>` and `<pokes:Personal*6>`. Even though we would associate a network flag to it (would we?), as we don't put the data at the end of the structure we would break compatibility. Hence, the version number of the Team format would increase and the version number of the protocol too. If we decided to put the `<mode>` argument after the list of Pokémon, we wouldn't change the version number. It's more of a "compatibility number" than "version number".

The reason why version number is specified to increase that way is to give servers the possibility to send data differently according to the client if you want to support older client, while limiting the version number change at the maximum.

If you're a client, version control on datatypes can help you ignore higher version datatypes, while still being able to read same-version data-types which evolved through the use of network flags/appending. This is another reason to limit the version number changes to what's possible: old client will ignore the contents of version controlled datatypes if the version is too high for them, so if there's a way they can still make sense of the data we should avoid increasing the version number.

###Example Packet
Login command is 1.

Basically when you log in you send a lot of info (team etc.) but what's only needed is the protocol version and your name, which is in a string. Strings are serialized with 4 bytes indicating the number of bytes to follow, and then the string in UTF-8. There is a flag argument needed before the name, but if we set it to 0 it says we log in with the minimal information.

So if you wanted to login with, say, "powersurge2", it would be:

* 4 bytes for the length
* 1 byte for the login command
* 2 bytes for the network protocol version. Would be 0 here as the current version of the protocol is zero.
* 1 byte for the flags argument. Setting it to 0 means no version number or type of client before the name information.
* 4 bytes for the number of bytes of the string
* 11 bytes for "powersurge2" in UTF-8 (as those characters are ascii, they translate as only one byte per character)

Seeing as this is a 19 bytes message (you don't count the length), the 4 bytes for the length of the message would be 0, 0, 0 and 19.

The final byte per byte would be: `[0 0 0 19] [1] [0 0] [0] [0 0 0 11] ['p' 'o' 'w' 'e' 'r' 's' 'u' 'r' 'g' 'e' '2']`

##Data Structures

###<a id="trainerinfo"></a>TrainerInfo
TrainerInfo is [version controlled](#version-control).

**Format:** &lt;Network Flags>&lt;avatar: uint16>&lt;info: string>&lt;?&lt;winning message: string>&lt;losing message: string>&lt;Tie message: string>?><br/>
**Network Flags:** hasBattleMessages

###<a id="team"></a>Team
Team is [version controlled](#version-control).

**Format:** &lt;NetworkFlags>&lt;? defaultTier: string ?>&lt;teamGen:[generation](#generation)>&lt;? numberOfPokemon:uint8?>&lt;pokes:[PokePersonal](#pokepersonal)*hasNumberOfPokemon?numberOfPokemon:6><br/>
**Network Flags:** hasDefaultTier, hasNumberOfPokemon

###<a id="pokepersonal"></a>PokePersonal
PokePersonal is [version controlled](#version-control).

**Format:** &lt;Network flags>&lt;? gen: [generation](#generation) ?>&lt;num:[pokeid](#pokeid)>&lt;level:uint8>&lt;Data flags>&lt;? nick:string ?>&lt;? pokeball: uint16 ?>&lt;# item:uint16 #>&lt;# ability:uint16 #>&lt;# nature:uint8 #>&lt;# gender:uint8 #>&lt;#? happiness:uint8 ?#>&lt; &lt;? pp ups: uint8 ?>&lt;move: uint16>&#42;4 >&lt;EV: uint8&#42;6>&lt;? IV: uint8&#42;6 ?><br/>
**Network flags:** hasGen, hasNickname, hasPokeball, hasHappiness, hasPPups, hasIVs <br/>
**Data flags:** isShiny

Note that tags marked with # are definitely not present when they are too recent for the gen of the Pokémon. For example item will never be included for gen 1, ability will never be included for gen 1 & 2, ...

The gen data shouldn't be necessary and the official client won't use them: They are already specified in the team. However, we never know about the future, maybe one day we will need to send a Pokémon individually to the server.

###<a id="pokeid"></a>pokeid
&lt;num:uint16>&lt;formeNum:uint8>

For example, Shaymin-S has num = 492 and formeNum = 1, and Pokémon without formes have formeNum = 0.

###<a id="playerinfo"></a>PlayerInfo
PlayerInfo is [version controlled](#version-control).

**Format:**&lt;id:uint32>&lt;Network Flags>&lt;Data Flags>&lt;name:string>&lt;color:QColor>&lt;avatar:uint16>&lt;info:string>&lt;auth:int8>&lt;numberOfTiers:uint8>&lt;(&lt;tier:string>&lt;rating:int16>)*numberOfTiers><br/>
**Network Flags:** none<br/>
**Data flags:** isAway, hasLadderEnabled

The tiers correspond to the different tiers the player is in.

###<a id="battle"></a>Battle
**Format:**&lt;Network Flags>&lt;mode: [Battle Mode](#battle-mode)>&lt;player1: uint32>&lt;player2: uint32>&lt;? tier: string><br/>
**Network Flags:** hasTier

Note: currently, there are only 2 ids, but if new battle modes are introduced it could change!