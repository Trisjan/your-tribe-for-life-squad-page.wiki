## Idee
Het idee is dat je van elke member van de squads een avatar, naam en github tag ziet. Ook wordt je geredirect naar de github pagina als je op de card klikt.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/586ce4a4-684b-404f-8b64-631cb91701a2" width= 20%>

## Slice
In de slicemachine heb ik eerst een repeatable slice gemaakt waarin je een image, naam, github tag en github link mee kan geven.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/e527b46c-3d8d-4e40-a7ef-2ce801bd3518" width= 40%>
<br>

### Data meegeven
Deze slice geef je daarna data in Prismic, dit doe je voor alle 48 members van de tribe.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/681d296d-721f-49a5-9395-db4c5a49838a" width= 60%>


## Visual Studio Code
### Data ophalen
Je haalt deze gemaakte data daarna op door de code snippets die slicemachine je geeft te kopiëren in je visual studio code.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/36fa31b5-cb71-435c-b853-e24d99316ba3" width= 40%>

Ik heb voor de velden wel aanpassingen moeten maken om het te laten werken. Zo heb je bijvoorbeeld {slice.items[0].name} in plaats van {item.name}. 

Bovenaan de pagina haal je de slice data op uit de slice in Prismic.
``` js
/** @type {import("@prismicio/client").Content.RichTextSlice} */
	export let slice;
```

### Versie 1
In de eerste versie haalde ik de members individueel op door de array handmatig langs te gaan van member 0 t/m 47. Dit zorgde voor veel regels van herhalende code.

``` svelte
<div class="grid">
	<div class="div">
		<PrismicLink field={slice.items[0].github_link}>
			<PrismicImage field={slice.items[0].image} />
		</PrismicLink>
	</div>
	<div class="name">{slice.items[0].name}</div>
	<div class="github">@{slice.items[0].github_tag}</div>
</div>
```

### Versie 2

Ik heb uiteindelijk een loop gemaakt die langs alle items in de slice gaat. Zo heb je 48 keer minder code en kan je makkelijk een nieuwe member toevoegen door de 48 te wijzigen.

``` svelte
{#each slice.items.slice(0, 48) as item}
	<div class="grid">
		<div class="div">
			<PrismicLink field={item.github_link}>
				<PrismicImage field={item.image} />
			</PrismicLink>
		</div>
		<div class="name">{item.name}</div>
		<div class="github">@{item.github_tag}</div>
	</div>
{/each}
```