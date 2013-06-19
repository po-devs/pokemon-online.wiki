[Scripting](https://github.com/po-devs/pokemon-online/wiki/Scripts-Home)/[Battle](https://github.com/po-devs/pokemon-online/wiki/Battle-Scripting)/[Snippets](https://github.com/po-devs/pokemon-online/wiki/Battle-Script-Snippets)

## Pre-Battle Message
This example will teach you how to send a message before the battle starts, instead of only afterwards.

```
({
onTierNotification: function (tier) {
	battle.battleMessage(battle.id, "hello");
}
});
```

We can use the `onTierNotification` event since it's something that happens once at the beginning of every battle. You can replace the `"hello"` in `battle.battleMessage(battle.id, "hello");` with whatever you'd like, as long as there are quotes surrounding it.

## Say "Hi" to Spectators
This example will demonstrate a way to say hello to people watching your battle!


```
({
hicounter: 0,
maxhis: 3,

onSpectatorJoin: function (id, name) {
	if (this.hicounter < this.maxhis) {
		battle.battleMessage(battle.id, "hello " + name);
		this.hicounter++;
		if (this.hicounter == this.maxhis) {
			battle.battleMessage(battle.id, "ok i'm not saying hi anymore");
		}
	}
}
});
```

The `onSpectatorJoin` event will be called every time somebody starts watching a battle. It even gives you a `name` variable to use, which will makes this look pretty neat. What we're doing here is declaring two variables, which represent how many times we've said hi, and the maximum amount of times we want to say hi repectively. Each time someone spectates, we check to see if the amount of times we've already said "hi" isn't more than the preset limit. If it's not, we say "hello" and the name of the spectator, and the `hicounter` variable increases by one. If it's at the limit (`if (this.hicounter == this.maxhis)`), we inform people that we won't be saying hi anymore, as this can become obnoxious in tours and such. Since `hicounter` is now higher than `maxhis`, our greeting will stop.

Alternatively, if you would just like to say "hi", you can replace `"hello " + name` with just `"hi"`.