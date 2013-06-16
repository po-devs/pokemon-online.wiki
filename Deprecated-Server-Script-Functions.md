These functions are old and shouldn't be used, but they are kept so old code continues to work.

### Deprecated in favor of ```sys.setTimer```, ```sys.unsetTimer```, and ```sys.unsetAllTimers```.
These three functions do everything this massive conglomerate of functions did.
```js
sys.callLater(script, seconds)
```
Runs the script given in parameter seconds later. 

```js
sys.callQuickly(script, milliseconds)
```
works like callLater() but accepts milliseconds as parameter instead of seconds. Don't overdo it. 

```js
sys.delayedCall(func, seconds)
```
Works like callLater() but accepts a function without arguments as a first parameter instead of a string.
```js
sys.quickCall
```
```js
sys.intervalTimer
```
```js
sys.intervalCall
```
```js
sys.stopTimer
```

### Deprecated in favor of ```sys.getVal(filename, key)```, ```sys.saveVal(filename, key, value)```, ```sys.getValKeys(filename)```, and ```sys.removeVal(filename, key)```.
On windows, storing things in the registry is not a good idea, all servers on a username share this namespace! At least on other operating system's it's stored in a file, but this isn't guaranteed!

```js
sys.getVal(key)
```
returns the variable stored in the registry with that key.


```js
sys.saveVal(key, value)
```
saves a variable in the registry so it'll still be there after a server restart.

```js
sys.getValKeys()
```
returns an array of keys stored (without values) in the registry.

```js
sys.removeVal(key)
```
deletes the variable in the registry.




