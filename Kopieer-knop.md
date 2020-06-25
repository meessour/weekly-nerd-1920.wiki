### Introductie
In dit artikel doe ik onderzoek over het programmatisch zetten van tekst op de klembord van de gebruiker. Normaal zou de gebruiker op handmatige wijze tekst moeten kopiëren via het contextmenu of door CRTL+C te gebruiken. Door dit programmatisch te doen kan je er voor zorgen dat tekst gekopieerd wordt zodra de gebruiker om (bijvoorbeeld) een knop drukt, of een bepaalde actie heeft uitgevoerd. 

In mijn onderzoek hou ik rekening met de volgende punten:
* Het moet op zo veel mogelijk browsers werken.
* Als mogelijk is moet het proces van tekst kopiëren zonder onderbrekingen kunnen plaats vinden (bijv. geen autorisatie melding).
* Het moet zo min mogelijk resources gebruiken.
* De code moet begrijpelijk en te overzien zijn.

### Main events
#### Eerste keuze (Async Clipboard API)

Voordelen:
*	Tekst kan gekopieerd worden direct van een variabele waarde.
*	Werkt asynchroon in JavaScript, dus het hindert niet andere processen.
*	Sinds Chrome 66 kunnen pagina's in actieve tabbladen zonder toestemming te geven, kopiëren naar het klembord van de gebruiker.

Nadelen:
*	Heeft hele slechte browser support (zie afbeelding hieronder). Maar Meer dan 28% van de gebruikers kan dit niet gebruiken
*	Kan alleen gebruikt worden als de pagina wordt aangeboden via HTTPS. 

Werkt volgens caniuse.com. Dezelfde data is te zien op de developer.mozilla.org/

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/first-choice.png)

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/first-choice-mozilla.png)

Om te dubbel checkte of dit werkte heb ik het getest op Safari - Desktop, IE11 en iOS 13.3 – Safari. Uit deze tests bleek dit niet te werken op IE11 en Safari – Desktop. Wel werkte deze functionaliteit op Safari iOS 13.3 (iPhone 8) en Safari iOS 13.4 (iPad). Bewijzen:

Safari iOS 13.4 (iPad):

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/apple-proof-1.jpg)

Safari iOS 13.3 (iPhone 8):

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/apple-proof-2.jpg)

Safari - Desktop:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/apple-proof-3.jpg)

Dit zou betekenen dat het percentage tussen de 9.3% - 12.9% hoger komen te liggen. Het percentage zou dus liggen tussen de 81.1% en 84.7%.

#### Tweede keuze (Document API + DataTransfer API)

Voordelen: 
*	Tekst kan gekopieerd worden direct van een variabele waarde.
*	Sinds Chrome 66 kunnen pagina's in actieve tabbladen zonder toestemming te geven, kopiëren naar het klembord van de gebruiker.
*	Werkt op grotendeels van de browsers

Nadelen:
*	De code nodig om dit uit te voeren werkt synchroon. Dit betekent dat het de JavaScript op de pagina stopt tot de taak voltooid is.

Hieronder meer uitleg over deze aanpak en hoe het gebruikt wordt.

#### Benodigde API's

Er kan ook gebruik gemaakt worden van de Document API, door middel van een event listener:
Via Document API: execCommand kan er een kopieer evenement uitgevoerd worden (Dit kan gebruikt bij het klikken van een knop):

```javascript
document.execCommand('copy');
```

document.execCommand('copy');
Dit copy event kan ook aangeroepen worden door CRLT+C te klikken of vanuit het context menu. Hierdoor hoeft de gebruiker alleen een toetsenbord te gebruiken en/of alleen de muis. Dit zorgt er voor dat de site beter usable is.
Daarnaast wordt er gebruik gemaakt van Document API: copy event met daarin de DataTransfer API: setData:

```javascript
document.addEventListener('copy', (event) => {
    event.clipboardData.setData('text/plain', 'Desired Value');
    event.preventDefault(); // default  behavior is to copy any selected text});
});
```

Hier nog even alle API’s op een rijtje:  
*	Document API: execCommand 
*	Document API: copy event
*	DataTransfer API: setData

Hieronder ga ik verder in op deze API’s

#### Wat wordt waar ondersteund

Gelukkig wordt de execCommand bijna overall support en kan gebruikt worden door meer dan 95% van de gebruikers.

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/research-1.png)

