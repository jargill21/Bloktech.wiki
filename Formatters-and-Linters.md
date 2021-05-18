Door formatters en linters te gebruiken heb je mooi en schonere code, je brengt consistentie en structuur in je code aan. Het helpt verder ook met het aangeven van fouten en errors, waar je anders eerst iets op de server moet bekijken om een foutmelding te krijgen, zie je dit nu gelijk al in je code en werk je dus efficiënter en sneller. Formatters helpen met het maken van nettere code, Linters zoeken errors en foutmeldingen op. Verder worden ook problemen gedetecteerd voordat je het gaat testen, voorkomt dubbel werk.

## Formatters

### **Prettier**

**Wat doet prettier?:** 
Prettier gaat kijken nadat je de code schrijft als het ware netjes herschrijven. Het wordt dan opnieuw geprint in de stijl/regels die je vooraf hebt opgesteld. Dit doe je door eerst een .config file te maken en hierin alles vast te stellen, zo kan prettier dit hanteren en aan de hand hiervan de code herschrijven / stylen.

## Linters

### **ESLint**

**Hoe werkt Eslint?:**
EsLint werkt met een .config file en is gemaakt om errors te vinden, je kunt in je .config zelf regels schrijven. Je kan hier door ook eigen keuzes maken om te laten checken en verder kan je ook plugins hierop toevoegen. Er zijn veel mogelijkheden bij ESLint wat het goed maakt, maar dat het ook snel ingewikkeld maakt.

### **JSLint**

**Wat is JSlint?:**
JSLint is een linter die naar de syntax van je code kijkt. De linter checkt constant je code op syntax errors en geeft deze terug. Hierin wordt ook vermeld op welke coderegel en ruimte de error zit, en waarom deze fout is. Omdat je niet met een .config file werkt kun je geen custos aanpassingen maken. 
Wat JSlint wel doet is, dat het best 'streng' checkt, dus wanneer je in je .js bestand bijvoorbeeld een variabele hebt en deze geen waarde meegeeft krijg je hier een error voor. Terwijl je in theorie dit op de server kan zetten, dit is niet per definitie fout. Het is geen 'clean code' en niet optimaal, maar soms heb je dit nodig.

### **JSHint**

**Wat is JSHint?:**
JSHint is een linter die werkt op de CLI. JSHint draagt vooral bij aan het schrijven van consistentere code. Het fijne aan JSHint is dat het meerdere libraries ondersteund en dus vaak inzetbaar is.

Geraadpleegde bronnen: https://taiyr.me/what-is-the-difference-between-code-linters-and-formatters https://www.codeguru.com/tools/the-top-five-javascript-linting-tools.html https://jslint.com https://www.npmjs.com/package/eslint
