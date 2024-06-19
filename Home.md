## Bouwen van een blokpagina

Nu aan het eind van het jaar heb ik al mijn notities overgezet in een blokpagina. Dit heb ik gedaan met een JSON file. Zo kan ik gemakkelijk een nieuwe We-Love-Web toevoegen.
Dit ziet er zo uit:

``` JSON

{
    "data": [
      {   
        "id": "5",
        "title": "Fenna de Wilde",
        "color": "#3498db",
        "emoji": "📱",
        "short_description": "Over haar projecten en werk",
        "date": "19/01/2024",
        "description": "Fenna de Wilde is een creative content developer en ze is nu al twee jaar werkzaam bij Bakken & Baeck. Hiervoor had je bij Build and Amsterdam gewerkt en dat was meer e-commerce. In totaal is ze al 4.5 jaar werkzaam in de wereld van frontend en design.\nTijdens de we-love-web liet ze meerdere sites zien waar zij aan had gewerkt. Er was zelfs een site bij die genomineerd was als website van het jaar.\nZe had recentelijk ook aan een crypto website gewerkt waarbij ze de branding van crypto zelf wilde veranderen. De website heet Phantom en zij wilden de site vriendelijker eruit laten zien. Zwart kan namelijk mensen afschrikken die niks begrijpen van cryptocurrency.\nIn het bedrijfsleven weten vrij weinig mensen af van toegankelijkheid. Dit moet eigenlijk wel zo zijn. Als een website niet voor iedereen toegankelijk is, dan heb je er niks aan. Een website gaat vooral over bruikbaarheid en gaat om de gebruiker.\nToegankelijkheidsrichtlijnen. Focus state voor keyboard gebruikers: Niet alle gebruikers bedienen een interface met een muis. Je kunt dan een focus state toevoegen door een :focus-visible te gebruiken.\nAria attributes: Ze geven aanvullende informatie aan hulptechnologieen over het gedrag en de structuur van je code.\nAria controls: Als een element het andere element controleert. Het element dat wordt gecontroleerd krijgt een id en het andere krijgt een aria-controls.\nZorg ervoor dat je carrousels ook toegankelijk zijn. Dit is vrij lastig als je bijvoorbeeld erdoorheen wil tabben. De carrousels moeten een role=“group” hebben.\nVermijd het gebruik van li elementen voor je slides. Als je slides verbergt, zal het aangekondigde aantal li-items niet overeenkomen met het werkelijke aantal slides.\nEr zijn dus veel verschillende toegankelijkheidsprincipes in code waar rekening mee gehouden moet worden. Dit kan uiteindelijk, wanneer dit goed uitgevoerd is, gecontroleerd worden aan de hand van toegankelijkheidstesten en als er nog iets mist kan dit in een iteratie nog aangepast worden."
      },
      {   
        "id": "2",
        "title": "Ischa Gast",
        "color": "#FF6D3F",
        "emoji": "🔥",
        "short_description": "Over toegankelijkheid",
        "date": "20/10/2023",
        "description": "Ischa vertelde zijn verhaal zeer duidelijk. Hij is werkzaam bij Schiphol en hij richt zich vooral op toegankelijkheid. Hij toonde ons bijvoorbeeld meerdere voorbeelden uit het dagelijks leven waar rekening is gehouden met dit onderwerp. Zo liet hij zien dat er een liedje van Rihanna op tv volledig was vertaald in gebarentaal, zodat doven of slechthorenden ook het liedje konden 'beluisteren'. Ook had hij een voorbeeld bij het zicht van een metrostation. Hij vertelde echter ook dat er vaak exclusie plaatsvindt voor mensen die beperkt zijn (en volgens hem is iedereen wel op een bepaalde manier beperkt in iets, want je kan bijvoorbeeld wel een tv show horen in een ideale omgeving maar niet met veel achtergrondgeluid, dus dan ben je afhankelijk van ondertiteling). Zelfs de meest gebruikte site (Google) is niet volledig toegankelijk, wat best wel dramatisch is. Zo zie je dat er op internationaal gebied niet voldoende wordt gelet op toegankelijkheid in websites (maar dus ook in het echte leven). Ischa liet dit weer zien aan de hand van een voorbeeld. Op de site van Hema was er bijvoorbeeld een link niet goed gedefineerd, waardoor mensen die blind zijn niet kunnen begrijpen waar de link naar leidt. Hij gaf ook een voorbeeld uit het dagelijks leven van een vorm van exclusie op zijn werk. Op Schiphol zijn er namelijk uitlegpalen met geluid, maar dit is natuurlijk niet toegankelijk voor mensen die doof zijn. Als laatste punt zei hij nog dat bepaalde kleuren ook voor ontoegankelijkheid kan zorgen (wat ook besproken is in een workshop op de opleiding over kleurtheorie). Bepaalde kleuren kunnen er bijvoorbeeld voor zorgen dat iets minder of juist meer zichtbaar is."
      },
      {   
        "id": "4",
        "title": "Julia Miocene",
        "color": "#8e44ad",
        "emoji": "🌸",
        "short_description": "CSS animaties",
        "date": "15/12/2023",
        "description": "Julia Miocene vertelde in haar we-love-web over css en zij liet een paar animaties zien die zij gemaakt had. Zij vertelde dat in 1996 werd CSS geïntroduceerd en tijdens haar presentatie deelde ze inzichten over de evolutie van animaties, van de eerste animatie in 1900 tot de eerste CSS-geanimeerde creatie in 1996. Deze historische ontwikkeling inspireerde haar om zich te verdiepen in CSS-animaties. Julia staat bekend om het creëren van boeiende CSS-animaties met alleen HTML en CSS. Haar uitdaging is om steeds meer karakter en levendigheid toe te voegen aan animaties en cartoons. De animaties die ze deelde waren van zowel van andere makers als van haarzelf, die ze op CodePen had gemaakt. Haar motivatie? Het leren van nieuwe dingen, het proberen van nieuwe technieken, plezier hebben, burn-out voorkomen, vaardigheden ontwikkelen in verwante gebieden, deel uitmaken van een creatieve gemeenschap en bijdragen aan de vooruitgang van technologie. Voor degenen die geïnteresseerd waren in het starten met CSS-animaties, raadde ze bronnen aan zoals Codepen.io/challenges, Cssbattle.dev, en 100daysCSS.com."
      },

```

