
![image](https://user-images.githubusercontent.com/8130692/42192278-7ed297ac-7e70-11e8-8009-b2a29a4d32c6.png)

There are couple of ways to set the gallery items, here are some examples:

### Basic example using the template binding

The most basic usage is to load items using an array of type `GalleryItem[]`

This is done using the template binding

```ts
import { Component, OnInit } from '@angular/core';
import { GalleryItem, ImageItem } from '@ngx-gallery/core';

@Component({
  template: `
    <gallery [items]="images"></gallery>
  `
})
export class AppComponent implements OnInit {

  images: GalleryItem[];

  ngOnInit() {
    // Set gallery items array
    this.images = [
      new ImageItem({ src: 'IMAGE_SRC_URL', thumb: 'IMAGE_THUMBNAIL_URL' })),
      // ... more items
    ];
  }
}
```

### Stream Example

Another way is to convert a stream of data to a stream of gallery items using the map operator.

This can be done using the **async** pipe to subscribe to the stream in the template.

```ts
import { Component, OnInit } from '@angular/core';
import { GalleryItem, ImageItem } from '@ngx-gallery/core';
import { Observable } from 'rxjs';
import { map } from 'rxjs/operators';

@Component({
  template: `
    <gallery [items]="images$ | async"></gallery>
  `
})
export class AppComponent implements OnInit {

  images$: Observable<GalleryItem[]>;

  constructor(private _http: HttpClient){
  }

  ngOnInit() {
    this.images$ = this._http.get('REQUEST_URL').pipe(
      map(res => new ImageItem({ src: res.srcUrl, thumb: res.thumbUrl }))
    );
  }
}
```

### By accessing `GalleryComponent`

Alternatively, The gallery can be accessed using the component reference.

Get the component using `@ViewChild(GalleryComponent)` then add items

```ts
import { Component, OnInit } from '@angular/core';
import { GalleryComponent, ImageItem } from '@ngx-gallery/core';

@Component({
  template: `
    <gallery></gallery>
  `
})
export class AppComponent implements OnInit {

  @ViewChild(GalleryComponent) gallery: GalleryComponent;

  ngOnInit() {
    // Add items individually
    this.gallery.addImage({ src: 'IMAGE_SRC_URL', thumb: 'IMAGE_THUMBNAIL_URL' });

    // Or load a new set of items
    this.gallery.load([
      new ImageItem({ src: 'IMAGE_SRC_URL', thumb: 'IMAGE_THUMBNAIL_URL' }),
      // ... more items
    ]);
  }
}
```

### By accessing `GalleryRef`

Access the gallery from anywhere in your app.

Use the Gallery service to get the `GalleryRef` by id

```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryRef, ImageItem } from '@ngx-gallery/core';

@Component({
  template: `
    <gallery id="myGallery"></gallery>
  `
})
export class AppComponent implements OnInit {

  constructor(private gallery: Gallery){
  }

  ngOnInit() {
    // Get the gallery reference by id, default: 'root'
    const galleryRef = gallery.ref('myGallery');

    // Add items individually
    this.galleryRef.addImage({ src: 'IMAGE_SRC_URL', thumb: 'IMAGE_THUMBNAIL_URL' });

    // Or load a new set of items
    this.galleryRef.load([
      new ImageItem({ src: 'IMAGE_SRC_URL', thumb: 'IMAGE_THUMBNAIL_URL' })
      // ... more items
    ]);
  }
}
```

- For creating custom templates, check [Advanced guide](https://github.com/MurhafSousli/ngx-gallery/wiki/advanced)
- A full list of gallery component inputs can be found in [Gallery API](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-API)
- [Basic Example Demo](https://murhafsousli.github.io/ngx-gallery/#/gallery).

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


