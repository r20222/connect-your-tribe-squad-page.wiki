## Analyseren

Iedereen uit mijn groepje heeft sterren uitgedeeld aan elkaar, daarna hebben we de squadpage met de meeste sterren gekozen om gezamenlijk aan verder te werken. We gingen gezamenlijk de website analyseren op dingen die misschien nog verbeterd kunnen worden en hebben hier issues over ingeschoten. Nadat we dat gedaan hadden gingen we gelijk verder met bouwen.

## Ontwerpen

Ontwerpen hebben we overgeslagen omdat de website al zo goed als af was. We wilden alleen hier en daar kleine verbeteringen maken.

## Bouwen

### Prefix

We hadden een issue gekregen over dat de prefix miste bij het weergeven van de namen op de website. Ik had deze issue op mij genomen om te gaan oplossen. Ik heb de repository geopend met github desktop en had een nieuwe branch aangemaakt om op te gaan werken zodat ik niet per ongeluk de code zou verpesten. Toen ik de code had geopend in VScode maakte ik een lokale hostlink met npm start en begon de code aan te passen. Ik heb het opgelost door `<%= member.prefix %>` toe te voegen. 


### Zoekbalk

Ik had zelf een issue ingeschoten over dat het misschien leuk zou zijn om een werkende zoekbalk te maken. Het leek mij leuk om met CSS alvast te proberen om een zoekbalk tevoorschijn te laten komen als je erop drukt. Het was nog niet zo eenvoudig om dit te laten werken zoals ik wilde. Om de een of andere reden kon ik niet toggelen met een class die dan van de huidige `display: none;` een `display:inline-block;` zou maken. Ik liet het aan een klasgenoot zien, en hij snapte ook niet waarom het niet werkte, en zelfs de chatgpt zei dat mijn code had moeten werken, helaas was dat niet het geval. Uiteindelijk heeft mijn klasgenoot mij geholpen en hadden we ipv display gewoon `opacity: 0;` en `opacity: 1;` gebruikt bij het toggelen. Dit werkte gelukkig wel, maar niet als je het `<label>` om de `<input>` plaatste. Daarom had ik uiteindelijk het `<label>` boven de `<input>` geplaatst en aan elkaar gekoppeld met `for`.

Zelf lijkt het mij heel lastig om de zoekbalk daadwerkelijk te laten werken, maar mijn klasgenoot is het gelukt om het te laten werken. Het ziet er nu heel vet uit dat wanneer je een naam in de zoekbalk tikt, die persoon bovenaan in de lijst komt te staan en anderen uit de lijst verdwijnen.

## Integreren

Nadat ik mijn aanpassingen had gemaakt en lokaal had getest ging ik de code committen naar mijn aangemaakte branch. Ik vermelde hierin met #22 de issue die ik hiermee oploste. Omdat ik een aparte branch had gemaakt was het ook belangrijk om daarna mijn code te gaan samenvoegen met de main. Dit heb ik gedaan door een pull request aan te maken en deze te mergen.

## Testen

Nadat ik mijn code had samengevoegd met de main ging ik testen of het goed was komen te staan ook in de live link. En dat was zo, dus ik was heel blij :)