# Hoisting

### Wat is hoisting?:
Hoisting is een JavaScript mechanisme waarbij variabelen en functie verklaringen naar de top van hun scope worden verplaatst voordat code wordt uitgevoerd, het maakt niet uit of hun scope globaal of lokaal is.

**Var**
Het scope van een variabele die is gedeclareerd met het sleutelwoord var, is de huidige uitvoerings context. Dit is ofwel de omsluitende functie of voor variabelen die buiten een willekeurige functie zijn gedeclareerd, globaal.
Een van de voordelen van JavaScript dat function declarations in het geheugen plaatst voordat het een codesegment uitvoert, de geeft je de mogelijkheid dat je een functie kunt gebruiken voordat je deze in je code declareert.

**Voorbeeld 1:**
function catName(name) {
  console.log("My cat's name is " + name);
}

catName("Tiger");

/*
The result of the code above is: "My cat's name is Tiger"
*/

Het bovenstaande code is hoe je zou verwachten de code te schrijven om ervoor te zorgen dat het werkt.

**Voorbeeld 2:**
catName("Chloe");

function catName(name) {
  console.log("My cat's name is " + name);
}
/*
The result of the code above is: "My cat's name is Chloe"
*/

Ook al noemen we de functie eerst in onze code, voordat de functie wordt geschreven, werkt de code nog steeds. Dit komt door hoe context execution werkt in JavaScript.

hoisting werkt goed met andere gegeven stypen en variabelen. De variabelen kunnen worden geïnitialiseerd en gebruikt voordat ze worden gedeclareerd.

**Geraadpleegde bronnen:**

Hoisting in Javascript. (n.d.). Medium.Com. Geraadpleegd op 18 Mei, 2021, from https://medium.com/swlh/hoisting-in-javascript-10729798a326
Hoisting - MDN Web Docs Glossary: Definitions of Web-related terms | MDN. (2021, 28 april). MDN. https://developer.mozilla.org/en-US/docs/Glossary/Hoisting?retiredLocale=nl