De copy event wordt helaas door minder browsers ondersteund. Wel ligt het percentage hoger dan bij de Clipboard API (71%). Daarnaast werkt de copy event op meer browsers, zoals: Safari (vergeleken met Clipboard API). Als het niet aan de DataTransfer API lag, was dit de betere alternatief geweest. Hieronder een overzicht van de DataTransfer API.

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/research-2.png)

De setData command van de DataTransfer API wordt door veel browsers onderstuend, maar is toch maar te gebruiken bij de helft van de gebruikers.

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/research-3.png)

Dit komt omdat veel van de gebruikers oudere versies van chrome en Firefox gebruiken, waar samen maarliefst een kwart van de gebruikers gebruik van maken.

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/research-4.png)

#### Verificatie

Ik vond het een beetje gek dus checkte ik dubbel op de developer.mozilla.org/ website, en daar bleek het op alle versies van chrome en Firefox te werken. 

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-1.png)

Dus ik ging dat uit testen. Ik gebruik hiervoor een website genaamd browserstack.com om op oudere browsers te testen. In deze test gebruikte ik chrome versie 50. Ik ging naar een Stackoverflow post waar een code snippet aanwezig was met de DataTransfer API (https://stackoverflow.com/a/36380702/11119707). In de snippet kun je op een knop klikken en vervolgens wordt de tijd gekopieerd naar je klembord. Bij de snippet is er een veld waar je je inhoud handmatig kan plakken. Na dat ik plakte zag ik de huidige tijd in het tekstvak. 

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-2.png)

Dit betekent dat deze functionaliteit werkt op minimaal versie 50 van chrome. Volgens https://caniuse.com/usage-table wordt chrome het meest gebruikt bij gebruikers vanaf versie 63. Als het op versie 50 van chrome werkt, dan werkt het bij grotendeels van de chrome gebruikers. Volgens https://caniuse.com/usage-table gebruiken de meeste gebruikers van Firefox minimaal versie 72. Na dezelfde test te hebben uitgevoerd bleek het in deze versie ook te werken (zie afbeelding hieronder).

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verfication-3.png)

Aangezien caniuse.com niet complete/foute data had probeerde ik deze code snippet uit te voeren op iOS Safari. Volgens caniuse.com en developers.mozilla was het onbekend of Document API: copy event werkte op iOS safari.

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-4.png)

DataTransfer API: setData zou niet eens werken op iOS-safari volgens dezelfde sites (zie afbeelding hieronder).

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-5.png)

Ik heb het op een iPhone 8 met iOS 13.3 getest en op een iPad met iOS 13.4, beide op safari, en het blijkt dus wel te werken! 

iPhone:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-6.jpg)

iPad:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-7.jpg)

Ik moest wel een paar keer klikken op de knop om het te laten werken, maar deed het uiteindelijk wel. Wel werkte het 100% van de tijd nadat ik vanuit het context menu op “Copy” klikte en via de drie-finger-pinch-gesture (nieuw sinds de nieuwste versie van iOS waarmee je tekst kan kopiëren). Direct nadat ik op “Copy” klikte, veranderde mijn klembord naar de huidige tijd (wat het voorbeeld van de code snippet gebruikt).

iOS menu:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-8.jpg)

#### Verwerking bevindingen

De code snippet die ik gebruikt heb voor het testen (https://stackoverflow.com/a/36380702/11119707) heb ik uitgevoerd op Firefox versie 72 en iOS 13.3 op safari. Op allebei deze browsers/toestellen werkte deze code snippet:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verwerk-1.png)

Dat betekent dat de volgende features ook allemaal werken op deze platformen, aangezien deze allemaal voorkwamen in de code snippet:
*	Document API: execCommand 
*	Document API: copy event
*	DataTransfer API: setData

##### Document API: copy event 

Wat betekent dat voor Document API: copy event? Dit waren de resultaten volgens caniuse.com en developers.mozilla:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-4.png)

