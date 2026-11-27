Swap the operator splash for your own art with `art=`. Works on both operator templates.

```py
image = await cards.render(build, art=Path("my_art.png"))
image = await cards.render(build, art=attachment_bytes, template=2)
image = await cards.render(build, art=pillow_image)
image = await cards.render(build, art="https://example.com/art.png", allow_remote=True)
```

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/art_pigeonfight99_1.jpg"><p align="center">art by pigeonfight99</p></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/art_kisaragi_pana_2.jpg"><p align="center">art by kisaragi_pana</p></td>
</tr></table>

## In a bot

Text urls and text paths are off by default. That's on purpose: if a user can type a path and you pass it
straight in, they could make your bot open files on your machine.

- uploads: pass the bytes, that's always fine
- links from users: `allow_remote=True` is ok, private and local addresses stay blocked, downloads stop at 15 MB
  and after 3 redirects
- never turn on `allow_local` for anything a user typed

## When a url fails

Some hosts block scripts. Download it yourself (or take it as an upload) and pass the bytes.

Custom art cards aren't cached, the art behind a url can change.
