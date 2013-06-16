These functions are old and shouldn't be used, but they are kept so old code continues to work.

```js
sys.callLater(script, seconds)
```
runs the script given in parameter seconds later.

```js
sys.callQuickly(script, milliseconds)
```
works like callLater() but accepts milliseconds as parameter instead of seconds. Don't overdo it.

```js
sys.delayedCall(function, seconds)
```
works like callLater() but accepts a function without arguments as a first parameter instead of a string.


```js
sys.getVal(key)
```
returns the variable stored in the registry with that key.

```js
sys.getVal(file, key)
```
returns the variable stored in the file with that key.

```js
sys.getValKeys(file)
```
returns an array of keys stored (without values). "file" parameter is optional.

```js
sys.removeVal(key)
```
deletes the variable in the registry.

```js
sys.removeVal(key, file)
```
deletes the variable in the file.

```js
sys.saveVal(key, value)
```
saves a variable in the registry so it'll still be there after a server restart.

```js
sys.saveVal(file, key, value)
```
saves a variable to a file so it'll still be there after a server restart.
