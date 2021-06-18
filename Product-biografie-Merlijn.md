# Product Biografie Individueel

## Week 1

In de eerste week wisten we niet meteen wat we nou moesten doen, de opdracht beschrijving was vaag. In die opdracht omschrijving stond een instagram chatbot.
We besloten eerst onderzoek te doen naar chatbots en services die dat mogelijk maken. Sergio, Inju en ik hebben daar afzonderlijk onderzoek naar gedaan en we kwamen tot de conclusie dat een instagram bot eigenlijk niet kon. 
We hebben veel gegoogled en gekeken wat er al bestaat op het gebied van chatbots. Zelf kwam ik op Tensor Flow en Dialogflow. Tensor flow is echt een learning algorithme. Hier een stukje dat ik al eerder schreef over dialog flow. [Hier](https://github.com/HappyPantss/TWY/wiki/Onderzoek-Chatbots) nog een linkje naar een andere wiki pagina's waar ik links verzameld had die ons kon helpen om een chatbot te maken. 

**Dialogflow**
Dialogflow is een service van Google om een chatbot te maken die een bepaald doel van een klant kan vervullen. Dit doe je door vooraf aan te geven welke parameters of data van de gebruiker nodig zijn om het doel te vervullen. Die data kunnen weer worden opgeslagen in een database. De vragen om die parameters te krijgen kun je zelf opstellen. Dat is wel handig maar omdat het eigenlijk niet een chatbot service is die bedoelt is om gesprekken met te voeren is het voor onze doeleinde toch niet heel handig om te gebruiken denk ik.

Vasilis stelde voor om in contact te brengen met Yuri, een docent die zich veel bezig houd met artificial intelligence en met chatbots. Hij zou ons kunnen helpen met het maken van een chatbot voor TWY, de digitale artiest van thunderboom records.
Na wat onderzoek te hebben gedaan zijn we zelf aan de slag gegaan met het maken van schetsen en schermen in Figma. Hier onder zijn mijn eerste ideeën te zien. Ik had de stijl van de website van Thunderboom records genomen om de schetsen op te baseren. 

![concept 1](https://i.imgur.com/PPjkVPX.png)
![concept 2](https://i.imgur.com/OxqEFd4.png)
![concept 3](https://i.imgur.com/aKcWlYT.png)

<img src="https://i.imgur.com/a6GIcFZ.png" width="400"> 
<img src="https://i.imgur.com/o8qAlWj.png" width="400"> 

Zoals te zien is op de mobiele concepten hadden ik en Sergio nog het idee om iets te doen met audio visualisatie. De eerste is een lijntje die dan beweegt als een equilizer en de andere is meer een circulaire equilizer die je soms ziet in youtube video's van royalty free muziek.

Toen ben ik later die week dit echt gaan maken in HTML, CSS en Javascript. Daarvoor moest ik ook wat onderzoek doen aangezien ik wilde proberen om de microfoon te gebruiken om het input veld van de chat te vullen waarna je het kon versturen. Sergio had daar als eens iets mee gedaan bij HCD en heb ik zijn code gebruikt als startpunt voor mijn conceptje.

```js
const inputField = document.querySelector("input");

var SpeechRecognition = window.SpeechRecognition || webkitSpeechRecognition;
var recorder = new SpeechRecognition();

recorder.onresult = (event) => {
    const resultIndex = event.resultIndex;
    const transcript = event.results[resultIndex][0].transcript
    inputField.value = transcript;
    console.log(transcript);
};
```

Deze code leest de stem van de gebruiker uit en injecteert die tekst in een input veld.

![concept 4](https://i.imgur.com/LxUoGJS.png)

Ook [hier](https://github.com/HappyPantss/TWY/tree/desktop-concept) de branch link van het desktop prototype.

Dit is hoe het kleine prototype uiteindelijk geworden is. Dit heb ik die vrijdag aan Joost laten zien en hij was er toen al erg blij mee. In dat gesprek kwam naar voren dat we de styling meer zelf mochten in vullen. Joost zei "Het mag een Cyberpunk style zijn, meer punky en over de top". 
". Hij vond het ook prima als de antwoorden hard coded bleven. Inju had wat onderzoek gedaan naar python en dat gebruiken om een chatbot te maken waar dat ging ook niet lukken

## Week 2

We wilden zelf later ook meer doen het echt maken van de chatbot want wat is een chatbot nou zonder een echt gesprek. Toen hadden we namelijk nog in ons hoofd dat dat wel echt belangrijk was kokal vond Joost het niet erg. 

Ik heb nog wat verder getweekt aan mijn prototype die ik de week er voor had gemaakt en ik deed nog wat onderzoek naar andere opties voor chatbots. Ook probeerde ik nog wat dingen uit met de cyberpunk aesthetic, alleen maar ook met Sergio. Ook besloten we een kleuren pallet te maken. Hieronder wat schetsen.

![cyberpunk test](https://i.imgur.com/x9JDaio.png)
![palette](https://i.imgur.com/UgImADW.png)

<img src="https://i.imgur.com/HHLbLqn.png" width="400"> 
<img src="https://i.imgur.com/jM52Upf.png" width="400"> 

Op die donderdag hadden we de Workshop met Youri Westplat. Die kwam daar met het geniale idee om de chatbot in te zetten om een liedje te maken voor je moeder. Of voor ieder dan die me waar wilden. Hij legde ons uit hoe Flow AI werkt. Een service die artificial intellegende gebruikt om context en tekst te kunnen begrijpen. [Hier](https://github.com/HappyPantss/TWY/wiki/Flow.ai) een link naar de wiki pagina waar ik nader in ga op Flow AI en hoe ons prototype toen werkte. We wilden om muziek te laten afspelen een API gebruiken om samples uit op te halen. 

Ik heb de donderdag en de vrijdag voor het gesprek met Joost & Max vooral aan gewerkt. Dat was onze tweede iteratie

In ons Flow AI prototype deden we dat met zelf gemaakte beats in een app genaamd [Beadz](https://heydon.github.io/beadz-drum-machine/), dat had Youri ons ook laten zien. Ook liet hij [computoser](http://computoser.com/) zien. Dus wij dachten dat het wel goed zou komen met het automatisch laten genereren van muziek.

Joos & Max vonden dat meteen ook al super vet om te zien. 

## Week 3

Op de maandag van de derde week gingen we nog verder met de uitwerking van het Flow AI prototype. Waar ook hier liepen weer tegen een muur aan. We konden Flow AI niet integreren met een omgeving die we zelf konden maken. Het was ook bijna niet mogelijk om de styling zelf te doen met CSS. Alles moest via de tool van Flow AI. Ook was het probleem dat ik en de anderen ook maar geen grip kregen op een API waaruit je samples kon halen. Die bestaan dus nog niet echt op dit moment.

We legden onze bevindingen voor aan Vasilis voor en we hakten toen maar de knoop door om zelf met HTML, CSS en Javascript de muziek bot moesten gaan bouwen. We besloten om zelf maar muziek API's te onderzoeken en toen heb ik drie libraries onderzocht. Dit was ook het omkeer punt en weer onderdeel van de derde iteratie, we moesten het nu zelf maken.

Die week heb ik verder besteed aan onderzoek naar libraries die ons konden helpen met muziek maken. Eerst was dat [Bap](https://github.com/adamrenklint/bap). Een kleine library waar je samples mee kon inladen en loops en melodies mee maken. Door iets wat onduidelijke docuementatie en het feit dat er niet veel te voorschijn kwam in google als je een error had zorgde er voor dat ik niet echt verder kwam. Eerst lukte het niet om de npm package of de script link aan de praat te krijgen. En daarna lukte het ook niet om het werkend te krijgen met de uitleg uit de documentatie. Het kwam er ook min of meer op neer dat de code verouderd was en niet meer lekker werkte. De library is tenslotte ook zes jaar oud. Ik kwam ook nog een [presentatie](https://youtu.be/_irRu7FA7Zs) op Youtube tegen van de maker van de library waarin hij uitlegd hoe het werkt. Maar ook dat lukte me niet. 

Toen kwam ik terecht top de library [Blip](https://jshanley.github.io/blip/). Deze deed eigenlijk bijna het zelfde als Bap alleen werkte het dit keer wel. Je kunt samples inladen en loops maken die je weer kunt combineren om een beat met meerdere instrumenten te maken. Het vette aan Blip is ook dat je op een overzichtelijke manier je eigen drum patterns kan maken.

En om de melodieën te maken wild ik [Tone.js](https://tonejs.github.io/). Daar had ik in de derde week nog niet genoeg tijd voor maar de beat was dus al mogelijk. 

Over de werking van Blip. en Tone.js heb ik een [artiekel](https://github.com/mbergevoet/weekly-nerd-2021/wiki/Web-Audio-API) geschreven voor de Weekly Nerd. De uitleg van hoe ik het gebruik in ons prototype is ook terug te lezen in de [design rationale](https://github.com/HappyPantss/TWY/wiki/Design-Rationale).

tijdens het onderzoek naar de libraries heb ik ook nog een hoop samples verzameld die we ook gebruikt hebben in het uiteindelijke laatste prototype.

Die vrijdag had ik blip dus aan de praat maar het was nog niet mogelijk om de melodie er over heen te spelen. Dat lieten we aan Joost en Max zien die al erg einthausiast waren dat het me was gelukt om muziek uit de browser te krijgen. Het was het plan voor de volgende week om alle losse dingen die Sergio, Inju en ik hadden gemaakt samen te voegen.

## Week 4

De losse prototypes hebben we toen samengevoegd aan het begint van de week. De interface en het ontwerp voornamelijk van Sergio en de speech recognition van Inju en dan nog de beat en de melodie van mij in Blip en Tone.js. Daarvoor gebruikten we de Live Share optie van Visual Studio code. Meestal hosten ik die en dat ging allemaal vrij voorspoedig. 

Toen alles samen was ging ik me ook meer focussen op Tone.js om te zorgen dat we ook melodieën konden afspelen. De code daarvan staat ook uitgelegd in de [design rationale](https://github.com/HappyPantss/TWY/wiki/Design-Rationale). Er ging veel tijd zitten in het uitzoeken van het dat allemaal werkt en ook deze documentatie was niet de meest duidelijke ooit. Er waren steeds code snippets van hoe je iets moest gebruiken maar nooit een globale uitleg van hoe  je dingen nou echt met elkaar moest verbinden. Ik moest daarom veel zelf uit proberen om het werkend te krijgen. Ik vond uiteindelijk wel een heel vet [artikel](https://www.devbridge.com/articles/tonejs-coding-music-production-guide/) met code er in die me erg heeft geholpen om Tone.js te snappen. 

Inju heeft me later ook nog geholpen om verschillend melodiën te maken die ik kon gebruiken voor Tone.js. Je kunt in Tone.js namelijk arrays met noten invoeren in een sequence die het afspeelt met een door jou ingesteld insturment. Hier onder zie je een voorbeeld van hoe zo'n noten array er dan uit ziet. Op basis van de beats per minute die je mee heeft aan de sequence word de snelheid van de melodie bepaald. Eena ndere vette feature is dat je door weer een array binnen dit array aan te maken zoals je hier onder dus kunt zien. Je kunt meerdere noten sneller laten af spelen wat voor een iets minder houterig effect zorgt als de melodie wordt af gespeeld.

```js
const melody = ["E3", ["D3", "E3", "F3", "E3"], "B4", ["B2", "A2"], "A3", "B3", "C3", "B2"]
```

Om tijd te besparen met het maken van specifieke stem commando's voor elk instrument kreeg ik het idee om de beats en de samples dan maar random te genereren. Dat was vrij simpel met een functie die ik vond die één random array kiest uit een groter array. Hier onder een snippet er van. En om te zorgen dat 

```js
const kickPatterns = [
    [0, 1, 0, 0, 0, 1, 0, 0],
    [0, 1, 0, 0, 1, 1, 0, 0],
    [1, 1, 0, 0, 1, 1, 0, 0],
    [0, 1, 0, 0, 0, 1, 1, 0]
]

let randomKick = kickPatterns[Math.floor(Math.random() * kickPatterns.length)]
```

En om de samples te randomizen bedacht ik een slimme manier. Elk sample heet kick1.wav of kick2.wav of snare4.wav of hihat7.wav. Omdat ik ze liet eindigen met een cijfer dacht ik. Wat nou als ik een nummer genereer tussen de 1 en de hoeveel samples er van ook zijn van een bepaald instrument. In hetgeval van de kick zijn dat er acht. Dus genereer ik een random nummer tussen de 1 en de 8 die ik injecteer met een string literal op te plek waar ik de samples inlaad. Dat herhaal ik dan ook voor de snare en de hihat.

```js
let underEight = Math.floor(Math.random() * 8) + 1
let underThirteen = Math.floor(Math.random() * 13) + 1
let underFive = Math.floor(Math.random() * 5) + 1

...

blip.sampleLoader()
        .samples({
            'kick': `./sounds/kick${randomEight}.wav`,
            'snare': `./sounds/snare${randomThirteen}.wav`,
            'hihat': `./sounds/hihat${randomFive}.wav`,
        })
        .done(loaded)
        .load();
```

Nu werkt het dus zo dat elke keer als je de pagina refresht er een nieuw sample word gebruikt voor elk instrument.

Helaas was er die week geen gesprek met Joost en Max, die hadden op het laatste moment afgezegd omdat ze druk waren met andere dingen. Wij vonden dat best jammer omdat we al weer ontzettend ver waren gekomen ten opzichte van de meeting van de week er voor.

## Week 5

![voor de gekke styling](https://i.imgur.com/Et2xf8P.png)

In de laatste week kwam het vooral aan op wat er stond polijsten. De interface was al aardig op weg met het ontwerp van Sergio maar omdat het nog meer over de top kon en de deadline al gauw inzicht was besloten we om nog wat vetter styling toe te voegen. Ik kwam met het idee om een 80's grid als achtergrond te gebruiken. 

![grid](https://i.imgur.com/8j49JRr.jpg)

Na wat zoeken vonden we een bewegende achtergrond van een 80's grid die volledig met CSS gemaakt was. Er werd gebruik gemaakt van een linear gradient als achtergrond die het grid vormde samen met perspective die zorgt voor de diepte. Daar was een animatie aan toegevoegd die het lied bewegen. Na wat geklooi hadden we die werkend.

Op de website van [augemented-ui](https://augmented-ui.com/) zagen we ook nog een cool effect. Dat waren een soort scan lines zoals je wel eens zag op oude CRT tv's. Lijntjes die van beneden naar boven horizontaal over het scherm gewegen. Dit gaf echt een cyberpunk feel aan de hele UI van de chat. 

![desktop](https://i.imgur.com/dWOqeT3.png)
<img src="https://i.imgur.com/hmCGryQ.png" width="300">

De logica van het aanpassen van de speech recognition moest ook nog worden aangepast. We wilden het namelijk zo makkelijk mogelijk maken voor Joost & Max om de termen waarop TWY reageerd zelf aan te kunnen passen. Daarvoor hadden we een slimme contructie bedacht met array's waar we over heen konden loopen om te kijken of wat jij zegt overeen komt met wat er in die array's staat. Daarvoor verwijs ik ook graag door naar de [design rationale](https://github.com/HappyPantss/TWY/wiki/Design-Rationale) omdat het daar in mee detail staat uitgelegd.


## Planning

In het begin was het erg lastig om een planning te maken omdat ons concept steeds werd aangepast. Het eerste prototype was maar een opzetje, met het Flow AI prototype konden we ook niet echt verder plannen en was het lastig om meerdere personen er aan te laten werken, en vervolgens had iedereen zijn eigen onderdeel opzicht genomen om te onderzoeken toen we er achter kwamen dat we wel helemaal zelf iets moesten gaan bouwen. Het was daar door er warrig. MAar toen we eenmaal alles bij elkaar hadden gezet hadden we wel een idee hoe het moest gaan tot de oplevering. 

Eerst de losse dingen samenvoegen, zoals ik als zei, De UI van Sergio, de voice reconginition was Inju en mijn deel over het muziek maken en de melodieën maken. Toen we dat steeds meer bij elkaar kwam bleef de taakverdeling min of meer het zelfde. Sergio werkte nog steeds vooral aan de UI en ik probeerde de logica ca van het muziek maken zo goed mogelijk op te splitsen en slim in de delen in functies en modules. Die taak verdeling werkte goed.

Elke week als we met Joost een meeting hadden gehad (meestal op donderdag of vrijdag) bespraken we ook met hem wat onze ideeën voor de week er na zouden worden zodat hij ook een beeld kreeg van waar in het proces we zaten. Ik heb ze ook op de hoogte gehouden van onze voortgang per mail op sommige punten.  Ook hielp het sturen van Vasillis bij de coach gesprekken goed. Hij kwam met ideeën over dingen die we konden onderzoeken en uittesten.
 
