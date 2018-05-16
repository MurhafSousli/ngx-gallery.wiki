In order to open the lightbox, a gallery reference should be created and loaded with images.

#### 1. [Create gallery items](https://github.com/MurhafSousli/ngx-gallery/wiki/Create-gallery-items)

#### 2. Get a [GalleryRef](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-API/_edit#galleryref) instance from the [Gallery](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-API#gallery-service) service

#### 3. Load the items into that instance

#### 4. Use the lightbox service to open the gallery

**Example:**
 
```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryItem } from '@ngx-gallery/core';
import { Lightbox } from '@ngx-gallery/lightbox';

@Component({
  template: `
    <div class="grid">
      <div class="grid-item" 
           *ngFor="let item of items; let i = index" 
           (click)="openLightbox(i)">
        <img [src]="item.data.thumbnail">
      </div>
    </div>
  `
})
export class AppComponent implements OnInit {

  // Array of the gallery items
  items: GalleryItem[];

  constructor(public lightbox: Lightbox, public gallery: Gallery) { }

  ngOnInit() {
    // loads items into a gallery instance named 'lightbox'
    this.gallery.ref('lightbox').load(items);
  }

  openLightbox(index: number) {
    // opens the gallery instance into the lightbox 'lightbox'
    this.lightbox.open(index, 'lightbox');
  }
}
```

See [Lightbox Example](https://murhafsousli.github.io/ngx-gallery/#/lightbox), [Stackblitz](https://stackblitz.com/edit/ngx-gallery?file=app%2Fapp.component.ts)

**Lightbox screenshot:**

![image](https://user-images.githubusercontent.com/8130692/35766108-8c9c9846-08e2-11e8-9c01-6b3ac30cb064.png)

### For fullscreen mode

By default fullscreen is obtained on small size screen (mobile) but you can set it as default for all screen sizes

Example:

```ts
GalleryModule.forRoot()
LightboxModule.forRoot({
  panelClass: 'fullscreen'
})
```

Or straight within the open function

```ts
openLightbox() {
  this.lightbox.open(0, 'lightbox', {
    panelClass: 'fullscreen'
  });
}
```


Moreover, There is a directive `[gallerize]` that you can use to add the images from your template automatically to the lightbox, however, it will use the same image for the thumbnail. check [auto-detect example](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallerize-directive)
