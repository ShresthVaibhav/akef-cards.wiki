### Why do I only get 4 operators from a UID?

Enka can only see the in-game showcase. Put the ones you want there, or use a SKPORT token for the
whole roster.

### `akef.MissingGameData` after a patch

Something new isn't in Enka's tables yet. It fixes itself once Enka updates, `await cards.update()`
forces a refresh.

### `akef.ShowcaseEmpty`

The player has nothing in their showcase or hid it.

### My art url doesn't work

Text urls need `allow_remote=True`. If it still fails the host is probably blocking scripts, download it
yourself and pass the bytes. See [[Custom Art]].

### The animated card is too big for Discord

`await card.fit_under(10)` or `trim()` it. Use WEBP, it's way smaller than GIF. See [[Animated Cards]].

### Can I hide the UID?

`hidden=True` on any card (the wiki cards have no UID).

### Other languages?

`Cards(lang="ja")`. Names come in all 14 of Enka's languages, our own labels are English until someone
translates them, see
[Languages](https://github.com/ShresthVaibhav/akef-cards/blob/main/docs/getting-started.md#languages).
PRs welcome.

### Is it fast enough for a bot?

Yes. Drawing runs in threads so the bot doesn't freeze, cached cards come back in a few ms, see
[[Caching and Speed]].

### Found a bug?

[Open an issue](https://github.com/ShresthVaibhav/akef-cards/issues) with the card, template and the error.
