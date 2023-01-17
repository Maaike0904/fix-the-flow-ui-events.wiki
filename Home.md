## Analyseren
Het doel van de opdracht was om een oefening te doen in UI-events waarin je experimenteert met muis, keyboard, touch én apparaat interactie en de afhandeling daarvan door middel van Javascript.

## Ontwerpen
![WhatsApp Image 2022-12-21 at 16 46 07](https://user-images.githubusercontent.com/112861144/208946097-19a2e4a3-39e7-40c9-aab2-707911f03458.jpeg)
<br>1- Als je op de button klikt komt er een andere kleur, en als je los laat gaat hij weer terug naar normaal.
<br>2- Bij klik gaat de button omlaag en daarna gelijk weer omhoog.
<br>3- Button draait een rondje linksom op zijn plek.
![WhatsApp Image 2022-12-21 at 16 46 06 (2)](https://user-images.githubusercontent.com/112861144/208946125-d27ca444-238f-4522-8f2d-15d63036d75b.jpeg)
<br>4- Button schud op zijn plek.
<br>5- Regenboogkleur komt van links naar rechts in de button.
<br>6- Bij het intoetsen van een button wordt de button groter, en bij loslaten weer normaal.
![WhatsApp Image 2022-12-21 at 16 46 06 (1)](https://user-images.githubusercontent.com/112861144/208946157-11b79645-4672-404f-a046-3e5190972ccc.jpeg)
<br>7- Knop gaat van links naar rechts en weer terug op de plek.
<br>8- Button wordt rond als je erop klikt en daarna weer ovaal.
<br>9- Bij klikken wordt de button achter elkaar onzichtbaar en zichtbaar, waardoor je een knipperend effect hebt.
![WhatsApp Image 2022-12-21 at 16 46 06](https://user-images.githubusercontent.com/112861144/208946173-7297ae5c-ec42-49a3-bb15-81e383427974.jpeg)
<br>10- Bij klikken worden de outlines en binnenkant met elkaar verwisseld, en gaat daarna weer automatisch terug naar normaal.

## Bouwen

De basisstructuur van de buttons:
Elke button bestaat uit een 

Elk button bevat een animation-name en een animation-duration. Met animation-name, geef je de animation een naam en met een animation-duration geef je aan hoe lang het animation moet duren.

Om de animation te kunnen maken (laten werken) moet je een @keyframe gebruiken. Elk button bevat dus een @keyframe. Het verschild per button welke waarde (elementen) erin de @keyframes moet. Bekijk de code, om achter te komen welke waarde elk button heeft bij de @keyframes.

Ik heb JavaScript gebruikt om de buttons klikbaar te maken. Ik heb eerst een button opgeroepen (html document) dat doe je met een .querySelector (Let). Daarna een addEventListener aangemaakt, daar geef je aan wat het moet doen, dus klikken. Op het laatst voeg je een functie toe (classList.) daar geef je precies aan hoe het moet gebeuren.

**Codes button 1 - Frontend ** `color-show`
<br>Korte uitleg:
Het element krijgt een andere kleur in de animatie op 0%. Deze animatie heeft een duration van 3 seconden.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L83-L100
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L11-L17

**Codes button 2 - Design ** `down`
<br>Korte uitleg:
Op 6 verschillende percentages krijgt de button een andere transform scale en translate Y.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L102-L136
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L19-L27

**Codes button 3 - &** `turn`
<br>Korte uitleg:
De button krijgt op een keyframe van 0% een transform rotate van 360 graden. De animatie duurt een halve seconde en gaat 1 keer rond.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L138-L156
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L29-L37

**Codes button 4 - Development** `shake`
<br>Korte uitleg:
Op 5 verschillende momenten krijgt de button een andere waarde van de transform rotate. Dit gaat van 0,0,20,-20 weer terug naar 0.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L158-L188
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L39-L47

**Codes button 5 - Sprint 5** `rainbow`
<br>Korte uitleg:
De button krijgt op 6 momenten een andere background kleur. 0% = red, 20% = orange, 40% = yellow, 60% = green, 80% = blue en 100% = purple.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L190-L223
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L49-L57

**Codes button 6 - Fix** `larger`
<br> Korte uitleg:
Op 0% krijgt de button een transform scale van 1, op 50% een scale van 1.5 en op 100% weer een scale van 1 (zoals die ook begon).

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L225-L249
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L59-L67

**Codes button 7 - The** `wiggle`
<br>Korte uitleg:
De button krijgt 6 verschillende transform scales en translateX'. Deze animatie duurt in totaal 1 seconde en voert zich 1 keer uit.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L251-L284
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L69-L77

**Codes button 8 - Flow** `rond`
<br>Korte uitleg:
De knop heeft op 0% en 100% dezelfde waardes. De button heeft een border radius van 2em en een font-size van 2em. Op de 50% wordt de font-size 1em en krijgt de button een breedte en hoogte van 3.5em.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L286-L317
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L79-L87

**Codes button 9 - User** `blink`
<br>Korte uitleg:
Op 0% en 100% krijgt de button een opacity van 100%, en op 50% een opacity van 0%. De animation duration is 0.2 seconden en speelt zich 6 keer achter elkaar af. Hierdoor krijg je snel een knipperend effect.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L319-L343
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L89-L97

**Codes button 10 - Interface** `change`
<br>Korte uitleg:
De button krijgt op 0% en 100% dezelfde achtergrondkleur, tekstkleur en randkleur. Hierbij zijn de randkleur en tekstkleur hetzelfde. Op de 50% worden de tekstkleur+randkleur de kleur van de achtergrond omgedraaid met elkaar.

> CSS: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/style/style.css#L345-L377
<br> Javascript: https://github.com/Maaike0904/fix-the-flow-ui-events/blob/main/assets/script/main.js#L99-L107

## Integreren
Ik heb leertaak geforkt en via GitHub-desktop de code gekloond naar mijn VS-code. Daarna ben ik verder gaan bouwen met de voorbeeldcode die we hebben gekregen om in te werken.

## Testen
Ik heb de live server meerdere keren gebruikt als ik iets had aangepast om te controleren of alles goed gaat. Dit is een standaard extensie die ik gebruik om te kijken of alles goed werkt. Ik gebruik Google Chrome om het online te bekijken.