
![image](https://user-images.githubusercontent.com/8130692/35766040-0dc8027c-08e1-11e8-9567-cdfb4c4d0530.png)

```ts
import { Component, OnInit } from '@angular/core';
import { GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: `
    <gallery [items]="items" style="height: 500px"></gallery>
  `
})
export class AppComponent implements OnInit {

  items: GalleryItem[];

  ngOnInit() {
    this.items = imageData.map(item => new ImageItem(item.src, item.srcThumb));
  }
}
```
Learn more on [How to create gallery items](https://github.com/MurhafSousli/ngx-gallery/wiki/Create-gallery-items)

See [Demo Basic Example](https://murhafsousli.github.io/ngx-gallery/#/basic), [Stackblitz Basic Example](https://stackblitz.com/edit/ngx-gallery?file=app%2Fapp.component.ts).

**Notes:**

- The gallery must have a height
- By default, gallery's id is `root`, if you want to use multiple galleries then give each one a unique id
- You can set gallery config using its inputs

```html
<gallery thumbPosition="left"></gallery>
```
or set it from the module import
```ts
GalleryModule.forRoot({
  thumbPosition: 'left'
})
```
