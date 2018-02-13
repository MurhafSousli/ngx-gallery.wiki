![image](https://user-images.githubusercontent.com/8130692/35766087-28db8df8-08e2-11e8-967c-385b96885dca.png)

```ts
import { Component, OnInit } from '@angular/core';
import { Gallery, GalleryRef, ImageItem, VideoItem, YoutubeItem } from '@ngx-gallery/core';

@Component({
  template: '<gallery id="{{galleryId}}"></gallery>'
})
export class AppComponent implements OnInit {

  galleryId = 'mixed';
  galleryRef: GalleryRef = this.gallery.ref(this.galleryId);

  // Assume your data looks like this
  arr = [
    {
      type: 'image',
      src: 'assets/img/img1.jpg',
      thumbSrc: 'assets/img/thumb/img1.jpg'
    },
    {
      type: 'video',
      src:  'http://clips.vorwaerts-gmbh.de/big_buck_bunny.mp4',
      thumbSrc: 'assets/img1.jpg'
    },
    {
      type: 'youtube',
      src: 'GlIzuTQGgzs'   // youtube video id
    }
  ];

  constructor(private gallery: Gallery) { }

  ngOnInit() {
    const switchItem = (item) => {
      switch (item.type) {
        case 'image':
          return new ImageItem(item.src, item.thumbSrc);
        case 'video':
          return new VideoItem(item.src, item.thumbSrc);
        case 'youtube':
          return new YoutubeItem(item.src);
      }
    };
    this.arr.map(item => {
      this.galleryRef.addItem(switchItem(item));
    });
  }
}
```

See [Mixed Content Example](http://localhost:4200/#/mixed).