[Scripting](https://github.com/po-devs/pokemon-online/wiki/Scripts-Home)/[Client](https://github.com/po-devs/pokemon-online/wiki/Client-Scripting)/[Functions]()

###  Utility
* `timerID = sys.setTimer(call, time, repeats)`
Calls the code in ```call``` after ```time``` milliseconds. If ```repeats``` is true then this call repeats itself until unset. Gives a ```timerID``` that can be used to unset the timer.
* `sys.unsetTimer(timerID)`
Cancels a timer function
* `sys.unsetAllTimers()`
Cancels all timers. Good for dealing with buggy scripts sometimes.
* `sys.sha1(toHash)` returns the sha1 hash of the string
* `sys.md4(toHash)` returns the md4 hash of the string (not recommended)
* `sys.md5(toHash)` returns the md5 hash of the string
* `sys.changeScript(newScript, triggerStartUp)`
changes the script with the content. Can be used with webCall or getFileContent to do cool stuff. If optional triggerStartUp is true serverStartUp event will be triggered after loading a new script.
* `sys.os()` Client OS name
* `sys.eval(script)`
Runs the script given in parameter. Returns the result.
* `sys.stopEvent()`
if called before an event occurs, if possible, stop the events from happening. If called in an event that starts by "before", stops the event from happenning. For example stops your messages being sent in the beforeSendMessage event or stops another player's from been displayed through the beforeChannelMessage event.

###  File I/O
* `sys.writeToFile(filename, content)`
Writes ```content``` to the file at ```filename```. Will remove any existing content.
* `sys.appendToFile(filename, content)`
Appends ```content``` to the end of the file at ```filname```.
* `sys.readFile(filename)`
Returns the content of the file at ```filename```.
* `sys.saveVal(key, value)`
Stores ```value``` to the data.ini file with ```key```.
* `sys.getVal(key)`
Returns the value of ```key``` in the data.ini file.
* `sys.removeVal(key)`
Removes the value of ```key``` in the data.ini file.
* `sys.getValKeys()`
Returns the keys stored in the in the data.ini file.
* `sys.getRegVal(key)`
Returns the value of ```key``` in the registry.
* `sys.removeRegVal(key)`
Removes the value of ```key``` in the registry.
* `sys.getRegKeys()`
Returns the keys stored in the in the registry.
* `sys.zip(file, dir)`
Puts all the files (not any directories though...) from directory ```dir``` into a zipfile named ```file```.
* `sys.extractZip(file, dir)`
Extracts zip file ```file```. ```dir``` is an optional parameter to extract into a specific directory.
* `sys.makeDir(name)`
Makes a directory with name ```name```
* `sys.removeDir(name)`
Deletes empty directory ```name```
* `sys.getCurrentDir()`
Returns the absolute path for the directory the client is saved in
* `sys.filesForDirectory(dir)`
Return an array of files that are located in ```dir```

### Network I/O
* `sys.synchronousWebCall(url)`
calls the web url given, waits for the reply, and returns the reply.
* `sys.synchronousWebCall(url, args)`
calls the web url given with the args as POST arguments, waits for the reply, and returns the reply.
* `sys.webCall(url, script)`
calls the web url given, and when the reply is received runs the script given in parameter. At that moment the variable "resp" will contain the response of the web server.
* `sys.webCall(url, script, args)`
calls the web url given with the args as POST arguments, and otherwise behaves the same way as the previous function.

