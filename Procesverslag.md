# Week 1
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