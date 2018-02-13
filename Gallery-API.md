
### Gallery Service

| Name                        | Description                                            |
| --------------------------- | ------------------------------------------------------ |
| **ref(id?)**                | Get `GalleryRef` by id                                 |
| **resetAll()**              | Reset all gallery instances                            |
| **destroy(id?)**            | Destroy gallery instance by Id                         |
| **destroyAll()**            | Destroy all galleries instances                        |

### GalleryRef

| Name                        | Description                                            |
| --------------------------- | ------------------------------------------------------ |
| **setConfig(config)**       | Set gallery config                                     |
| **load(items)**             | Load new items and reset the state                     |
| **set(index)**              | Set active item                                        |
| **next()**                  | Set next item                                          |
| **prev()**                  | Set prev item                                          |
| **open(index?)**            | Open gallery lightbox                                  |
| **close()**                 | Close gallery lightbox                                 |
| **reset()**                 | Reset gallery to initial state                         |
| **initialized()**           | Stream that emits when gallery is initialized/reset    |
| **indexChanged()**          | Stream that emits when current index is changed        |
| **itemsChanged()**          | Stream that emits when loaded items index is changed   |