<p align="center">
  <img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_2.jpg" width="820" alt="akef-cards operator card">
</p>

<h1 align="center">akef-cards</h1>

<p align="center">
  Image cards for <b>Arknights: Endfield</b>. Operator builds, profiles, pulls, exploration, endgame<br>
  and animated operator cards from your own gif.
</p>

<p align="center">
  <a href="https://pypi.org/project/akef-cards/"><img src="https://img.shields.io/pypi/v/akef-cards?color=ffc800&labelColor=1a1c21" alt="PyPI"></a>
  <img src="https://img.shields.io/badge/python-3.10%2B-ffc800?labelColor=1a1c21" alt="Python 3.10+">
  <a href="https://github.com/ShresthVaibhav/akef-cards/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-MIT-ffc800?labelColor=1a1c21" alt="MIT"></a>
  <a href="https://shresthvaibhav.github.io/akef-cards/"><img src="https://img.shields.io/badge/docs-site-ffc800?labelColor=1a1c21" alt="Docs"></a>
</p>

---

```
pip install akef-cards
```

```py
async with akef_cards.Cards() as cards:
    profile = await cards.enka(4727743200)
    image = await cards.render(profile.build("Gilberta"), template=2)
    image.save("gilberta.png")
```

## 📚 This wiki

| Page | What's in it |
| --- | --- |
| 🚀 **[[Getting Started]]** | install, your first card, Enka vs SKPORT |
| 🖼️ **[[Card Gallery]]** | every card, every template |
| 🎞️ **[[Animated Cards]]** | gif art, editing, keeping files small |
| 🎨 **[[Custom Art]]** | your own art, keeping a bot safe |
| 🤖 **[[Discord Bot]]** | a small discord.py bot |
| ⚡ **[[Caching and Speed]]** | what's cached and how fast it is |
| ❓ **[[FAQ]]** | the usual problems |

The full reference lives on the **[docs site](https://shresthvaibhav.github.io/akef-cards/)**.

## 🃏 A few cards

<table>
  <tr>
    <td width="33%"><a href="Card-Gallery#operator"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_1.jpg"></a><p align="center"><b>Operator</b></p></td>
    <td width="33%"><a href="Animated-Cards"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/animated_2.gif"></a><p align="center"><b>Animated</b></p></td>
    <td width="33%"><a href="Card-Gallery#profile"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/profile_3.jpg"></a><p align="center"><b>Profile</b></p></td>
  </tr>
  <tr>
    <td><a href="Card-Gallery#pull-history"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/pulls_2.jpg"></a><p align="center"><b>Pull history</b></p></td>
    <td><a href="Card-Gallery#exploration"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_3.jpg"></a><p align="center"><b>Exploration</b></p></td>
    <td><a href="Card-Gallery#endgame"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/monument_event_2.jpg"></a><p align="center"><b>Monument</b></p></td>
  </tr>
</table>

Data comes from [akef](https://github.com/ShresthVaibhav/akef), use that if you only want the numbers.
