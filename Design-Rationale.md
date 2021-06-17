# Debrief
De stichting Thunderboom ontwikkeld digitale popartiesten met behulp van artificial intelligence die de lyrics en muziek genereert. Door middel van CGI krijgen deze artiesten ook een uiterlijk. Joost de Boo en Max Tiel zijn de oprichters en opdrachtgevers. Joost is een graphic designer en werkt op CMD Avans hogeschool. Max is een muzikant en Joost en hij zijn al lang vrienden. Omdat ze allebei houden van nieuwe technologie zijn ze Thunderboom gestart om muziek te maken met behulp van artificial intelligence. 

Het is aan ons om één van deze digitale artiesten  een ‘stem’ te geven. We moeten eerste onderzoeken of het een instagram chatbot zou kunnen zijn. Dat heeft de voorkeur omdat instagram het meest populair is onder echte popartiesten van nu. Als dat niet kan bouwen we onze eigen chat omgeving. Daar kunnen we onze eigen regels bepalen en API’s gebruiken om de tekstberichten te kunnen lezen en een database maken met reacties of woorden en die aan de chat omgeving hangen.

Het eindproduct is een prototype van een chat omgeving waarin je een gesprek kunt hebben met één van de Thunderboom artiesten. Dit kunnen Joost en Max dan gebruiken al proof of voor synthesizers, beatmakers en andere partijen die thuis zijn de markt als ze het uiteindelijk willen uitbrengen.

# Probleem definitie
Joost en Max willen het concept van hun digitale artiesten kunnen presenteren aan mensen uit de muziekindustrie en bedrijven waar ze later misschien mee zouden willen samenwerken. De muziek en de visuals zijn er al. Het enige wat mist is een persoonlijkheid. Daarom dachten ze dit te kunnen overbrengen door middel van een chatbot met een eigen persoonlijkheid waarmee je gesprekken kunt voeren. Het voordeel van een digitale artiest in vergelijking met een echte artiest is immers dat hij op meerdere plekken tegelijk kan zijn. Of in dit geval meerdere gesprekken kan voeren met fans tegelijkertijd. 

# Oplossing
Joost had als eerste het idee om een Instagram bot te maken voor één van hun digitale artiesten genaamt TWY (uitgesproken als twaai), maar nadat wij wat onderzoek hadden gedaan bleek dat Instagram geen chatbots toe laat. Wel was het mogelijk een een Facebook (messenger) bot or whatsapp bot te maken. Met deze bevindingen gingen we naar Vasilis en in ons coachgesprek legden we uit dat dit idee dus in ieder geval niet door kon gaan. Ook hadden we onderzoek gedaan naar eventueel een eigen chatbot maken, maar dit zou teveel met AI werken  en dat ligt buiten onze expertise en sluit ook niet aan op wat we tijdens de minor geleerd hebben. Vasilis kwam toen met het idee om Yuri een workshop aan ons te laten geven. Yuri is docent bij de minor visual en thema semester emerging technologies. Hierin zou hij Flow AI aan ons uitleggen.  Daarmee konden wij dan weer een eigen chatbot maken en in onze eigen omgeving te zetten. Yuri had ook bedacht om de chatbot een doel te geven, namelijk het maken van een liedje met TWY. Na een tijdje gewerkt te hebben met Flow AI kwamen we erachter dat het lastig was om hier packages aan toe te voegen en aanpassingen te maken. Dat wilden wij graag voor het concept wat wij bedacht hadden.

Na de onderzoek -en concept fasen zijn we zelf gaan bouwen en hebben we een aantal dingen laten vallen. Zo zijn we wel een chatbot gaan maken maar dan zonder Artificial Intelligence. De antwoorden van TWY zijn dus statisch maar wel te bewerken. Maar de hoofd functionaliteit is dat door te praten met TWY je je eigen unieke muziek kunt maken. Er zijn een aantal spraak commando’s die je kunt zeggen tegen TWY. Je kunt beginnen met een beat maken, die kan je langzamer of sneller later af laten spelen. Dan kun je er een melodie aan toevoegen, die kan ook langzamer of sneller en als laatste kun je nog een effect over de melodie heen zetten. Elke keer als je de pagina herlaad is de combinatie van de de beat en de melodie uniek. Er wordt een random drum patroon en samples ingeladen en de melodie is ook elke keer random. Voor nu is het effect dat over de melodie gezet kan worden elke keer hetzelfde.

