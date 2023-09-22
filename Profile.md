## Idee
Het idee is dat je van elke member van de squads een avatar, naam en github tag ziet. Ook wordt je geredirect naar de github pagina als je op de card klikt. Dit idee is geïnspireerd op het design van Eliza.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/586ce4a4-684b-404f-8b64-631cb91701a2" width= 20%>

## Slicemachine
In de slicemachine heb ik eerst een repeatable slice gemaakt waarin je een image, naam, github tag en github link mee kan geven.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/e527b46c-3d8d-4e40-a7ef-2ce801bd3518" width= 40%>
<br>

### Data meegeven
Deze slice geef je daarna data in Prismic, dit doe je voor alle 48 members van de tribe. Ik heb hier veel hulp gehad van Ivar.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/681d296d-721f-49a5-9395-db4c5a49838a" width= 60%>

### Data ophalen
Je haalt deze gemaakte data daarna op door de code snippets die slicemachine je geeft te kopiëren in je visual studio code.

<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/36fa31b5-cb71-435c-b853-e24d99316ba3" width= 40%>

## Visual Studio Code
Ik heb voor bovenstaande velden in het kopje data ophalen wel aanpassingen moeten maken om het te laten werken. Zo heb je bijvoorbeeld {slice.items[0].name} in plaats van {item.name}. 

Bovenaan de pagina haal je de slice data op uit de slice in Prismic.
``` js
/** @type {import("@prismicio/client").Content.RichTextSlice} */
	export let slice;
```

### Versie 1
In de eerste versie haalde ik de members individueel op door de array handmatig langs te gaan van member 0 t/m 47. Dit zorgde voor veel regels van herhalende code. (Dus het onderstaande stuk code 48 keer)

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

In deze versie kun je de aanpassingen die ik voor versie 1 moest maken weglaten. Zo kun je dus {item.name} gebruiken in plaats van {slice.items[0].name}.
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

### Animaties
Ik heb met [de code van Joost](https://github.com/joostf/skateboards) als inspiratie animaties toegevoegd aan de h1 en PrismicRichText velden.

Je begint door de animaties te importeren. Ik gebruik hier standaard Svelte transities dus ik verwijs hier naar de Svelte map.
```js
import { fly } from 'svelte/transition';
import { backOut } from 'svelte/easing';
import { onMount } from 'svelte';
```

De animatie wordt alleen afgespeeld als de boolean animate true is. Deze is standaard false. Animate is true onMount, dit betekent dat het true is als de pagina opgestart wordt. De animatie speelt dus af als je de pagina opent of refreshed.
```js
let animate = false;

onMount(() => {
	animate = true;
});
```

De if statement checkt of animate true is. Als animate true is zat de animatie afgespeeld worden. In de onderstaande animatie zal de tekst van de positie x: -200 het scherm in vliegen. Ik heb een unieke delay op beide onderdelen gezet zodat ze niet tegelijk inladen.
```js
{#if animate}
	<h1 in:fly={{ x: -200, easing: backOut, delay: 500 }}>
		<PrismicRichText field={slice.primary.hero_title} />
	</h1>
{/if}
```

De PrismicRichText laadt 500 milliseconden na de h1 pas in.
```js
{#if animate}
	<section in:fly={{ x: -200, easing: backOut, delay: 1000 }}>
		<PrismicRichText field={slice.primary.content} />
	</section>
{/if}
```

Hieronder is te zien hoe de animatie eruit zal zien op de website zelf

https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/fe95f767-22e2-49ca-85ef-25fc0d3a68dd

Ik heb de animatie geïnspecteerd in google en zoals je kunt zien laad het eerste gedeelte in na 500 milliseconden en het volgende gedeelte na 1000. Dit zijn precies de waarden die we hierboven bepaald hebben
 
![image](https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/8542d25b-54ec-48c7-be94-6ecb0ece4d58)

## Javascript
Ons originele idee was om aparte pagina's te hebben voor de squadpages. Ik had dus in eerste instantie routes aangemaakt voor de Squad A en Squad B pagina's. Omdat het niet lukte data in te laden op pagina's die niet de homepage waren heb ik er uiteindelijk voor gekozen alle data op de homepage te tonen. Om de illusie te geven van aparte pagina's heb ik ervoor gekozen de onnodige data niet te displayen. 

Het lukte me in eerste instantie niet om de javascript werkend te krijgen maar na een goede tip van Ivar heb ik het in de app.html gezet en dit werkte uiteindelijk.

De onderstaande code zorgt ervoor dat de juiste data weergeven wordt. Ik heb beide squads standaard op `display:none` gezet. Als de gebruiker op button1 klikt zal Squad A op `display:grid` gezet worden terwijl Squad B op `display:none` blijft en dit vice-versa met button2. Ook zal de 'clicked' class toegevoegd of verwijderd worden waar nodig.

```js
const button1 = document.getElementById("button1");
const button2 = document.getElementById("button2");
const option1 = document.getElementById("option1");
const option2 = document.getElementById("option2");

button1.addEventListener("click", function () {
	option1.style.display = "grid";
	option2.style.display = "none";

	button1.classList.toggle('clicked');
	button2.classList.remove('clicked');
});

button2.addEventListener("click", function () {
	option1.style.display = "none";
	option2.style.display = "grid";

	button2.classList.toggle('clicked');
	button1.classList.remove('clicked');
});
```

De clicked class die toegevoegd en removed wordt geeft de knop een andere kleur. Dit is om de gebruiker wat feedback te geven zodat duidelijk is op welke pagina ze zich bevinden.
```css
#button1.clicked,
#button2.clicked {
	background-color: aqua;
}
```

### Resultaat
Zero state
<br>
<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/01a491c6-582d-4d11-8d9d-214eba7e0bb6" width= 50%>

Squad A
<br>
<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/2e49e923-c008-40b2-ace2-d72c3617615d" width= 50%>

Squad B
<br>
<img src= "https://github.com/Trisjan/your-tribe-for-life-squad-page/assets/61830362/0a01f0b4-312a-4aca-85dc-c3d318668839" width= 50%>

