```js
import Golfio from './Golfio/golfio.js';
const canvas = document.getElementById('game')
const golfio = new Golfio(canvas);

golfio.addButton(width, height, top, left, backgroundColor, borderRadius, borderColor).then((isClicked) => {
  if (isClicked) {
    console.log("the button is clicked !");
  }
});
```