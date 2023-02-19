## Analyseren

Bij het analyseren gingen we met onze squad eerst bedenken op wat voor soort dingen je allemaal zou kunnen filteren. We moesten de verschillende dingen onderverdelen in ambigue en ... Nadat ik dit met mijn groepje had gedaan gingen we schetsen maken. Ik vond het best wel lastig hoe ik de layout moest maken met de verschillende filters. Uiteindelijk ben ik op het idee gekomen te filteren tussen 5 hobby's of 'andere hobby'. Ik weet niet of dit uiteindelijk gemaakt kan gaan worden aangezien de hobbies nog niet in de API staan.

## Ontwerpen

Bij het schetsen had ik het idee om te gaan filteren op hobby. Ik ben helaas vergeten een breakdown schets te maken. Ik had namelijk heel veel zin om in Figma mijn schets uit te werken omdat ik meer wil oefenen met Figma. Bekijk hieronder wat ik heb uitgewerkt in Figma:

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

## Integreren

Het integreren heb ik net zo gedaan als met mijn visitekaartje, via cyclic.sh.

## Testen