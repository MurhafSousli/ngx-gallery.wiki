### Way 1: Control the gallery directly from the template

```ts
import { Component, OnInit } from '@angular/core';
import { GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: `
    <gallery #myGallery [items]="items"></gallery>

    <button (click)="myGallery.next()"> Next </button>
    <button (click)="myGallery.prev()"> Prev </button>
  `
})
export class AppComponent implements OnInit {

  items: GalleryItem[];

  ngOnInit() {
    this.items = itemsData.map(item => new ImageItem(item.srcUrl, item.previewUrl));
  }
}
```

***

### Way 2: Access the gallery using component reference

Get [GalleryComponent](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-API#gallery-component) using the `ViewChild` to get control of the gallery

```ts
import { Component, OnInit, ViewChild } from '@angular/core';
import { GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: '<gallery thumbPosition="left"></gallery>'
})
export class AppComponent implements OnInit {

  @ViewChild(GalleryComponent) myGallery: GalleryComponent;

  ngOnInit() {
    const items: GalleryItem[] = imageData.map(item => new ImageItem(item.srcUrl, item.previewUrl));
    this.myGallery.load(items);

    this.myGallery.set(3);
    this.myGallery.next();
    this.myGallery.prev();
  }
}
```

***

### Way 3: Access the gallery from anywhere in the app

Get the [GalleryRef](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-API#galleryref) using the gallery service

All you need is know the gallery id, if you haven't set it in the template then by default the id will be `root`

```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryRef, GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: '<gallery id="myGalleryID"></gallery>'
})
export class AppComponent implements OnInit {
  
  myGalleryRef: GalleryRef

  constructor(private gallery: Gallery) { }

  ngOnInit() {
    this.myGalleryRef= this.gallery.ref('myGalleryID');
    const items: GalleryItem[] = imageData.map(item => new ImageItem(item.srcUrl, item.previewUrl));
    this.myGalleryRef.load(items);

    this.myGalleryRef.set(3);
    this.myGalleryRef.next();
    this.myGalleryRef.prev();
  }
}
```