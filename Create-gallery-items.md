There are 4 predefined templates to create gallery items

* **ImageItem**(src: string, thumb?: string)
* **VideoItem**(src: string, thumb?: string, poster?: string)
* **IframeItem**(src: string)
* **YoutubeItem**(videoId: string)

**example:**
```
const galleryItem: GalleryItem = new ImageItem(src, thumb);
```

For custom template, you can define yours see [how to create custom template](https://github.com/MurhafSousli/ngx-gallery/wiki/Custom-gallery-item-template)

You can also define custom template for the thumbnails

```ts
const galleryItem: GalleryItem = {
   component: CustomImageItem,
   thumbComponent: CustomThumbnailComponent,
   data: {
     src: '',
     thumb: '',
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