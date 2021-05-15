**Wat zijn templating engines?**
Een template Engine kan je dynamische content creëren. Dit doe je door een map te maken genaamd views waar je vervolgens je templates met extensie in plaatst. De server gaat dit vervolgens renderen naar de frontend, en hiermee kun je stukken code via je template laden.
Bijvoorbeeld: als je een bepaalde lettertype wilt.

In het HTML bestand moet overal alles hetzelfde zijn, dan kun je in je views hier een bestand van maken ,en in de andere HTML bestanden alleen dit stukje implementeren, en op de frontend wordt dan overal die juiste code geladen. Hiermee werk je sneller met templates, kun je dynamisch werken (door bijvoorbeeld de <title> tag in het template te zetten, en in de parameters de title mee te geven, dan wordt deze in de HTML geladen als title) Zo hoef je niet statisch aan de bestanden te werken en te veranderen, maar kun je de waardes meegeven.

Ik heb naar de volgende template engines onderzoek gedaan:

## **EJS**
EJS werd bij de lessen van Back-end veel gebruikt en werdt vooral behandeld als voorbeeld. De voorbeelden leken handig te gebruiken die je in de les kreeg. Maar ik ging dan onderzoek doen hoe EJS werkt en vondt het niet goed voor mij. EJS implementeert het template met <% en if statements en dat vond ik verwarrend en niet als clean code om te kunne gebruiken.
een voorbeeld hier van is:
  <h2><%= user.name %></h2>
<% } %>

## **Pug**
Pug vond ik te veel lijken op hoe wij HTML schrijven maar het bleek niet hetzelfde manier te zijn maar net iets anders. Hierdoor moest je dan de HTML ook anders gaan schrijven. En als ik PUG zou gaan gebruiken zou ik meer in de war raken omdat ik gewndt bent om HTML om een speciefieke manier te schrijven..
Een voorbeeld hier van is:
  head
    title= title
  body
    h1= message

## **Handlebars**
### (Ik heb voor Handelbars gekozen)
Bij het bekijken van handlebars vondt ik deze het beste die bij mij past het manier van schrijven vondt ik meer voor mij als clean code.
Na het bekijken van handelbars vondt ik het meer duidelijk om te bergijpen hoe je ermee moet om gaan. Ik heb een paar videos bekeken hoe je met handelbars moest werken en vond ik dat fijn.
Een voorbeeld hoe handelbars wordt geschreven:
<p>{{firstname}} {{lastname}}</p>

Geraadpleegde bronnen: https://handlebarsjs.com/guide/#installation https://expressjs.com/en/guide/using-template-engines.html https://ejs.co https://www.npmjs.com/package/pug