### GalleryRef

| Name                                           | Description                                            |
| ---------------------------------------------- | ------------------------------------------------------ |
| **setConfig(config: GalleryConfig)**           | Set gallery config                                     |
| **load(items)**                                | Load new items and reset the state                     |
| **add(item, active?)**                         | Add a new item to the gallery                          |
| **addImage(data, active?)**                    | Add an image item to the gallery                       |
| **addVideo(data, active?)**                    | Add a video item to the gallery                        |
| **addYoutube(data, active?)**                  | Add a youtube item to the gallery                      |
| **addIframe(data, active?)**                   | Add an iframe item to the gallery                      |
| **remove(index)**                              | Remove an existing item by index                       |
| **set(index)**                                 | Set active item                                        |
| **next()**                                     | Set next item                                          |
| **prev()**                                     | Set prev item                                          |
| **reset()**                                    | Reset gallery to initial state                         |
| **state$**                                     | Stream that emits when gallery state changes           |
| **config$**                                    | Stream that emits when gallery config changes          |
| **initialized**                                | Stream that emits when gallery is initialized/reset    |
| **initialized**                                | Stream that emits when gallery is initialized/reset    |
| **indexChanged**                               | Stream that emits when current index is changed        |
| **itemsChanged**                               | Stream that emits when loaded items index is changed   |
| **itemClick**                                  | Stream that emits when an item is clicked              |
| **thumbClick**                                 | Stream that emits when a thumbnail is clicked          |

### Gallery Service

| Name                        | Description                                            |
| --------------------------- | ------------------------------------------------------ |
| **ref(id?)**                | Get `GalleryRef` by id                                 |
| **hasRef(id?)**             | Check if a reference exists                            |
| **resetAll()**              | Reset all gallery instances                            |
| **destroy(id?)**            | Destroy gallery instance by Id                         |
| **destroyAll()**            | Destroy all galleries instances                        |
