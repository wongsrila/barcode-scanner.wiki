# Week 1
![intro image](https://github.com/wongsrila/barcode-scanner/blob/8f9c65c738c3cab907aa19a736febb00d200e65a/assets/images/barcode-scanner-app-home-image.png)
Ik heb de opdracht barcode scanner gekozen omdat dit mij het meest aantrok. Zelf ben ik ook bezig met het bijhouden van de eten die eet. Mijn vriendin heeft ook een food blog. Daarom heb ik deze keuze gemaakt. Waar ik als eerst aan dacht was het maken van een food app waar mensen hun eten kunnen tracken en dan kunnen zien hoeveel calorieën ze op die dag hebben gegeten. Zelf weet ik dat dit een hele uitdaging gaat worden omdat ik überhaupt nog niet weet hoe ik een barcodescanner moet maken. Ook heb ik ruim een jaar niet meer gecodeerd dus moet ik weer helemaal inkomen hoe Javascript ook al weer werkt.

Voor deze opdracht hebben we ook een api gekregen waarmee we heel veel producten op kunnen halen met meta data zoals `calories`, `protein` en `carbs`, maar ook `ingredients` en `categories`. [OpenFoodFacts](https://openfoodfacts.github.io/api-documentation/)

Het is belangrijk dat de app maar één `index.html` pagina heeft. Dit is belangrijk omdat de opdracht, een Single Page App maken is. Een ander eis is dat het modulair moet zijn en dat de code zoveel mogelijk worden opgesplitst in kleinere delen.

Waar ik als eerst mee begon is het onderzoeken naar de api en hoe ik deze gegevens kan `fetchen`. Hiervoor gebruik ik de `fetch` methode.

```javascript
fetch(`https://world.openfoodfacts.org/api/v0/product/${barcode}.json`)
    .then((res) => res.json())
    .then((res) => markupData(res))
    .catch((error) => {
      console.log(error);
    });
```
Tussen de {} komt dat de barcode van het product. Deze code is op zich niet super moeilijk en heb het snel werkend kunnen krijgen. Waar ik wel achter ben gekomen is dat de response, heel veel data geeft. En vaak zijn de gegevens ook weer anders ingevuld per product. Dus soms heb je wel gegevens onder bijvoorbeeld beschrijving en bij andere weer niet.

Vervolgens ben ik gaan kijken naar de barcode API. Dit was voor mij best ingewikkeld. Ik begreep er in het begin er niet veel van. Ik heb een aantal YouTube filmpjes gevold. Tot mijn verbazing werkte alle filmpjes en artikelen die uitleg gaven, niet bij mij. Ik heb verschillende manieren geprobeerd. Het enige wat werkte was een video feed krijgen vanuit de webcam.

```javascript
const videoElement = document.createElement('video');

navigator.mediaDevices
  .getUserMedia({
    video: { facingMode: { ideal: 'environment' } },
    audio: false,
  })
  .then((stream) => {
    videoElement.srcObject = stream;
    videoElement.play();
  })
  .catch((error) => {
    console.error('Error accessing media devices', error);
  });

// Add the video element to the page
document.body.appendChild(videoElement);

try {
  const barcodes = barcodeDetector.detect(videoElement);
  barcodes.forEach((barcode) => console.log(barcode));
} catch (err) {
  console.error('Barcode detection failed:');
}
```  
Ik heb vervolgens hulp gevraagd aan een klasgenoot die deze opdracht ook deed, en hij had precies hetzelfde code en bij hem werkte die wel. Toen ben ik erachter gekomen dat het aan mijn laptop lag en niet aan de code... Ik moest dus op zoek gaan naar een ander alternatief.

# Week 2
Deze week ben ik gestart met het gebruiken van een libary die barcodes scant. De libary heet [html5-qrcode](https://www.npmjs.com/package/html5-qrcode). Na wat documentatie gelezen te hebben ben ik begonnen met het coderen. Deze libary had twee mogelijkheden. Je kon voor een end-to-end code gaan. Hiermee wordt alles kwa frontend al voor je gedaan en is het super gemakkelijk om het werkend te krijgen. En de tweede optie is de "advanced" manier en hier moet je ook je eigen frontend maken en is meer code vereist. Ik ben begonnen met de eerste optie om te kijken of het ook echt werkt.

```javascript
function onScanSuccess(decodedText, decodedResult) {
  // handle the scanned code as you like, for example:
  console.log(`Code matched = ${decodedText}`, decodedResult);
}

function onScanFailure(error) {
  // handle scan failure, usually better to ignore and keep scanning.
  // for example:
  console.warn(`Code scan error = ${error}`);
}

let html5QrcodeScanner = new Html5QrcodeScanner(
  "reader",
  { fps: 10, qrbox: {width: 250, height: 250} },
  /* verbose= */ false);
html5QrcodeScanner.render(onScanSuccess, onScanFailure);
```
En dit werkte ook gelijk. Ik was super blij hiermee, en heb een beetje gespeeld met de frontend om het wat gebruiksvriendelijker te maken. Nu dit werkt ben ik eigelijk gelijk overgestapt naar de advanced modes van de barcode scanner omdat ik wist dat ik deze toch ooit moet gaan gebruiken. Ook heb ik dan meer vrijheid in de code zelf en kan ik meer zelf aanpassen. Met de gescande barcode is het nu de taak om deze barcode in de fetch van de api te stoppen. 

```javascript
Html5Qrcode.getCameras()
    .then((devices) => {
      if (devices && devices.length) {
        const cameraId = devices[0].id;
        const html5QrCode = new Html5Qrcode('reader');
        html5QrCode
          .start(
            cameraId,
            {
              fps: 20,
              qrbox: { width: 600, height: 400 },
              facingMode: 'environment',
            },
            (decodedText) => {
              fetch(
                `https://world.openfoodfacts.org/api/v0/product/${decodedText}.json`,
              )
                .then((response) => response.json())
                .then((data) => dataInfo(data))
                .catch((error) => {
                  console.error('There was an error!', error);
                });
            },
            (errorMessage) => {
              // console.error(errorMessage);
            },
          )
          .catch((err) => {
            console.log(err);
          });
```

Ik ben super blij dat deze basis functie werkt! Vervolgens wilde ik de twee functies opsplitsen in verschillende Javascript bestanden. Hier liep ik echter vast. Ik begreep niet hoe ik dit moest doen. Dit heb ik dus voor nu even gelaten en was ik mij gaan focussen op de frontend.

# Week 3
Deze week ben ik mij gaan focussen op het maken van routes. Omdat het een single page app moet worden kan ik maar 1 index.html pagina hebben. We kregen les over hash routes en een mini libary die hash routes gemakkelijker maakt om het te gebruiken. Dat heet [routie.js](http://projects.jga.me/routie/). Omdat ik al vroeger al een beetje ervaring heb met het bouwen van apps met de MVC model, wilde ik deze structuur ook in mijn app toepassen. Ik heb gelijk een `router`, `controller`, `model` en `views` map aangemaakt. Al snel ben ik erachter gekomen dat ik de `model` map niet nodig had omdat we helemaal geen verbinding hebben met een backend en de `views` map was overbodig omdat ik de frontend maakte in de `controllers` zelf.

**app.js**
```javascript
import routie from './assets/js/routes/router.js';
```

**router.js**
```javascript
import indexGet from '../controllers/indexController.js';
import scannerGet from '../controllers/scannerController.js';
import resultsGet from '../controllers/resultsController.js';
import editGet from '../controllers/editController.js';
import createAccountGet from '../controllers/createAccountController.js';
import accountGet from '../controllers/accountController.js';

routie({
  '': () => {
    indexGet();
  },
  scanner: () => {
    scannerGet();
  },
  'results/:barcode': (barcode) => {
    resultsGet(barcode);
  },
  'edit/:id': (id) => {
    editGet(id);
  },
  'create-account': () => {
    createAccountGet();
  },
  account: () => {
    accountGet();
  },
});

export default routie;
```
Wat een eye-opener voor mij was, was het gebruik maken van de url met data. Ik wist eerst niet hoe ik de barcode via de url kon doorsturen met de url. Nu ik dit weet gaat het delen van data met verschillende Javascript bestanden veel makkelijker. Zo heb ik uiteindelijk ook de splitsing van de `barcodescanner` en de `fetch` kunnen doen.

# Week 4
In deze week heb ik de meeste stappen gemaakt. Nu ik steeds beter de code begin te begrijpen gaat het bouwen van functies ook sneller. De volgende stap was het gebruik maken van de `local storage`. Dit was best makkelijk te begrijpen. Het is belangrijk om te weten dat local storage alleen strings opslaat. Het is een key => value systeem. Dit betekend dus dat je de gegevens moet `stringify` en `parsen` om met de data te kunnen werken.

```javascript
const items = JSON.parse(localStorage.getItem('items')) || [];
localStorage.setItem('items', JSON.stringify(items));
```
Verder heb ik ook veel functies toegevoegd zoals dat je items kan opslaan en dit dan weer loopen en laten zien op de home pagina.

```javascript
items.forEach((item) => {
    let li = document.createElement('li');
    li.innerHTML += `
      <div class="item-img__wrapper"><img src="${item.imgUrl}" /></div>
      <div class="item-info__wrapper">
        <p>${item.name} - ${item.quantity}</p>
        <p class="is--text-grey"><span class="is--text-green">${item.energy} kcal</span> - ${item.ingredients}</p>
      </div>
      <div class="item-edit_wrapper">
        <a class="more-info">
          <svg
            width="20"
            height="20"
            viewBox="0 0 20 20"
            fill="none"
            xmlns="http://www.w3.org/2000/svg"
          >
            <path
              d="M7.14648 7.07361C7.31728 6.54732 7.63015 6.07896 8.05078 5.71948C8.47141 5.36001 8.9838 5.12378 9.53027 5.03708C10.0768 4.95038 10.6362 5.0164 11.1475 5.22803C11.6587 5.43966 12.1014 5.78875 12.4268 6.23633C12.7521 6.68391 12.9469 7.21256 12.9904 7.76416C13.0339 8.31576 12.9238 8.86879 12.6727 9.36182C12.4215 9.85484 12.0394 10.2685 11.5676 10.5576C11.0958 10.8467 10.5533 10.9998 10 10.9998V12.0002M10 19C5.02944 19 1 14.9706 1 10C1 5.02944 5.02944 1 10 1C14.9706 1 19 5.02944 19 10C19 14.9706 14.9706 19 10 19ZM10.0498 15V15.1L9.9502 15.1002V15H10.0498Z"
              stroke="#7b7b7b"
              stroke-width="2"
              stroke-linecap="round"
              stroke-linejoin="round"
            />
          </svg>
        </a>
      </div>
    `;

    li.addEventListener('click', () => {
      routie(`edit/${item.id}`);
    });

    ul.appendChild(li);
  });
```
En de berekening van de nutritions. Dus hoeveel een gebruiker heeft gescanned en hoeveel calories die nog kan eten.

```javascript
const energyResult = (100 / user.calories) * parseFloat(totalNutri.energy).toFixed(1);
const eiwittenResult = (100 / user.protein) * parseFloat(totalNutri.eiwitten).toFixed(1);
const koolhydratenResult = (100 / user.carbs) * parseFloat(totalNutri.koolhydraten).toFixed(1);
const fatResult = (100 / user.fats) * parseFloat(totalNutri.fat).toFixed(1);

document.querySelector('.progress-bar').style.width = `${energyResult}%`;
document.querySelector('#nutri-carbs').style.width = `${koolhydratenResult}%`;
document.querySelector('#nutri-protein').style.width = `${eiwittenResult}%`;
document.querySelector('#nutri-fat').style.width = `${fatResult}%`;
```
Wat ook een leerzame functie voor mij was het updaten de account gegevens en het verwijderen van items. Hiervoor moest ik namelijk de `input` gebruiken van de gebruiker en dit dat weer verwerken in Javascript.

```javascript
const createAccountGet = () => {
  const app = document.querySelector('.app');

  app.innerHTML = `
    <div class="container">
      <input class="input_value" type="text" id="user-name-input" placeholder="Your name"/>
      <input class="input_value is--text-green" inputmode="numeric" pattern="[0-9]*" type="text" id="user-calories-input" placeholder="calories goal"/>
      <input class="input_value is--text-pink" inputmode="numeric" pattern="[0-9]*" type="text" id="user-carbs-input" placeholder="Carbs goal"/>
      <input class="input_value is--text-blue" inputmode="numeric" pattern="[0-9]*" type="text" id="user-protein-input" placeholder="Protein goal"/>
      <input class="input_value is--text-orange" inputmode="numeric" pattern="[0-9]*" type="text" id="user-fats-input" placeholder="Fat goal"/>
      <button  class="input_value is--green" id="create-account-btn">Create account</button>
    </div>
  `;

  const nameInput = document.querySelector('#user-name-input');
  const caloriesInput = document.querySelector('#user-calories-input');
  const carbsInput = document.querySelector('#user-carbs-input');
  const proteinInput = document.querySelector('#user-protein-input');
  const fatsInput = document.querySelector('#user-fats-input');
  const createBtn = document.querySelector('#create-account-btn');

  createBtn.addEventListener('click', () => {
    createAccount();
  });

  const createAccount = () => {
    const user = {
      name: nameInput.value,
      calories: caloriesInput.value,
      carbs: carbsInput.value,
      protein: proteinInput.value,
      fats: fatsInput.value,
    };

    localStorage.setItem('user', JSON.stringify(user));
    routie('');
  };
};

export default createAccountGet;
```
En als laatst heb ik ook nog een functie toegevoegd dat he deze app op "add to home screen" kan doen zodat het echt lijkt alsof het een app is. Ik ben super blij met wat ik heb gemaakt en heb heel veel geleerd. Het was voor mij vooral even weer opfrissen van het coderen. Ik kan niet wachten om ook te werken met een backend en een fullstack app ervan te maken.