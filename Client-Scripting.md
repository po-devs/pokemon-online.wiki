[Scripting](https://github.com/po-devs/pokemon-online/wiki/Scripts-Home)/[Client]()

Like server can be modified with serverside scripting, this is also possible for clients. It allows you to build your own features, like custom ignore system, friend system and so on.

## Client Script Functions
Just like server, client has it's own script functions. While the majority of functions are properties of the `client` object, there are some `sys` functions available you may know from server scripting (for example the timer functions).
* [List of Client Events](https://github.com/po-devs/pokemon-online/wiki/Client-Script-Events)

## The Network object
The network object allows the client to communicate to the server and do things like sending a message to everyone.
* [Network object](Client-Scripts%3A-Network-object)

## Client Script Events
Like server, the script events in client scripts are properties of the `script` object. Stoppable events can be stopped with `sys.stopEvent()`.
* [List of Client Functions](https://github.com/po-devs/pokemon-online/wiki/Client-Script-Functions)

## Client Scripting Guide
* [A brief introduction to Client Scripting](Client-Script-Introduction)