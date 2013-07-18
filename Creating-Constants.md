[Scripting](https://github.com/po-devs/pokemon-online/wiki/Scripts-Home)/[Server](https://github.com/po-devs/pokemon-online/wiki/Server-Scripting/)/[Creating Constants]()

**WARNING: [Eval is evil](https://www.google.com/#q=eval+is+evil), be warned.**

PO has `sys.moveNum()` and `sys.typeNum()` functions that returns ids for a move and type respectively. If you really want to call them just once, save and use like constants in other languages you can use JavaScript's eval() function (once).

Variable names will be in upper case and all non-alphanumberic characters will be converted to underscores. For example: TYPE_PSYCHIC, MOVE_FIRE_FANG.

## Moves

```javascript
for (var i = 1; i < 560; i++) {
    eval("var MOVE_" + sys.move(i).toUpperCase().replace(/[^A-Z0-9]/g, "_") + " = " + i + ";");
}
```

## Types

```javascript
for (var i = 0; i < 17; i++) {
    eval("var TYPE_" + sys.type(i).toUpperCase().replace(/[^A-Z0-9]/g, "_") + " = " + i + ";");
}
```
