# Inhoudsopgave

1. [Week 1](https://github.com/HappyPantss/TWY/wiki/Product-biografie-Inju#week-1)
2. [Week 2](https://github.com/HappyPantss/TWY/wiki/Product-biografie-Inju#week-2)
3. [Week 3](https://github.com/HappyPantss/TWY/wiki/Product-biografie-Inju#week-3)
4. [Week 4](https://github.com/HappyPantss/TWY/wiki/Product-biografie-Inju#week-4)
5. [Week 5](https://github.com/HappyPantss/TWY/wiki/Product-biografie-Inju#week-5)

# Week 1

## Introductie
In de eerste week hebben we gekeken naar de case die vorige week aan ons gekoppeld werd. Toen hebben wij de opdrachtgever gecontacteerd om in week 1 af te spreken. Op de eerste dag van week 1 hebben we gekeken naar de debrief. Daarin stond:
> Op dit moment schrijft en produceert TWY haar eigen tekstenen muziek met behulp vankunstmatige intelligentie. Maar ze kan helaas nog geen gesprekken voeren met haar toekomstige fans. In dit project ga je onderzoek doen naar de beste manier om TWY te laten praten met haar toekomstige fans. Wordt het bijvoorbeeld een Instagram chatbot? Of kunnen we iets met spraak? Wat is haar tone of voice? En wat zijn de onderwerpen waar ze over praat? Samen met de oprichters van Thunderboom Records ga je aan de slag met deze vragen.
Na wat ideeën te hebben bedacht, kwamen we vooral op veel vragen. Deze hebben wij opgeschreven om de volgende dag te stellen aan Vasilis. Na dit gesprek wisten we veel beter wat de bedoeling was. We gingen schetsen om te kijken wat we konden verzinnen. Vervolgens hebben we een chatfunctionaliteit gemaakt waarbij je berichten kunt typen. De "bot" reageert hierop aan de hand van de keywords die de gebruiker zegt.

## Gesprek 1
Dit was het eerste gesprek dat we af hadden gesproken met Joost en Max. Helaas kon Max er deze week niet bij zijn. Behalve kennismaken hadden we ook veel vragen opgeschreven om te stellen bij dit gesprek, zodat we gerichter naar een oplossing konden zoeken. Nadat al onze vragen waren beantwoord en we onze chatfunctionaliteit hadden laten zien zijn we opnieuw aan de slag gegaan. Joost had een Instagram bot in gedachten, omdat dit makkelijk bijhouden was en goed te vinden voor fans. We hebben van tevoren gezegd dat dit niet binnen ons vakgebied valt, maar we willen het wel een kans geven.

## Instagram ChatBot
Tijdens ons onderzoek kwamen we erachter dat Instagram hele strenge regels heeft wat betreft Instagram bots. Ook is er geen API die we kunnen gebruiken. Om een Instagram bot te coderen kunnen we het beste Python gebruiken, omdat dit beter ondersteund wordt door Instagram. Ik had al eerder in Python gewerkt, waarbij ik enige ervaring op had gedaan. Mijn andere teamgenoten hadden echter geen ervaring met Python, dus hebben we besloten volgende week op zoek te gaan naar alternatieven.


# Week 2
## Onderzoek
We zijn op onderzoek gegaan naar de mogelijkheden in chatbots, welke technologie erachter zit en hoe het werkt. Ik heb tutorials gekeken om te begrijpen hoe een chatbot op verschillende manieren kan werken. Zo kan ik beter bepalen welke techniek het beste past bij de behoeften van onze opdrachtgever. Ik heb tutorials gekeken over:
- [TensorFlow](https://www.youtube.com/watch?v=Ua1pgeWg6vw&t=107s)
- [Javascript](https://www.youtube.com/watch?v=g9SewnLpTE0)
- [Super ChatBot](https://www.youtube.com/watch?v=3TwF4mFpIHQ)
- [Python](https://www.youtube.com/watch?v=1lwddP0KUEg)
- [NodeJs](https://www.youtube.com/watch?v=0NXqwT3Y09E&t=173s)

In mijn leerdoelen heb ik aangegeven dat ik een nieuwe technologie wil leren. Ik had veel gehoord over React, dus ik besloot daarmee aan de slag te gaan. Aan de hand van de tutorials ben ik begonnen met een chatbot in React. Het lukte aardig en ik ben ook best ver gekomen:
```Javascript
import './App.css';

import firebase from 'firebase/app'
import 'firebase/firestore'
import 'firebase/auth'

import { useAuthState } from 'react-firebase-hooks/auth'
import { useCollectionData } from 'react-firebase-hooks/firestore'

firebase.initializeApp({
  apiKey: "AIzaSyCzeOLZ9GzCMKeSO308id-0cOtVGbotPXo",
  authDomain: "thunderboom-8fc89.firebaseapp.com",
  projectId: "thunderboom-8fc89",
  storageBucket: "thunderboom-8fc89.appspot.com",
  messagingSenderId: "187771704802",
  appId: "1:187771704802:web:1983cf0475ec815f2855bb",
  measurementId: "G-1VGBBT2WEJ"
})

const auth = firebase.auth()
const firestore = firebase.firestore()



function App() {
  const [user] = useAuthState(auth)
  return (
    <div className="App">
      <header className="App-header">

      </header>
      <section>
        {user ? <ChatRoom /> : <SignIn />}
      </section>
    </div>
  );
}

function SignIn() {
  const signInWithGoogle = () => {
    const provider = new firebase.auth.GoogleAuthProvider()
    auth.signInWithPopup(provider)
  }
  return (
    <button onClick={signInWithGoogle}>Sign in with Google</button>
  )
}

function SignOut() {
  return auth.currentUser && (
    <button onClick={() => auth.signOut()}>Sign Out</button>
  )
}

function ChatRoom() {
  const messagesRef = firestore.collection('messages')
  const query = messagesRef.orderBy('createdAt').limit(25)

  const [messages] = userCollectionData(query, { idField: 'id' })

  const [formValue, setFormValue] = useState('')

  const sendMessage = async(e) => {
    e.preventDefault()

    const { uid, photoURL } = auth.currentUser

    await messagesRef.add({
      text: formValue,
      createdAt: firebase.firestore.FieldValue.serverTimestamp(),
      uid,
      photoURL
    })
    setFormValue('')
  }

  return (
    <>
      <div>
        {messages && messages.map(msg => <ChatMessage key={msg.id} message={msg} />)}
      </div>

      <form onSubmit="{sendMessage}">
        <input value={formValue} onChange={(e) => setFormValue(e.target.value)} />
        <button type="submit">Verzenden</button>
      </form>
    </>
  )
}

function ChatMessage(props) {
  const { text, uid, photoURL } = props.message

  const messageClass = uid === auth.currentUser.uid ? 'sent' : 'received'

  return (
    <div className={`message ${messageClass}`}>
      <img src={photoURL} />
      <p>{text}</p>
    </div>
  )
}

export default App;
```
Helaas leek React minder op vanilla Javascript dan ik dacht. We hadden te weinig tijd om zo'n grote nieuwe techniek te leren, dus besloot ik dit project te laten voor wat het is. Hij staat nu op [deze branch](https://github.com/HappyPantss/TWY/tree/chatbot) in het project.

## Workshop Yuri
Tijdens ons gesprek met Vasilis vorige week hebben wij een afspraak gemaakt met Yuri. Hij is een Human Agent Design expert en weet alles van digitale persoonlijkheden. Als iemand ons kan helpen bij dit project is hij het wel. Dit gesprek was erg nuttig. Yuri liet ons inzien dat gewoon een chatbot verschrikkelijk saai is. En waarom heeft Thunderboom Records een chatbot nodig? De technologie is net niet goed genoeg om lekker te werken op elk gebied, een hele persoonlijkheid opzetten kost enorm veel tijd en valt bovendien niet in ons vakgebied. Na een brainstorm sessie van 15 minuten kwamen we samen met Yuri op een goed idee. Wat nou als je muziek kunt maken met de chatbot, door middel van je stem?

Een grote vraag die wij tijdens dit gesprek hadden was de technologie. Is het verstandig om met Python aan de slag te gaan of kunnen we beter iets visueels gebruiken? Yuri had voor het gesprek al een framework laten zien, genaamd FlowAI. FlowAI is een Nederlands bedrijf dat zich specialiseert in het trainen van (chat)bots. Je kunt het programma woorden geven waar het op reageert. Op deze manier train je de bot om zelf na te denken.

## Sound visualisation
Terwijl Merlijn en Sergio bezig waren met FlowAI ben ik begonnen aan een sound-visualisation project. Hiervoor heb ik [deze video](https://www.youtube.com/watch?v=VXWvfrmpapI) gekeken. De video legt uit hoe je met Javascript en het Canvas element geluid kunt visualiseren. Dankzij deze video weten we nu ook hoe je geluid om kunt zetten in leesbare tekens (base64). Dit komt later goed van pas in ons eindproduct.


# Week 3
beetje flow ai, toch ander programma gebruiken
blip en tone js onderzoek
Javascript chatbot onderzoek
muziek maken met beadz
# Week 4
Melodien maken
code samengevoegd
Meeting Joost gaat niet door
# Week 5
styling en bug fixes
Zorgen dat spraakcommandos makkelijk aan te passen zijn
poster
documentatie