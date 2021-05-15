**- Chapter 4:   Datastructures: Objects and Arrays**

**Data sets**
Om een groep data reeks te bewaren in JavaScript gebruik je een Array.
Deze Array wordt geschreven als een lijst en bestaat uit twee blok hakken en komma's om de waardes uit elkaar te halen.

Een voorbeeld hiervan is:

let reeks = [5, 6, 2, 9]
 
Je kunt deze waardes terug halen via hun index. De eerste waarde uit een Array begint met index 0, als je naar de tweede index kijkt dan is deze 1 en als je naar de derde kijkt is deze dan 2 enz.

Voorbeeld:

let reeks = [5, 6, 2, 9]
console.log(reeks[1]);
// haalt waarde 6 op

**Properties**
Je kunt ook properties van data halen in javascript bijvoorbeeld myString.length (krijg je de length van de string) en Math.max (the maximum function).

Er zijn twee manieren om properties uit javascript te halen door een punt of  blok haken.

Voorbeeld:

let reeks = [7, 8, 4, 2, 6, 6, 9]
console.log(naam.length);
// haalt hoeveelheid van reeks op: 7 waardes
Dit doe je door een punt . of blok haken [ ] achter de waarde te zetten.

Het verschil tussen deze twee is dat blok haken een string is met een eigen gekozen naam. En bij de punt staat de property name vast en kan het geen getal zijn.

**Methodes**
Properties kunnen ook een functie bevatten en dat wordt een methode genoemd. Elke string heeft een toUpperCase property.

Let game = “Fifa21”.toUpperCase();
Console.log(game);

Het volgende komt er dan uit: FIFA21

**Object**
Waardes van het type Object hebben willekeurige collecties van properties. Hoe we die maken is door braces te gebruiken als een expressie.
Ook geldt het dat als namen geen geldige bindingsnamen of nummers hebben moeten zij tussen aanhalingstekens gezet worden.

Gaming = {
Naam = “jar”,
nummer = “21”
}

**JSON**
**Javascript Object Notation:**Json wordt gebruikt om data van een servers te versturen naar een webpagina. De webpagina kan zo een JSON bestand uitlezen.
Alle properties moeten hier quoted zijn en alleen simpele data expressies kunnen gelezen worden. dus geen function aanroepingen of comments enz.


**- Chapter 13: Javascript and the browser**
Het internet leeft sinds 1980. het is in die tijd heel veel verandert. We zijn een lange weg gekomen. Een netwerk protocol beschrijft een vorm van communicatie tussen meerdere computers in een netwerk. We spreken van een netwerk als we computers hebben die met elkaar kunnen communiceren.

**HTTP(Hypertext Transfer Protocol)** is een voorbeld van een netwerk protocol. Hiermee kunnen we websites bekijken en dit protocol zorgt voor de communicatie tussen een browser en een server. In een URL staat dan ‘http://www.youtube.com’

**TCP(Transmission Control Protocol)** is een protocol dat ervoor zorgt dat er gegevens worden overgedragen op het internet via netwerkverbindingen of computernetwerken. Hij kan gegevens in een datastroom versturen en zorgt ervoor dat gegevens aankomen op hun bestemming. Communicatiefouten kunnen ook opgevangen worden.

**WWW(World Wide Web)** is een reeks van protocollen die het ons mogelijk maakt om webpagina’s in een browser te bezoeken. Om onderdeel van het Web te worden, moet je verbonden zijn met het internet en het laten luisteren van port 80 met het HTTP protocol.

**HTML(Hypertext Markup Language)** is een bestand dat gebruikt wordt voor het maken van webpagina’s. Dit bestand bevat links, headings, paragrafen en foto’s. CSS en JS kunnen ook in een HTML bestand gemaakt worden. Dit wordt wel ten sterkste afgeraden, omdat het voor een chaotische werksfeer zorgt.
Een voorbeeld hiervan is:
![code](https://user-images.githubusercontent.com/74105567/115565985-28f9ac00-a2ba-11eb-836d-f165d2654bc7.png)


**Sandboxing** is er om gebruikers te beschermen tegen onveilige toestanden tijdens het bezoeken van een website in de browser. Denk aan virussen, hacken of gestolen gegevens.

**- Chapter 14: The Document Object Model**

Een HTML is een bestand dat uit meerdere blokken bestaat. Het bestaat uit een head, body en footer. Dit zorgt voor een duidelijk structuur, wat het DOM dan makkelijk kan lezen.
een voorbeeld hiervan is:
![html](https://user-images.githubusercontent.com/74105567/115565198-77f31180-a2b9-11eb-963b-a99bfe598f65.png)



Het DOM ziet eruit als een boom. Elementen zijn gestructureerd binnen het DOM met de hiararchie van HTML. HTML elementen kunnen opgemaakt worden door CSS. JS kan CSS properties ook manipuleren.

In JS kun je ook HTML elementen veranderen. Elk object heeft een die parentNode property en elk element heeft een childNodes property. Hiermee kan er genavigeerd worden door de verschillende elementen.

De querySelector geeft het eerste element in het document dat overeenkomt met de opgegeven sector. Dit is gebruikelijk als je een specifiek element wilt aanroepen.

De querySelectorAll methode, wat gedefinieerd is op zowel het document object als element nodes, neemt een selector string en geeft een NodeList terug met alle elementen waarmee het overeenkomt.
