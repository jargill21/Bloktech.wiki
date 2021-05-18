### Context

**Hoe werkt Context?:**
Context wordt gebruikt om te verwijzen naar de waarde in een bepaald deel van uw code. Scope verwijst naar de zichtbaarheid van variabelen en context verwijst naar de waarde hiervan in hetzelfde scope. We kunnen de context ook wijzigen met behulp van functiemethoden. In de globale scope-context zit altijd het Window object.

// logs: Window {speechSynthesis: SpeechSynthesis, caches: CacheStorage, localStorage: Storage…}
console.log(this);

function logFunction() {
    console.log(this);
}
// logs: Window {speechSynthesis: SpeechSynthesis, caches: CacheStorage, localStorage: Storage…}
// because logFunction() is not a property of an object
logFunction(); 


### **Execution context**

Bij Execution Context refereren we naar de scope en niet naar de context. Omdat JavaScript single-threaded is kan het maar 1 taak uitvoeren tegelijk. De andere taken en requests komen in de 'wachtrij' = Execution Context. Wanneer de Javascript wordt gedraaid is de context scope bij default globaal.

### **Explicit binding**
Er zijn een paar methodes die het gedrag van this kunnen aanpassen.
* **Call**
* **Bind**
* **Apply**


### **Call:** 
Je wilt een functie aanroepen en een specifiek object meegeven aan this

var sayName = () ={
	console.log('My name is ' + this.name);
});

var stacey = {
name: 'Stacey',
age: 34
};

Het object (in dit geval Stacey) willen we de sayName laten aanroepen. Dan kunnen we Stacey als argument gaan meegeven en vervolgens hierdoor de method weer aanroepen:

sayName.call(stacey)
// returns 'My name is Stacey'

### **Apply:** 
Het kunnen doorgeven van array met arguments.

var sayName = function (lang1, lang2, lang3) {
	console.log('I know ' + lang1 + ','+ lang2 + ' and '+ lang3'.');
};

var languages = ['Javascript', 'Ruby', 'Python']

sayName.apply(languages)

De function pakt de array als een argument en geeft vervolgens het volgende terug: I know Javascript, Ruby and Python' teruggeeft. Zoals de code snippet duidelijk maakt.

### **Bind:** 
Het teruggeven van een nieuwe functie die je vervolgens later weer kan aanroepen.

function myFunc(){
	this;
{
var object = {name:'My Obj'};
var bound = myFunc.bind(object);
bound();

In dit voorbeeld wordt het object naar myFunc gebonden, en hierdoor zal _**this**_ gelijk worden aan het meegegeven argument.

**Geraadpleegde bronnen:**

Cunningham, L. (2020, 12 november). Understanding Context in JS - The Startup. Medium. https://medium.com/swlh/understanding-context-in-js-eceb5ef1fa75
Ahmed, H. (2019, 8 juli). Understanding Scope in JavaScript. Scotch. https://scotch.io/tutorials/understanding-scope-in-javascript