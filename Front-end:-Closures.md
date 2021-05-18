### Closures

Het concept van closures is gerelateerd aan Lexical Scope. Een closure wordt gemaakt wanneer een innerlijke functie probeert toegang te krijgen tot de scope chain van zijn uiterlijke functie, dit betekent dat de variabelen buiten de directe lexicale scope vallen. 
Closures bevatten hun eigen scope chain, de scope chain van hun parents en de global scope.
Een closure heeft niet alleen toegang tot de variabelen die in de buitenste functie zijn gedefinieerd, maar ook tot de argumenten van de buitenste functie.

Een closure heeft ook toegang tot de variabelen van zijn externe functie, zelfs nadat de functie is teruggekeerd. Hierdoor kan de geretourneerde functie toegang behouden tot alle bronnen van de buitenste functie.

Wanneer u een innerlijke functie van een functie retourneert, wordt de geretourneerde functie niet aangeroepen wanneer je de uiterlijke functie probeert aan te roepen. Je moet eerst de aanroep van de buitenste functie in een aparte variabele opslaan en vervolgens de variabele aanroepen als een functie.

function greet() {
    name = 'Ben';
    return function () {
        console.log('Hi ' + name);
    }
}

greet(); // nothing happens, no errors

// the returned function from greet() gets saved in greetLetter
greetLetter = greet();

 // calling greetLetter calls the returned function from the greet() function
greetLetter(); // logs 'Hi Ben'

Geraadpleegd bronnen: Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript

