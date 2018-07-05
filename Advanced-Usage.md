![image](https://user-images.githubusercontent.com/8130692/42195915-ef65cdfa-7e83-11e8-8e06-700126f4b11c.png)

The gallery supports the ability for items and thumbnails to extend their templates. To do so, you have to define your custom template, then the content can be provided as an `<ng-template>`

Use `[itemTemplate]` for items and `[thumbTemplate]` for thumbnails.

### Passing in data to a custom template

When using a custom template, additional context data can be used to render the data as needed.

**Available data**: `let-index="index"`, `let-type="type"`, `let-data="data"` and `let-currIndex="currIndex"`

**Template**

```html
<gallery id="mixedExample" 
         [thumbTemplate]="thumbTemplate"
         [itemTemplate]="itemTemplate"></gallery>

<!-- Add custom template to thumbnails -->

<ng-template #thumbTemplate let-type="type">
  <span *ngIf="type === 'youtube'" class="item-type">
    <fa-icon [icon]="youtubeIcon" size="lg"></fa-icon>
  </span>
  <span *ngIf="type === 'video'" class="item-type">
    <fa-icon [icon]="videoIcon" size="lg"></fa-icon>
  </span>
</ng-template>

<!-- Add custom template to image items -->

<ng-template #itemTemplate
             let-index="index"
             let-type="type"
             let-data="data"
             let-currIndex="currIndex">
  <span *ngIf="type === 'image' && index === currIndex" 
        [@slideAnimation] 
        class="item-text">
    {{data?.title}}
  </span>
</ng-template>
```

**Code**

```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryRef } from '@ngx-gallery/core';

@Component({...})
export class AppComponent implements OnInit {

  galleryId = 'mixedExample';

  constructor(private gallery: Gallery) { }

  ngOnInit() {
    const galleryRef: GalleryRef = this.gallery.ref(this.galleryId);

    galleryRef.addImage({
      src: 'IMAGE_URL',
      thumb: '(OPTIONAL)IMAGE_THUMBNAIL_URL',
      title: 'Some title'
    });

    galleryRef.addVideo({
      src: 'VIDEO_URL',
      thumb: '(OPTIONAL)VIDEO_THUMBNAIL_URL',
      poster: '(OPTIONAL)VIDEO_POSTER_URL'
    });

    galleryRef.addYoutube({
      src: 'VIDEO_ID'
    });

    galleryRef.addIframe({
      src: 'IFRAME_URL',
      thumb: '(OPTIONAL)IMAGE_THUMBNAIL_URL'
    });
  }
}
```

If you don't want to extend the image template and instead create a custom template from scratch, check this [stackblitz](https://stackblitz.com/edit/ngx-gallery-2xt5wc?file=src%2Fapp%2Fapp.component.html)