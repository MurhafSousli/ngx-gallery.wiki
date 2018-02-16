There are 4 predefined templates to create gallery items

* ImageItem(src: string, thumbSrc: string)
* VideoItem(src: string, thumbSrc: string)
* IframeItem(src: string)
* YoutubeItem(videoId: string)  //it takes care of the thumbnail for you

**example:**
```
const galleryItem: GalleryItem = new ImageItem(src, thumbSrc);
```

For custom template, you can define yours see [how to create custom template](https://github.com/MurhafSousli/ngx-gallery/wiki/Custom-gallery-item-template)

You can also define custom template for the thumbnails

```ts
const galleryItem: GalleryItem = {
   component: CustomImageItem,
   thumbComponent: CustomThumbnailComponent,
   data: {
    src: '',
    thumbSrc: '',
    // any other properties you would like to add
   }
}
```

Load the items into a gallery

```ts
const items: GalleryItem[] = [
  ImageItem('assets/img/pic1.jpg', 'assets/img/pic1-thumb.jpg'),
  ImageItem('assets/img/pic2.jpg', 'assets/img/pic2-thumb.jpg'),
  VideoItem('assets/img/video.mp4', 'assets/img/video-thumb.jpg')
]

conts galleryRef = this.gallery.ref('myGalleryId')l
galleryRef .load(items);

// or you can add them individually

const item: GalleryItem = ImageItem('assets/img/pic1.jpg', 'assets/img/pic1-thumb.jpg');
galleryRef.add(item);
```