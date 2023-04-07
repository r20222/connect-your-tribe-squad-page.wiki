## Analyseren

Bij het analyseren gingen we met onze squad eerst bedenken op wat voor soort dingen je allemaal zou kunnen filteren. We moesten de verschillende dingen onderverdelen in ambigue en ... Nadat ik dit met mijn groepje had gedaan gingen we schetsen maken. Ik vond het best wel lastig hoe ik de layout moest maken met de verschillende filters. Uiteindelijk ben ik op het idee gekomen te filteren tussen 5 hobby's of 'andere hobby'. Ik weet niet of dit uiteindelijk gemaakt kan gaan worden aangezien de hobbies nog niet in de API staan.

## Ontwerpen

Om ideeën te verkennen heb ik eerst wat ideeën geschetst:

<img src="https://user-images.githubusercontent.com/101579892/230609227-53c867ef-f2cb-4b10-863d-d8fb2af17547.jpg" width="300">
<img src="https://user-images.githubusercontent.com/101579892/230609359-ddbdb391-ad76-4b1b-8ff5-9601a4c6b475.jpg" width="300">


Bij het schetsen had ik het idee gekregen om te gaan filteren op hobby. Ik ben helaas vergeten een breakdown schets te maken. Ik had namelijk heel veel zin om in Figma mijn schets uit te werken omdat ik meer wil oefenen met Figma. Bekijk hieronder wat ik heb uitgewerkt in Figma:

