### Gallery Component

| Name                       | Default       | Description                                             |
| -------------------------- |-------------- | ------------------------------------------------------- |
| **[items]**                | null          | Load items array `GalleryItem[]`                        |
| **[gestures]**             | true          | Use touch events (require hammer.js)                    |
| **[loop]**                 | false         | loop for `next()` and `prev()` functions                |
| **[panSensitivity]**       | 25            | Sliding sensitivity                                     |
| **[slidingDirection]**     | `horizontal`  | Set sliding direction `horizontal`, `vertical`          |
| **[zoomOut]**              | 0             | Zoom out of the main slider                             |
| **[nav]**                  | true          | Show navigation buttons                                 |
| **[counter]**              | true          | Show counter                                            |
| **[dots]**                 | false         | Show dots navigation                                    |
| **[thumb]**                | true          | Show thumbnails navigation                              |
| **[thumbWidth]**           | 120           | Thumbnail width                                         |
| **[thumbHeight]**          | 90            | Thumbnail height                                        |
| **[thumbPosition]**        | `bottom`      | Thumbnails position `top`, `left`, `right`, `bottom`    |
| **[disableThumb]**         | false         | Disable Thumbnails clicks                               |
| **(indexChange)**          |               | Stream that emits when current index is changed         |
| **(itemsChange)**          |               | Stream that emits when loaded items index is changed    |
| **load(items)**            |               | Load new items and reset the state                      |
| **add(item, active?)**     |               | Add new item to the gallery                             |
| **remove(index)**          |               | Remove existing item by index                           |
| **set(index: number)**     |               | Set active item                                         |
| **next()**                 |               | Set next item                                           |
| **prev()**                 |               | Set prev item                                           |
| **reset()**                |               | Reset gallery to initial state                          |

### Gallery Service

| Name                        | Description                                            |
| --------------------------- | ------------------------------------------------------ |
| **ref(id?)**                | Get `GalleryRef` by id                                 |
| **resetAll()**              | Reset all gallery instances                            |
| **resetAll()**              | Reset all gallery instances                            |
| **destroy(id?)**            | Destroy gallery instance by Id                         |
| **destroyAll()**            | Destroy all galleries instances                        |

### GalleryRef


  load(items: GalleryItem[]) {
    this.galleryRef.load(items);
  }

  addItem(item: GalleryItem, active?: boolean) {
    this.galleryRef.addItem(item, active);
  }

  removeItem(i: number) {
    this.galleryRef.removeItem(i);
  }


| Name                                           | Description                                            |
| ---------------------------------------------- | ------------------------------------------------------ |
| **setConfig(config: GalleryConfig)**           | Set gallery config                                     |
| **load(items: GalleryItem[])**                 | Load new items and reset the state                     |
| **add(item: GalleryItem, active?: boolean)**   | Add new item to the gallery                            |
| **remove(index: number)**                      | Remove existing item by index                          |
| **set(index: number)**                         | Set active item                                        |
| **next()**                                     | Set next item                                          |
| **prev()**                                     | Set prev item                                          |
| **reset()**                                    | Reset gallery to initial state                         |
| **initialized()**                              | Stream that emits when gallery is initialized/reset    |
| **indexChanged()**                             | Stream that emits when current index is changed        |
| **itemsChanged()**                             | Stream that emits when loaded items index is changed   |

## Lightbox Service

| Name                                  | Description                                            |
| ------------------------------------- | ------------------------------------------------------ |
| **setConfig(config: LightboxConfig)** | Set lightboxconfig                                     |
| **open(index: number)**               | Open lightbox                                          |
| **close()**                           | Close lightbox                                         |