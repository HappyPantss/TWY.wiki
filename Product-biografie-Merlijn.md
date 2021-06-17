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

Deze code leest de stem van de  gebruiker uit en injecteert die tekst in een input veld.

![concept 4](https://i.imgur.com/LxUoGJS.png)

Ook [hier](https://github.com/HappyPantss/TWY/tree/desktop-concept) de branch link van het desktop prototype.

Dit is hoe het kleine prototype uiteindelijk geworden is. Dit heb ik die vrijdag aan Joost laten zien en hij was er toen al erg blij mee. In dat gesprek kwam naar voren dat we de styling meer zelf mochten in vullen. Joost zei "Het mag een Cyberpunk style zijn, meer punky en over de top". 
". Hij vond het ook prima als de antwoorden e

## Week 2

Het leek er meer op alsof we misschien met python moesten gaan werken en meer met artificial intellegence om echt een gesprek te kunnen voeren.

Op die donderdag hadden we de Workshop met Youri. Die kwam daar met het geniale idee om de chatbot in te zetten om een liedje te maken voor je moeder. Of voor ieder dan die me waar wilden. Hij legde ons uit hoe Flow AI werkt. Een service die artificial intellegende gebruikt om context en tekst te kunnen begrijpen. [Hier](https://github.com/HappyPantss/TWY/wiki/Flow.ai) een link naar de wiki pagina waar ik nader in ga op Flow AI en hoe ons prototype toen werkte. Ik heb daar die donderdag en de vrijdag voor het gesprek met Joost & Max vooral aan gewerkt.

Joos 7 Max

## Week 3

Op de maandag van de derde week gingen we nog verder met de uitwerking van het Flow AI prototype. Waar ook hier liepen weer tegen een muur aan. We konden Flow AI niet integreren met een omgeving die we zelf konden maken. Het was ook bijna niet mogelijk om de styling zelf te doen met CSS. Alles moest via de tool van Flow AI. 

We legden onze bevindingen voor aan Vasilis 

## Week 4

## Week 5

In de laatste week kwam het vooral aan op wat er stond polijsten

