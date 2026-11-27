Every `render_*` gives a Pillow image (or a list for multi page cards). `template=` picks the look,
`hidden=True` blurs the UID. Click any card for the full size.

| Card | Call | Templates | Needs |
| --- | --- | --- | --- |
| Operator | `render(build)` | 2 | Enka or SKPORT |
| Animated operator | `render_animated(build, gif)` | 2 | Enka or SKPORT |
| Compare | `render_compare(uid_a, uid_b, "Yvonne")` | 2 | Enka |
| Profile | `render_profile(player)` | 3 | Enka or SKPORT |
| Live status | `render_live(live)` | 2 | SKPORT |
| Roster | `render_roster(roster)` | 1 | SKPORT |
| Factory | `render_factory(factory)` | 2 | SKPORT |
| Exploration | `render_exploration(exploration)` | 3 | SKPORT |
| Pull history | `render_pulls(history)` | 2 | SKPORT |
| Monument | `render_monument(monument)`, `render_monument_event(monument)` | 1 + 2 | SKPORT |
| Contract | `render_contract(contracts)`, `render_contract_detail(detail)` | 2 + 2 | SKPORT |
| Wiki | `render_wiki_pages(page)` | 2 | SKPORT wiki |

## Operator

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_1.jpg"><p align="center"><code>template=1</code></p></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/operator_2.jpg"><p align="center"><code>template=2</code></p></td>
</tr></table>

## Compare

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/compare_1.jpg"><p align="center"><code>template=1</code></p></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/compare_2.jpg"><p align="center"><code>template=2</code></p></td>
</tr></table>

## Profile

<table><tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/profile_1.jpg"><p align="center"><code>template=1</code></p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/profile_2.jpg"><p align="center"><code>template=2</code></p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/profile_3.jpg"><p align="center"><code>template=3</code></p></td>
</tr></table>

## Live status

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/live_1.jpg"><p align="center"><code>template=1</code></p></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/live_2.jpg"><p align="center"><code>template=2</code></p></td>
</tr></table>

## Roster n Factory

<table><tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/roster.jpg"><p align="center">roster</p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/factory_1.jpg"><p align="center">factory <code>template=1</code></p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/factory_2.jpg"><p align="center">factory <code>template=2</code></p></td>
</tr></table>

## Exploration

<table><tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_1.jpg"><p align="center"><code>1</code> to-do</p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_2.jpg"><p align="center"><code>2</code> rings</p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/exploration_3.jpg"><p align="center"><code>3</code> poster</p></td>
</tr></table>

## Pull history

<table><tr>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/pulls_1.jpg"><p align="center"><code>template=1</code></p></td>
<td width="50%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/pulls_2.jpg"><p align="center"><code>template=2</code></p></td>
</tr></table>

## Endgame

<table><tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/monument.jpg"><p align="center">monument overview</p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/monument_event_1.jpg"><p align="center">monument event <code>1</code></p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/monument_event_2.jpg"><p align="center">monument event <code>2</code></p></td>
</tr><tr>
<td><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/contract_1.jpg"><p align="center">contract <code>1</code></p></td>
<td><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/contract_detail_1.jpg"><p align="center">contract detail <code>1</code></p></td>
<td><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/contract_detail_2.jpg"><p align="center">contract detail <code>2</code></p></td>
</tr></table>

## Wiki cards

<table><tr>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/wiki_1.jpg"><p align="center">overview <code>1</code></p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/wiki_2.jpg"><p align="center">overview <code>2</code></p></td>
<td width="33%"><img src="https://raw.githubusercontent.com/ShresthVaibhav/akef-cards/main/docs/images/wiki_talents.jpg"><p align="center">talents</p></td>
</tr></table>

Code n options for each card are on the [docs site](https://shresthvaibhav.github.io/akef-cards/cards/).
