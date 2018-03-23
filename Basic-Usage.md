
![image](https://user-images.githubusercontent.com/8130692/35766040-0dc8027c-08e1-11e8-9567-cdfb4c4d0530.png)

### Load images into gallery

#### Using component inputs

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
    // Creates gallery items
    this.items = imageData.map(item => new ImageItem(item.src, item.srcThumb));
  }
}
```

#### Or using Gallery service

```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: `
    <gallery id="myPhotos" style="height: 500px"></gallery>
  `
})
export class AppComponent implements OnInit {

  constructor(private gallery: Gallery) {
  }

  ngOnInit() {
    // Creates gallery items
    const items: GalleryItem[] = imageData.map(item => new ImageItem(item.src, item.srcThumb));

    // loads the items into the gallery
    this.gallery.ref('myPhotos').load(items);
  }
}
```

- More detailed documentation on [gallery items](https://github.com/MurhafSousli/ngx-gallery/wiki/Create-gallery-items)
- A full list of gallery component inputs can be found in [Gallery API](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-API)
- [Basic Example Demo](https://murhafsousli.github.io/ngx-gallery/#/basic).

### Set gallery config

#### Using component inputs

```html
<gallery thumbPosition="left"></gallery>
```

#### Or using Gallery service

```ts
this.gallery.ref('myPhotos', {
  thumbPosition: 'left'
}).load(items);
```

#### or globally from the module import
```ts
GalleryModule.forRoot({
  thumbPosition: 'left'
})
```

- A full list of gallery config can be found in [Config API](https://github.com/MurhafSousli/ngx-gallery/wiki/Config-API)

**Notes:**

- The gallery must have a height
- By default, gallery ref is `root`, if you want to use multiple galleries then give each one a unique id


