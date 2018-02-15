
### Gallery Service

| Name                        | Description                                            |
| --------------------------- | ------------------------------------------------------ |
| **ref(id?)**                | Get `GalleryRef` by id                                 |
| **resetAll()**              | Reset all gallery instances                            |
| **resetAll()**              | Reset all gallery instances                            |
| **destroy(id?)**            | Destroy gallery instance by Id                         |
| **destroyAll()**            | Destroy all galleries instances                        |

### GalleryRef

| Name                                 | Description                                            |
| ------------------------------------ | ------------------------------------------------------ |
| **setConfig(config: GalleryConfig)** | Set gallery config                                     |
| **load(items: GalleryItem[])**       | Load new items and reset the state                     |
| **set(index: number)**               | Set active item                                        |
| **next()**                           | Set next item                                          |
| **prev()**                           | Set prev item                                          |
| **reset()**                          | Reset gallery to initial state                         |
| **initialized()**                    | Stream that emits when gallery is initialized/reset    |
| **indexChanged()**                   | Stream that emits when current index is changed        |
| **itemsChanged()**                   | Stream that emits when loaded items index is changed   |

## Lightbox Service

| Name                                  | Description                                            |
| ------------------------------------- | ------------------------------------------------------ |
| **setConfig(config: LightboxConfig)** | Set lightboxconfig                                     |
| **open(index: number)**               | Open lightbox                                          |
| **close()**                           | Close lightbox                                         |