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

Flow

# Onze Flow

![]()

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