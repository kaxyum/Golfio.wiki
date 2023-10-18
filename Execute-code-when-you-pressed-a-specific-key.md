```js
import Golfio from './Golfio/golfio.js';
const canvas = document.getElementById('game')
const golfio = new Golfio(canvas);

golfio.pressedKey('Enter', isPressed => {
    if (isPressed) {
        console.log("Enter is pressed !");
    }
});
```