De chatbot is helemaal met je stem te bedienen. Er komen geen invoervelden aan bod. Door op de microfoon knop te drukken activeer je de microfoon van je computer of telefoon. Als je begint te praten verschijnen de woorden op het scherm. De code kijkt naar welk keyword wordt gezegd en aan de hand daarvan stuurt TWY een berichtje terug en word de muziek afgespeeld. Je kunt de muziek altijd pauzeren door op de pauzeknop te drukken. Die verandert weer in een playbutton zodra je er op klikt. Je kunt na het pauzeren ook weer verder luisteren. 
Als alle lagen van de muziek zijn toegevoegd en er geen commando’s meer over zijn verschijnt na de effect input een berichtje met een button om te pagina de herladen en het process opnieuw te beginnen. 

De applicatie werkt volledig op desktop, mobiel en alles daar tussen in. 

# Uitleg van de code

## Speech recognition

```js
var SpeechRecognition = window.SpeechRecognition || window.webkitSpeechRecognition
var recognition = new SpeechRecognition()
recognition.interimResults = true
```

## Blip.

Blip is een simpele library die we gebruiken om audio samples in te laden en om de drum loops mee te maken. Blip gebruiken we binnen een functie die wordt aangeroepen zodra een keyword wordt herkent in de speech recognition en de muziek dus begint met spelen. 

```js
blip.sampleLoader()
        .samples({
            'kick': `./sounds/kick.wav`,
        })
        .done(loaded)
        .load();
```

Eerst worden de samples ingeladen, in dit geval zijn dat `.wav` bestanden. Blip laadt de bestanden asynchroon in. Als die zijn ingeladen wordt de functie `loaded()` aangeroepen. Dit is eigenlijk de plek waar je iets kunt doen met de samples. Eerst moeten ze in een variabele gestopt worden. Daarna maken we er een loop mee. Binnen de loop zijn er drie aanpasbare functietjes. De eerste is het tempo of de snelheid van de loop, dit is een waarde die word uitgedrukt in beats per minute (bpm). Dan is er data. Hierin heef je aan op welk moment het sample moet worden afgespeeld. Dit kan een array zijn met 1 en 0 waarden waarbij 1 betekend dat het sample dan moet af spelen. In ons geval halen we deze uit de global scope omdat ze daar éénmalig random worden gegenereerd. Als als laatste is er de tick, hierin zeg je dus welk sample moet afspelen en worden het tempo en de data gebundeld tot een functionerende loop.

Met de functies `.start()` en `.stop()` kunnen we de loop starten en stoppen. In het voorbeeld hebben we ook nog loops voor de snaredrum en hihat die op he zelfde moment worden afgespeeld zodat het lijkt alsof het één beat is.

```js
function loaded() {
  var kick = blip.clip().sample('kick')

  kickBeat = blip.loop()
     .tempo(beatsPerMinute)
     .data(randomKickPattern)
     .tick(function (t, d) {
       if (d) {
          kick.play(t)
               }
       })

kickBeat.start()

kickBeat.stop()
}
```

Zoals gezegd worden de drumpatterns en de bpm uit de globalscope meegegeven aan deze functie meegegeven om de logica op te splitsen maar ook om te zorgen dat de code die de patterns ranomized maar één keer word uitgevoerd. Ook word de bpm aangepast in de globalscope omdat je die moet kunnen veranderen met een stem commando.

## Tone.js

Tone.js is een grotere library waarmee je muziek kunt maken. Tone.js bied vele mogelijkheden maar wij gebruiken het alleen om melodietjes mee af te spelen en om effecten toe te voegen aan die melodieën. 


```js
let synth = new Tone.Synth({
        oscillator: {
            type: "fatsawtooth",
            volume: -10
        },
        envelope: {
            attack: 0.05,
            decay: 0.5,
            sustain: 0.5,
            release: 1
        }
    }).toDestination();
```

```js
sequenceOne = new Tone.Sequence(function (time, note) {
        synth.triggerAttackRelease(note, 0.5);
        console.log(note);
    }, melody, '4n')
```

```js
Tone.Transport.bpm.value = beatsPerMinute
    Tone.Transport.start()
    sequenceOne.start()
```

## Complexe stylings onderdelen

