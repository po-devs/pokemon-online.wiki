[Scripting](https://github.com/po-devs/pokemon-online/wiki/Scripts-Home)/[Battle](https://github.com/po-devs/pokemon-online/wiki/Battle-Scripting)/[Snippets]()

## Pre-Battle Message
Using this sample will enable you to send a message before the battle starts, instead of only afterwards.

```
({
onTierNotification: function (tier) {
	battle.battleMessage(battle.id, "hello");
}
});
```

We can use the `onTierNotification` event since it's something that happens once at the beginning of every battle. You can replace the `"hello"` in `battle.battleMessage(battle.id, "hello");` with whatever you'd like, as long as there are quotes surrounding it.