Het percentage van de hoeveel gebruikers die dit kunnen gebruiken was 73.5%. Aangezien het werkt op Firefox 72 zou het betekenen dat dit percentage met 3.5% zou stijgen. Als het op alle versies van Firefox zou werken zou dit percentage stijgen met 4.4%. Door de support op iOS-safari 13.3 stijgt deze warde met 9.3%. Als het zou werken met oudere versies van iOS, zou deze waarde zelfs s tijgen met 12.9% (bron: https://caniuse.com/usage-table). Hier nog even alles op een rijtje:

| Platform | Percentage |
| --- | --- |
| Firefox  | 3.5% - 4.4% |
| iOS -Safari | 9.3% - 12.9% | 
|  |   | 
| Totaal: | 12.8% - 17.3% | 

Door deze bevindingen ligt het percentage nu minimaal 12.8% - 17.3% hoger. Het nieuwe percentage zou dus tussen de 86.3% en 90.8%. Dat is een stuk hoger dan 73.5%. 

#### DataTransfer API: setData

Wat betekent dat voor DataTransfer API: setData? Dit waren de resultaten volgens caniuse.com:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/verification-5.png)

Het percentage van de hoeveel gebruikers die dit kunnen gebruiken was 51.4%, erg laag dus. Aangezien het werkt op Firefox 72 zou het betekenen dat dit percentage met 3.5% zou stijgen. Als het op alle versies van Firefox zou werken zou dit percentage stijgen met 4.4%. Door de support op iOS-safari 13.3 stijgt deze warde met 9.3%. Als het zou werken met oudere versies van iOS, zou deze waarde zelfs s tijgen met 12.9%. Ook werkte dit in versie 50 van chrome, dit bekent dat het percentage met maar liefst 19.5% tot 20.2% zou stijgen. (bron: https://caniuse.com/usage-table). Hier nog even alles op een rijtje:

| Platform | Percentage |
| --- | --- |
| Firefox  | 3.5% - 4.4% |
| iOS -Safari | 9.3% - 12.9% | 
| Chrome | 19.5% - 20.2% | 
|  |   | 
| Totaal: | 32.3% - 37.5% | 

Door deze bevindingen ligt het percentage nu minimaal 32.3% - 37.5% hoger. Het nieuwe percentage zou dus tussen de 83.7% en 88.9%. Dat is een stuk hoger dan 51.4%.

Aangezien de percentages van DataTransfer API: setData (83.7% en 88.9%) lager liggen dan die van Document API: copy (86.3% en 90.8%.), gebruiken we die percentages. 

Dus de Document API + DataTransfer API aanpak heeft een bereik tussen de 83.7% en 88.9%. Het heeft support voor alle browsers naast IE en Safari – Desktop.

#### Best keuze

Door de voorafgaande hoofdstukken kunnen we een conclusie trekken over de aanpakken: Document API + DataTransfer API en Async Clipboard API. Hier nog even een klein overzicht van de resultaten:

| Aanpak: | Document API + DataTransfer API | Async Clipboard API |
| --- | --- | --- |
| Bereikbaarheid (in %) | 83.7% en 88.9%. | 81.1% en 84.7%. |
| Werkt niet op: | IE  | Safari + IE |

Uit het onderzoek blijkt dat de Document API + DataTransfer API aanpak een groter bereik heeft en werkt op Safari. Dus op het eerste gezicht lijkt die aanpak beter te zijn. Toch werkt de Async Clipboard API aanpak asynchroon. Dit houdt in dat andere JavaScript code niet gehinderd/gepauzeerd wordt zodra dit uitgevoerd wordt. Dit is wel het geval bij de Document API + DataTransfer API aanpak. Daarom ben ik tot de conclusie gekomen om de Async Clipboard API aanpak als eerste te gebruiken en de Document API + DataTransfer API aanpak te gebruiken als fallback hierop.

### Fall back

document.execCommand('copy'). (Covarage: 94%)

Voordelen: 
*	Wordt door veel browsers ondersteund. Maarliefst 94% globaal van de gebruikers zou dit kunnen gebruiken
*	Goed om als fallback te gebruiken

Nadelen:
*	De code nodig om dit uit te voeren werkt synchroon. Dit betekent dat het de JavaScript op de pagina stopt tot de taak voltooid is.
*	De tekst moet gelezen worden vanuit de DOM en vervolgens op het klembord gezet worden. Er moet in dit geval een input aanwezig zijn, daarop gefocust worden en vervolgens de copy event uitvoeren. 
*	Kan een prompt geven (Alleen IE doet dit, zie bron) die vraagt voor toestemming aan de gebruiker (zie afbeelding)

Caniuse.com resultaten:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/fallback-caniuse.png)