![image](https://user-images.githubusercontent.com/101579892/219943586-67e92e04-7f03-45cf-b735-52f7a173d1cf.png)


## Bouwen

Ik vond het heel lastig om te gaan beginnen met bouwen vanwege Node.js en Json. Dankzij de hulp van mijn klasgenoot heb ik Justus zijn voorbeeld in deze repository gezet zodat ik al een beetje een begin had van hoe het eruit kan komen te zien met de klas erin. Daarna ben ik alles gaan veranderen en heb een heleboel code verwijderd. Ik heb mijn layout uitgewerkt met onder andere flexbox, en had bij de code/design review alleen nog de mobile first versie gemaakt. Wat ik niet goed had gedaan is dat ik op de client-side heb gefilterd (de klas na een klik op de knop tevoorschijn getoverd), ik had dit moeten maken met een link naar deze bestanden. Ik vind dit nog echt heel erg moeilijk, en moet nog uitzoeken hoe ik dit voor elkaar krijg. Na alle feedback die ik heb gehad van mijn klasgenoten over het design heb ik besloten om het helemaal opnieuw te maken maar dit keer met grid. Daar ben ik nu nog mee bezig en het ziet er al beter uit dan met alleen flexbox.

### Nieuwe sport.ejs pagina

Ik heb een beetje gespiekt bij een klasgenoot hoe ik de data kan koppelen aan een nieuwe pagina. Dit heb ik in het index.js bestand toegevoegd met: 

```ejs
// Maak een route voor sport.ejs
app.get('/sport', (request, response) => {
  console.log(request.query.squad)

  response.render('sport', data)
})
```

Dit is bijna hetzelfde als in het voorbeeld, maar ik snapte maar niet waarom het niet werkte. Uiteindelijk kwam het gewoon omdat ik de locale server even opnieuw moest opstarten. Dit moet blijkbaar als je een verandering hebt toegepast in de index.js bestand.


### Filteren op squad

Omdat de hobbies nog niet beschikbaar zijn en ik toch wil oefenen met het filteren heb ik ervoor gekozen om tijdelijk even te filteren op squad.
Om de verschillende squad data binnen te halen moest ik dit in index.js coderen. Bekijk de volgende code:

```JS
// data squad c voor sport (omdat ik niet kan filteren op hobby)
const url = 'https://whois.fdnd.nl/api/v1/squad/squat-c-2022'
const data = await fetch(url)
  .then((response) => response.json())
  .catch((error) => error)

console.log(data)


// data squad b voor gamen (omdat ik niet kan filteren op hobby)
const urlB = 'https://whois.fdnd.nl/api/v1/squad/squad-b-2022'
const dataB = await fetch(urlB)
  .then((response) => response.json())
  .catch((error) => error)

  console.log(dataB)

// data squad a voor muziek (omdat ik niet kan filteren op hobby)
const urlA = 'https://whois.fdnd.nl/api/v1/squad/squad-a-2022'
const dataA = await fetch(urlA)
  .then((response) => response.json())
  .catch((error) => error)

  console.log(dataA)

```
In deze bovenstaande code heb ik een variabele naam voor de link waar de squad data in staat. Daaronder heb ik een variabele gedefinieerd die de data ophaald. Eerst lukte het niet en kreeg ik ook squad c bij gamen, ik snapte niet wat ik fout deed, maar had bij de code fetch(url) staan ipv fetch(urlB).

Vervolgens heb ik ervoor gekozen om bijvoorbeeld de knop van gaming squad b te laten zijn. Om de opgehaalde data naar de pagina van gamen te laten gaan heb ik de volgende code geschreven:

```JS
app.get('/gamen', (request, response) => {
  console.log(request.query.squad)

  response.render('gamen', dataB)
})
```

Door deze code kan je nu de leerlingen van de squads vinden door op de verschillende knoppen te drukken.


### grid probleem

Ik had bedacht om grid te gaan gebruiken om netjes de buttons met de tekst te laten uitlijnen, dit was gelukt maar ik ben veel te specifiek geweest met grid waardoor als je een knop aandrukt dat de data die ik binnenhaal heel gek in het grid komt te staan. De docent zegt dat ik veel te specifiek ben geweest. Bekijk de onderstaande code:

```CSS
main {  
  display: grid;
  grid-template-columns: 1fr 1fr;
  grid-template-rows: 0.3fr 0.4fr 0.4fr 1.5fr 1.5fr 1.5fr 0.2fr;
  gap: 0px 0px;
  grid-auto-flow: row;
  grid-template-areas:
    "FDND FDND"
    "explanation explanation"
    "chosen-hobby chosen-hobby"
    "button-sport button-gaming"
    "button-music button-social"
    "button-read button-laptop"
    ". .";
}

.FDND { grid-area: FDND; }

.explanation { grid-area: explanation; }

.chosen-hobby { grid-area: chosen-hobby; }

.button-sport { grid-area: button-sport; }

.button-gaming { grid-area: button-gaming; }

.button-music { grid-area: button-music; }

.button-social { grid-area: button-social; }

.button-read { grid-area: button-read; }

.button-laptop { grid-area: button-laptop; }

```

Door deze code pas ik eigenlijk op de hele main, grid toe. Dit is dus niet handig voor als er veranderingen op de pagina plaats gaan vinden. De docent heeft mij een codepen voorbeeld gegeven waarbij je dus een grid kan maken op deze manier:

```CSS
.wrapper {
  display: grid;
  grid-template-columns: 100px 100px 100px;
  grid-gap: 10px;
  background-color: #fff;
  color: #444;

}
```

bekijk de link naar codepen: [codepen](https://codepen.io/rachelandrew/pen/BNXyQa)

Het is mij uiteindelijk gelukt om op deze manier een mooie goedwerkende grid te maken. Bekijk bijvoorbeeld de code hieronder voor de mobiele versie:

```CSS
.grid-container{
  width: 100%;
  margin-top: 2rem;
  justify-content: center;
  display: grid;
  grid-template-columns: repeat(1, 1fr);
  grid-gap: 1rem;
}
```

In dit code voorbeeld geef ik met grid-template-columns: repeat(1, 1fr); aan dat ik 1 column wil die 1fr groot is. Hierdoor kreeg ik netjes de knoppen onder elkaar.


### mediaquery probleem

Ik had een stom probleem waarbij de mediaquery niet werkte, en dit bleek uiteindelijk te liggen aan een spatie die ik erin had moeten zetten. bekijk de code hieronder:

```CSS
// Zo moet het niet:
@media screen and(min-width: 375px){}
```

```CSS
// Zo moet het wel:
@media screen and (min-width: 375px){}
```


### Netjes uitlijnen van de tekst boven grid-buttons


```CSS
 main{
      display: flex;
      flex-direction: column;
    }
   .grid-container{
    width: 80%;
    justify-content: center;
    align-self: center;
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    grid-gap: 1rem;
  }
```

```CSS
 .explanation{
    color: white;
    margin-left: 0rem;
    margin-right: 0rem;
    width:80%;
    align-self:center;
    justify-self: flex-start;
  }

  main > h3{
    color: hotpink;
    margin-left: 0rem;
    width:80%;
    align-self:center;
    justify-self: flex-start;
  }
```

In deze code is het belangrijk om te zien dat de main flexbox gebruikt en dat de grid-container grid gebruikt. De grid- container staat in het midden vanwege flexbox in de main. Ik heb de teksten uit kunnen lijnen met de grid-container door het dezelfde width te geven, en ze allebei in het midden te laten plaatsen.


## Integreren

Het integreren heb ik net zo gedaan als met mijn visitekaartje, via cyclic.sh.

## Testen

Bij het testen kwam ik wat problemen tegen zoals dat ik de mooie grid container alleen kreeg te zien bij squad C, later kwam ik er dankzij een klasgenoot achter dat ik een foutje had geschreven in de index.js. Dit heb ik opgelost en na de juiste class bij allemaal te hebben toegevoegd werkte het precies zoals ik wilde. Verder hebben we afgelopen vrijdag een design review gedaan, hier heb ik een aantal waardevolle tips gekregen waarvan ik de meeste heb verwerkt in mijn squadpage. Zoals het netjes laten uitlijnen van de tekst boven de buttons, de icons allemaal een zelfde grootte te geven, een mooi hover effect toe te voegen bij de buttons etc.