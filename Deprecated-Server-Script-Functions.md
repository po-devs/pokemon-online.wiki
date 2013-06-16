These functions are old and shouldn't be used, but they are kept so old code continues to work.

### Deprecated in favor of ```sys.setTimer```, ```sys.unsetTimer```, and ```sys.unsetAllTimers```.
```js
sys.callLater(script, seconds)
```
**Deprecated in favor of ```sys.setTimer```, ```sys.unsetTimer```, and ```sys.unsetAllTimers```.**

Runs the script given in parameter seconds later. 

```js
sys.callQuickly(script, milliseconds)
```
**Deprecated in favor of ```sys.setTimer```, ```sys.unsetTimer```, and ```sys.unsetAllTimers```.**

works like callLater() but accepts milliseconds as parameter instead of seconds. Don't overdo it. 

```js
sys.delayedCall(function, seconds)
```
Works like callLater() but accepts a function without arguments as a first parameter instead of a string.

### Deprecated in favor of the same functions when accepting a file name.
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