Internet Explorer pop-up:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/popup-apple.png)

### Hoe werkt het?

#### Hoe maak ik de knop zichtbaar?
Knop verberg ik origineel met `style="visibility:hidden`:

```html
<a id="copyButton" class="question-navigate-button" style="visibility:hidden">
                        <p>Copy Pin</p>
                    </a>
```

Als JavaScript aanwezig is haal ik de inline visibility property weg. Dit is het eerste wat uitgevoerd wordt vanwege de `init()`. De knop is werkt alleen als JavaScript aanwezig is, dus op deze manier is hij ook alleen zichtbaar als JS werkt.

```javascript
init();

function init() {
    document.getElementById("copyButton").style.visibility = "";
}
```
Opacity was een alternatieve optie die beter zou zijn voor performance (bron: https://www.sitepoint.com/hide-elements-in-css/). Alleen de knop is nog wel klikbaar als `opacity: 0` is. Een andere optie was om `dispaly:hidden` te doen, alleen browser support was daar niet zo goed voor. Uiteindelijk heb ik `visibility:hidden` gekozen omdat het een excellente browser support heeft en redelijke goede performance score.

#### Hoe wordt tekst gekopieerd?

in de `init()` zet ik de text variabele van de pin. De pin is het laatste deel van de URL, vandaar deze one-liner:
```javascript
try {
        text = window.location.pathname.split("/").pop();

        document.getElementById("copyButton").style.visibility = "";
    } catch (e) {
        console.log("cannot set text to copy");
    }
```
Als dit niet werkt wordt het opgevangen in een catch en blijft de button onzichtbaar.

Als de gebruiker op de kopieer text knop klikt, wordt deze event aangeroepen:

```javascript
document.getElementById("copyButton").onclick = function () {
    copyTextToClipboard();
};
```

Vervolgens wordt deze functie aangeroepen:

```javascript
function copyTextToClipboard() {
    if (navigator.clipboard) {
        copyTextToClipboardStandard();
    } else {
        if (typeof ClipboardEvent !== "function") {
            setCopyInputField();
        }

        try {
            var successful = document.execCommand('copy');
            var msg = successful ? 'successful' : 'unsuccessful';
            console.log('(3) Copying text command was ' + msg);
        } catch (err) {
            console.log('(3) Oops, unable to copy');
        }

        if (typeof ClipboardEvent !== "function") {
            removeCopyInputField();
        }
    }
}
```

Eerst check ik of Async Clipboard API werkt door `if (navigator.clipboard)`. Als dat het geval is roep ik deze functie aan:

```javascript
function copyTextToClipboardStandard() {
    navigator.clipboard.writeText(text).then(function () {
        console.log('(1) Async: Copying to clipboard was successful!');
    }, function (err) {
        console.error('(1) Async: Could not copy text: ', err);
    });
}
```

`navigator.clipboard.writeText(text).` vervangt de klembord waarde van de gebruiker. Als dit niet mogelijk is wordt deze code uitgevoerd:
```javascript
        if (typeof ClipboardEvent !== "function") {
            setCopyInputField();
        }

        try {
            var successful = document.execCommand('copy');
            var msg = successful ? 'successful' : 'unsuccessful';
            console.log('(3) Copying text command was ' + msg);
        } catch (err) {
            console.log('(3) Oops, unable to copy');
        }

        if (typeof ClipboardEvent !== "function") {
            removeCopyInputField();
        }
```

Met `typeof ClipboardEvent !== "function"` check ik of het nodig is om de laatste fallback te gebruiken, hier kom ik later op terug.

Met `var successful = document.execCommand('copy');` voer ik een commando uit genaamd "copy". Dit zorgt er voor dat `document.addEventListener('copy'), ` aangeroepen wordt. Dit wordt dan uitgevoerd.

```javascript
document.addEventListener('copy', function (e) {
    if (navigator.clipboard) {
        copyTextToClipboardStandard(text);
    } else if (typeof ClipboardEvent === "function") {
        try {
            e.clipboardData.setData('text/plain', 'Current time is ');
            
            e.preventDefault();  // default behaviour is to copy any selected text

            console.log('(2) copied!');
        } catch (err) {
            console.log('(2) Oops, unable to copy');
        }
    }
});
```

Eerst check ik of Async Clipboard API uitgevoerd kan worden door middel van:`if (navigator.clipboard)`. Deze event kan namelijk ook aangeroepen worden door CRTL+C te gebruiken of via het rechtermuisknop menu te kopiëren. Als dit niet ondersteund wordt check ik of ClipboardEvent ondersteund wordt: `(typeof ClipboardEvent === "function")`. Ik check hier of ClipboardEvent wordt gezien als een `function` of als `undefined`. Als dit aanwezig is wordt de volgende code uitgevoerd:

```javascript
e.clipboardData.setData('text/plain', text);
            
e.preventDefault();  // default behavior is to copy any selected text
```

`e.clipboardData.setData` "hijacked" het kopieer event en vervangt het met zijn eigen waarde. Om er voor te zorgen dat de tekst die de gebruiker geselecteerd heeft niet gekopieerd wordt, gebruik ik: `e.preventDefault();`. 

Als `ClipboardEvent` undefined is dan wordt de laatste fallback gebruikt. De laatste fallback werkt op een unieke manier en kan gezien worden als een "hack". Als blijkt dat de laatste fallback nodig is om te gebruiken wordt `setCopyInputField();` aangeroepen:

```javascript
if (typeof ClipboardEvent !== "function") {
    setCopyInputField();
}
```

Hier is de code (bron: https://stackoverflow.com/questions/400212/how-do-i-copy-to-the-clipboard-in-javascript/30810322#30810322):

```javascript
function setCopyInputField() {
    textArea = document.createElement("textarea");

    // *** This styling is an extra step which is likely not required. ***
    //
    // Why is it here? To ensure:
    // 1. the element is able to have focus and selection.
    // 2. if element was to flash render it has minimal visual impact.
    // 3. less flakiness with selection and copying which **might** occur if
    //    the textarea element is not visible.
    //
    // The likelihood is the element won't even render, not even a
    // flash, so some of these are just precautions. However in
    // Internet Explorer the element is visible whilst the popup
    // box asking the user for permission for the web page to
    // copy to the clipboard.
    //

    // Place in top-left corner of screen regardless of scroll position.
    textArea.style.position = 'fixed';
    textArea.style.top = 0;
    textArea.style.left = 0;

    // Ensure it has a small width and height. Setting to 1px / 1em
    // doesn't work as this gives a negative w/h on some browsers.
    textArea.style.width = '2em';
    textArea.style.height = '2em';

    // We don't need padding, reducing the size if it does flash render.
    textArea.style.padding = 0;

    // Clean up any borders.
    textArea.style.border = 'none';
    textArea.style.outline = 'none';
    textArea.style.boxShadow = 'none';

    // Avoid flash of white box if rendered for any reason.
    textArea.style.background = 'transparent';

    textArea.value = text;

    document.body.appendChild(textArea);
    textArea.focus();
    textArea.select();
}
```

Kort samengevat, wat hier gebeurd is het volgende. Ik creëer een tekstveld en verstop deze zodat de gebruiker hem niet ziet. Vervolgens zet ik de pin-code waarde in het tekstveld en laat de gebruikers focus op deze tekstveld zetten. Vervolgens wordt de kopieer command uitgevoerd om de geselecteerde tekstveld inhoud te kopiëren:

```javascript
        try {
            var successful = document.execCommand('copy');
            var msg = successful ? 'successful' : 'unsuccessful';
            console.log('(3) Copying text command was ' + msg);
        } catch (err) {
            console.log('(3) Oops, unable to copy');
        }
```

Tot slot wordt `removeCopyInputField();` aangeroepen om de tekstveld te laten verdwijnen met `document.body.removeChild(textArea);`:

```javascript
if (typeof ClipboardEvent !== "function") {
    removeCopyInputField();
}
```

```javascript
function removeCopyInputField() {
    document.body.removeChild(textArea);
}
```

Er is nu geen spoor meer van het tekstveld te bekennen. Dit allemaal wordt in een hele korte periode uitgevoerd, dus de gebruiker ziet het tekstveld nooit.

Op IE wordt er soms een pop-up getoond om toestemming te vragen aan de gebruiker. Als dit gebeurd kan je het tekstveld wel zien, zoals in deze afbeelding:

![Image](https://github.com/meessour/weekly-nerd-1920/blob/master/docs/images/copy-button-article/popup-apple.png)
