### **Wat is Git version control?:**

Git-versiebeheer is een systeem dat wijzigingen in een bestand of een reeks bestanden in de loop van de tijd vastlegt, zodat u specifieke versies later kunt oproepen. Veel mensen versiebeheer is het kopiëren van een bestand naar een nieuwe map, die zeer waarschijnlijk zal vergeten of overschreven. Met Git is dat probleem opgelost, en Github is eigenlijk gewoon een sociaal platform dat rond Git is gebouwd.

### **Wat is Git? en wat is de history van Git?**

Met versiebeheer worden de wijzigingen in een bestand in de loop van de tijd vastgelegd, zodat u elke specifieke versie later kunt oproepen. Bijvoorbeeld: een webdesigner die elke versie van een afbeelding bewaart. Met Git kun je ook een vorige staat zien, twee staten vergelijken en zien wie een probleem heeft geïntroduceerd. Of als er bijvoorbeeld veranderingen zijn geweest, kun je zien wie dat heeft gedaan.

Git werd ontwikkeld toen de Linux-kernel en Bitkeeper het begaven. Het Linux-team ontwikkelde hun eigen tool op basis van de lessen die ze hadden geleerd. De tool had de volgende doelen nodig:

* Speed
* Simple design
* Strong support for non-lineair development
* Fully distributed
* Able to handle large projects

* **Local Version Control Systems**

Met lokaal versiebeheer kopieer je een bestand naar een andere directory. (invoering). Wat erg foutgevoelig is: de directory vergeten of naar het verkeerde bestand schrijven. Voor dit probleem zijn lokale versiecontroles ontwikkeld, met slechts een eenvoudige kleine database om wijzigingen bij te houden. Maar toch ... zeer foutgevoelig.

### **Centralized Version Control Systems**

**Wat doet Centralized Version Control Systems?:**
Deze systemen hebben een enkele server die alle bestanden met versiebeheer bevat en een aantal clients die bestanden vanaf die centrale plaats uitchecken. Dit is de standaard en wordt gebruikt voor samenwerking.

### **Distributed Version Control Systems**

**Wat doet Distibuted Version Control Systems?:**
Wanneer de gecentraliseerde VCS uitvalt, kunnen clients hun repositories naar de server kopiëren om deze te herstellen. Clients spiegelen de repository volledig, zelfs inclusief de volledige geschiedenis.

### **Hoe werkt Git?**
Met Git zijn data net als snapshots. Elke keer dat je een wijziging vastlegt, maakt Git een 'momentopname' van je wijziging en slaat die op. De meeste bewerkingen in Git hebben alleen lokale bestanden en bronnen nodig om te werken. De volledige geschiedenis staat daar op uw lokale schijf. Git leest het rechtstreeks uit je lokale database in plaats van de geschiedenis van de server. Offline werkt ook in dit geval, je kunt het uploaden zodra je weer online bent met Git.

Git slaat alles op in zijn database, niet op bestandsnaam maar op de hash-waarde van zijn inhoud. Het is dus erg moeilijk om iets op Git kwijt te raken of het niet terug te kunnen vinden.

Git heeft drie hoofdstatussen waarin uw bestanden zich kunnen bevinden.

* **Gewijzigd:** je hebt het bestand gewijzigd maar hebt (nog) niet gecommiteerd in je database. 
* **Staged:** je hebt een gewijzigd bestand in zijn huidige versie gemarkeerd om naar je volgende commit-snapshot te gaan. 
* **Committed:** de gegevens worden veilig opgeslagen in uw lokale database.

Geraadpleegd: https://git-scm.com/book/en/v2