Ik heb gekozen om geen server te gebruiken, maar JavaScript. Niet heel PE (I know!).
Zo ziet mijn JavaScript eruit:

``` JavaScript

document.addEventListener('DOMContentLoaded', () => {
    fetch('data.json')
        .then(response => {
            if (!response.ok) {
                throw new Error('Netwerkrespons was niet ok.');
            }
            return response.json();
        })
        .then(json => {
            if (!Array.isArray(json.data)) {
                throw new Error('Verwacht een array als resultaat.');
            }

            // Sorteer de data op ID van hoog naar laag
            const sortedData = json.data.sort((a, b) => b.id - a.id);

            const container = document.querySelector('.blog-container');
            sortedData.forEach(post => {
                const card = document.createElement('div');
                card.className = 'card';
                
                const link = document.createElement('a');
                link.href = `details.html?id=${post.id}`;
                link.className = 'card-link';

                const topContainer = document.createElement('div');
                topContainer.className = 'top-container';
                topContainer.style.backgroundColor = post.color;
                topContainer.innerHTML = `<div class="emoji">${post.emoji}</div>`;
                
                const bottomContainer = document.createElement('div');
                bottomContainer.className = 'bottom-container';
                bottomContainer.innerHTML = `
                    <div class="bottom-content">
                        <h2>${post.title}</h2>
                        <p>${post.short_description || 'undefined'}</p>
                        <p>${post.date || 'Datum'}</p>
                    </div>
                `;

                link.appendChild(topContainer);
                link.appendChild(bottomContainer);
                card.appendChild(link);
                container.appendChild(card);
            });
        })
        .catch(error => {
            console.error('Er was een probleem met de fetch-operatie:', error);
        });
});

```
Ik maak gebruik van InnerHtml, waar dan de data zit.