
![image](https://user-images.githubusercontent.com/8130692/35766040-0dc8027c-08e1-11e8-9567-cdfb4c4d0530.png)


```ts
import { Component, OnInit } from '@angular/core';
import { GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: '<gallery id="basic" [items]="items" thumbPosition="left"></gallery>'
})
export class AppComponent implements OnInit {

  items: GalleryItem[];

  ngOnInit() {
    this.items = imageData.map(item => new ImageItem(item.srcUrl, item.previewUrl));
  }
}
```

Assume your data looks like this

```ts
imageData = [
  {
    srcUrl: 'https://example.com/images/twins_960.jpg',
    previewUrl: 'https://example.com/images/twins_250.jpg'
  }
  // ... more items
];
```
See [Demo Basic Example](https://murhafsousli.github.io/ngx-gallery/#/basic), [Stackblitz Basic Example](https://stackblitz.com/edit/ngx-gallery?file=app%2Fapp.component.ts).