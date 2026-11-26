```
pip install akef-cards
```

Python 3.10 or newer, akef comes along with it.

## From an Enka UID

No login needed, but you only get the operators in the in-game showcase (max 4).

```py
import asyncio
import akef_cards


async def main():
    async with akef_cards.Cards() as cards:
        profile = await cards.enka(4727743200)
        build = profile.build("Gilberta")
        image = await cards.render(build, template=2)
        image.save("gilberta.png")


asyncio.run(main())
```

## From a SKPORT account

Gets you everything: the whole roster, live status, pulls, exploration, monument and contract cards.
You need the account's SKPORT token, see [akef's docs](https://github.com/ShresthVaibhav/akef) for how to get one.

```py
import akef

async with akef.Client(token) as client, akef_cards.Cards() as cards:
    card = await client.card()
    build = await cards.skport(card, "Arcane")
    image = await cards.render(build)
    live = await cards.render_live(cards.skport_live(card))
```

Keep the token private, it's basically a login.

## First run

The first card downloads Enka's game tables (a few MB) and some art, so it takes a few seconds. After that
it's all cached on disk, see [[Caching and Speed]].

## Next

- [[Card Gallery]] for every card
- [[Discord Bot]] if you're making a bot
