![image](https://user-images.githubusercontent.com/8130692/42197362-16de0544-7e8b-11e8-91d4-5aec78edb321.png)
 
The usage of the lightbox is pretty straight forward

1. Get a gallery ref and load some items in it
2. Display the items in the template
2. Use the lightbox service `lightbox.open(index)` to open it on image click

```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryItem } from '@ngx-gallery/core';

@Component({
  template: `
    <div class="grid">
      <div class="grid-item" 
           *ngFor="let item of items; let i = index"
           [lightbox]="i" [gallery]="galleryId">

        <img [src]="item.data.thumbnail">

      </div>
    </div>
  `
})
export class AppComponent implements OnInit {

  galleryId = 'myLightbox';
  items: GalleryItem[];

  constructor(public gallery: Gallery, public lightbox: Lightbox) { }

  ngOnInit() {
    // Load items into gallery
    const galleryRef = this.gallery.ref(this.galleryId);
    galleryRef.load(this.items);
  }
}
```

See [Lightbox Example](https://murhafsousli.github.io/ngx-gallery/#/lightbox), [Stackblitz](https://stackblitz.com/edit/ngx-gallery?file=app%2Fapp.component.ts)

### For fullscreen mode

By default fullscreen is obtained on small size screen (mobile) but you can set it as default for all screen sizes

**Example:**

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
