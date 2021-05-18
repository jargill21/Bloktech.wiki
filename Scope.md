### Scope

**Wat is Scope?:**
Scope is de toegankelijkheid van variabelen, functies en objecten in een bepaald deel van uw code tijdens runtime. Met andere woorden, Scope bepaalt de zichtbaarheid van variabelen en andere bronnen in delen van uw code.

In de JavaScript kennen wij twee soorten Scope:
* **Global Scope**
* **Local Scope**

### **Global Scope**
Wanneer je JavaScript in een document begint te schrijven, bevindt zich al een Globale Scope. Er is slechts één Globaal Scope in een JavaScript-document. Een variabele bevindt zich in het globale scope als deze buiten een functie is gedefinieerd.


var name = 'Ben';

var name = 'Ben';

console.log(name); // logs 'Ben'

function logName() {
    console.log(name); // 'name' is accessible here and everywhere else
}

logName(); // logs 'Ben'


### **local Scope**
Variabelen die binnen een functie zijn gedefinieerd, bevinden zich in het lokale scope. En zij hebben een ander scope voor elke aanroep van die functie. Dit betekent dat variabelen met dezelfde naam in verschillende functies kunnen worden gebruikt. Dit komt doordat die variabelen zijn gebonden aan hun respectieve functies, elk met een ander scope, en niet toegankelijk zijn in andere functies.

// Global Scope
function someFunction() {
    // Local Scope #1
    function someOtherFunction() {
        // Local Scope #2
    }
}

// Global Scope
function anotherFunction() {
    // Local Scope #3
}
// Global Scope

### **Block statements**

**Wat zijn block statements?:**
Blok statements zoals _**if**_ en _**switch**_ conditions of _**for**_ en _**while**_ loops maken, in tegenstelling tot functies, maak je geen nieuwe scope aan. Variabelen die binnen een blok scope zijn gedefinieerd, blijven binnen het scope waarin ze zich al bevinden.

if (true) {
    // this 'if' conditional block doesn't create a new scope
    var name = 'Ben'; // name is still in the global scope
}

console.log(name); // logs 'Ben'

Geraadpleegd op 18 Mei 2021:  Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch.https://scotch.io/tutorials/understanding-scope-in-javascript#toc-what-is-scope-
