# Herinterpretatie van de opdracht

Donderdag 27 mei hebben we met Youri Walt een workshop gehad over chatbots services. Daarbij hadden we ook de opdracht hoe Joost hem had uitgeschreven verwoord en omgevormd, geherinterpreteerd dus zodat wij er beter een eindproduct op kunnen maken.

> **User stories / functionaliteiten** <br>
Op	dit	moment	schrijft	en	produceert	TWY	haar	eigen	teksten en	muziek	met	behulp	van
kunstmatige	intelligentie.	Maar	ze	kan	helaas	nog	geen	gesprekken	voeren	met	haar	toekomstige	
fans.	In	dit	project	ga	je	onderzoek	doen	naar	de	beste	manier	om	TWY	te	laten	praten	met	haar	
toekomstige	fans.	Wordt	het	bijvoorbeeld	een	Instagram	chatbot?	Of	kunnen	we	iets	met	spraak?	
Wat	is	haar	tone	of	voice?	En	wat	zijn	de	onderwerpen	waar	ze	over	praat?	Samen	met	de	
oprichters	van	Thunderboom	Records	ga	je	aan	de	slag	met	deze	vragen.

Dit was hoe de opdracht eerst geformuleerd was. Het zijn veel vragen tegelijk over allerlei onderwerpen. Met hulp van Yuri hebben we dat kunnen terug brengen naar een één concept. Namelijk het maken van een chatbot die een liedje kan maken voor een persoon naar keuze die ook voldoet aan de eisen van wat de gebruiker de chatbot heeft. Dit geeft de bot een duidelijk doel en dat is juist wat we nodig hebben om een externe service te gebruiken. 

Yuri adviseerde ons de service Flow.ai te grbruiken voor het maken van de chatbot. Er zijn vergelijkbare services zoals Dialogflow of Voiceflow. Maar Hij heeft zelf veel met Flow.ai gewerkt en liet onss zien het het werkt.

Voor we het gingen uitwerken moesten we van Yuri de happy flow uitwerken van het maken van een liedje met de bot. Wat zou de gebruiker kunnen zeggen en wat zegt de bot vervolgens terug in het ideale scenario.

# Wat is Flow.ai

Flow.ai is van origine een Nederlands bedrijf maar is inmiddels over genomen door Khonos. Met Articifial Intelligence en Machine Learning is het mogelijk om een geautomatiseerde chatbot te maken die voor verschillende doeleinden gebruikt kan worden, zoals een klantenservice of WhatsApp of Messenger bot.

Op hun website kun je gratis een eigen bot maken die op verschillende platformen werkt zoals hierboven beschreven. Als je meer capaciteit wil moet je daarvoor wel betalen maar voor ons is het op dit moment genoeg. 

De interface is erg gebruikersvriendelijk en je kunt verschillende acties van de gebruiker en de bot slepen op de plek die je wilt. Het werkt in de basis zo dat de gebruiker een input doet, een chatbericht, een button klik of een event dat getriggerd word. Dan reageerd de bot daar weer op door een antwoord terug te geven of een actie uit te voeren. 

# Onze Flow

**Stap 1**
![Stap1](https://i.imgur.com/V03epne.png)

**Stap 2**
![Stap2](https://i.imgur.com/C7B5jSk.png)

**Stap 3**
![Stap3](https://i.imgur.com/MeK1Erl.png)

**Stap 4**
![Stap4](https://i.imgur.com/8tQJK6S.png)

In de eerste stap word de gebruiker gevraagd voor wie er een liedje gemaakt moet worden. Als de gebruiker dat heeft ingevuld word er een event getriggerd die weer door gaat naar een andere flow. Bij de tweede stap kan er worden gekozen voor het soort beat dat de gebruiker wil. Vandaar de drie mogelijke paden, of eigenlijk vier maar de vierde is bedoelt voor als de gebruiker iets invult wat de bot niet snapt. Als er gekozen word voor één van de drie opties word er weer een event getriggerd die weer door gaat naar een nieuwe flow. De opties zijn een willekeurige, snelle of langzame beat. In de derde stap geeft de bot de bijbehorende beat terug in de vorm van een action, API call in dit geval. Voor nu is dat een random woord en random foto. Dit zal later hopelijk nog worden vervangen voor een andere API call. De gebruiker kan dan aangeven of de "beat" goed is of slecht. Als er word gekozen word voor slecht gaat de bot terug naar de vorige stap. Als voor goed gekozen word gaat de bot verder naar de melodie. Voor elk van de drie de opties is de flow hetzelfde alleen is de API call verschillend.

# API calls

Hieronder is de code te zien die we momenteel gebruiken om twee API's aan te roepen die een random foto en een random gegenereerd woord terug geven. Deze code word getriggerd op het moment dat de gebruiker iets specifieks zegt. Dit stukje code is bedoelt als proof of concept dat het mogelijk is om bestanden op te vragen bij een externe API in Flow.ai. Idealiter willen we een API hebben die audio bestanden terug kan sturen die de gebruiker dan weer kan luisteren. Want hoe willen we anders muziek gaan maken met de chatbot.

```js
async payload => {
  
  try {
    
    const result = await request.get('https://api.unsplash.com/photos/random?client_id=YLbgudsG0J82SDSF1WB9qOoYbpvpacJHi0mnr6htIOs')
    const resultTwo = await request.get("http://api.wordnik.com:80/v4/words.json/randomWords?hasDictionaryDef=true&minCorpusCount=0&minLength=5&maxLength=15&limit=1&api_key=a2a73e7b926c924fad7001ca3111acd55af2ffabf50eb4ae5")
    
    const card = new Card({
        title: resultTwo.data[0].word,
        media: new Media({
          type: 'image',
          url: result.data.urls.raw
        })
      })
    
    const message = new Message (`${resultTwo.data[0].word}`)
    message.addResponse(card)
    
    reply(message)
    
  } catch(err){
    
    console.log(err);
    reply(new Message('Hij doet het niet :('))
    
  }
}
```

De code zit in een async function die weer in een try-catch constructie zit. Fetch zit helaas niet geïntegreerd in Flow.ai. Eerst word de data opgehaald van de eindpoints natuurlijk. Vervolgens is er een object _Card_ nodig om het plaatje in weer te geven. Daarvoor in zit een _Media_ object nodig zodat het plaatje ook echt te zien is in de chat en niet een URL blijft. Die card voeg je dan toe aan een _Message_ die in de reply word gezet. Dit is uiteindelijk wat er in de chat komt te staan.