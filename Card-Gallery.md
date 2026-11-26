Every `render_*` gives a Pillow image (or a list for multi page cards). `template=` picks the look,
`hidden=True` blurs the UID.

| Card | Call | Templates | Needs |
| --- | --- | --- | --- |
| Operator | `render(build)` | 1 light, 2 dark | enka or skport |
| Animated operator | `render_animated(build, gif)` | 1, 2 | enka or skport |
| Compare | `render_compare(uid_a, uid_b, "Yvonne")` | 1, 2 | enka |
| Profile | `render_profile(player)` | 1, 2, 3 | enka or skport |
| Roster | `render_roster(roster)` | 1 | skport |
| Pull history | `render_pulls(history)` | 1, 2 | skport |
| Live status | `render_live(live)` | 1, 2 | skport |
| Factory | `render_factory(factory)` | 1, 2 | skport |
| Exploration | `render_exploration(exploration)` | 1, 2, 3 | skport |
| Monument | `render_monument(monument)` | 1 | skport |
| Monument event | `render_monument_event(monument)` | 1, 2 | skport |
| Contract | `render_contract(contracts)` | 1, 2 | skport |
| Contract detail | `render_contract_detail(detail)` | 1, 2 | skport |
| Wiki | `render_wiki_pages(page)` | 1, 2 | skport wiki |

## Operator

![operator light](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_1.jpg)
![operator dark](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_2.jpg)

## Profile

![profile](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/profile_1.jpg)
![profile poster](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/profile_3.jpg)

## Pulls

![pulls](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/pulls_1.jpg)
![pulls poster](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/pulls_2.jpg)

## Exploration

![exploration to-do](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_1.jpg)
![exploration rings](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_2.jpg)
![exploration poster](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_3.jpg)

## Endgame

![monument](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/monument.jpg)
![monument event](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/monument_event_2.jpg)
![contract detail](https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/contract_detail_1.jpg)

The rest (live, factory, roster, compare, wiki) are in the
[README](https://github.com/ShresthVaibhav/akef-cards#every-card).
