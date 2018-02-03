
![image](https://user-images.githubusercontent.com/8130692/35766040-0dc8027c-08e1-11e8-9567-cdfb4c4d0530.png)


```ts
import { Component, OnInit } from '@angular/core';
import { GalleryItem, ImageItem } from 'ng-gallery';

@Component({
  template: '<gallery id="basic" [items]="items" thumbPosition="left"></gallery>'
})
export class AppComponent implements OnInit {

  items: GalleryItem[];

  // Assume your data looks like this
  imageData = [
    {
      srcUrl: 'https://example.com/images/twins_960.jpg',
      previewUrl: 'https://example.com/images/twins_250.jpg'
    }
    // ... more items
  ];

  ngOnInit() {
    this.items = this.imageData.map(item => {
      return new ImageItem({
        src: item.srcUrl,
        thumbSrc: item.previewUrl
      });
    });
  }
}
```
See [Basic Example](http://localhost:4200/#/basic).