```js
class Sprite{
  constructor(x, y, size) {
    this.x = x;
    this.y = y;
    this.size = size;
    this.body = [];
    this.image = new Image();
    this.image.src = '/sprite.png';
  }

  update(dt) {
    this.body.unshift({ x: this.x, y: this.y });
    this.body.pop();
  }

  render(ctx) {
    this.image.onload = () => {
      for (const segment of this.body) {
        ctx.drawImage(this.image, segment.x, segment.y, this.size, this.size);
      }
    };
  }
}

export default Sprite;
```