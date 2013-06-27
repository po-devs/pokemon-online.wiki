[Scripting](Scripts-Home)/[Client](Client-Scripting)/[Introduction]()

Client scripting is a way to implement additional features in your Pokémon Online client, within the limits of available events and functions.

### Getting started
The default client has no way of accepting client scripts right away. The necessary plugin, however, is downloaded with the latest client.
* On the Pokémon Online client and after connecting to a server, click Plugins, then Plugin Manager
* Click Add Plugin and open ClientScripting.dll/ClientScripting.so (depending on your Operating System)
* Back on the Pokémon Online client, click Plugins again, and this time click Script Window

This window is where scripts are going to be given to the client. Once the window is closed, the client will run every command inside it, and eventually return errors.
In order to accomplish something more complex than simply running each command once, events can be used: with these, it's possible to make the client run certain parts of code every time an event is triggered, for example every time it receives a PM. Consult [this list](Client-Script-Events) for every event available to client scripts.