## Lightbox Service

| Name                                  | Description                                            |
| ------------------------------------- | ------------------------------------------------------ |
| **setConfig(config: LightboxConfig)** | Set lightbox config                                    |
| **open(index: number)**               | Open lightbox                                          |
| **close()**                           | Close lightbox                                         |
| **opened**                            | Stream that emits when lightbox is opened              |
| **closed**                            | Stream that emits when lightbox is closed              |

### Lightbox Config

| Name                   | Default       | Description                                             |
| ---------------------- |-------------- | ------------------------------------------------------- |
| **backdropClass**      | `g-backdrop`  | Lightbox backdrop class                                 |
| **panelClass**         | `g-overlay`   | Lightbox panel class                                    |
| **hasBackdrop**        | true          | Lightbox hasBackdrop                                    |
| **keyboardShortcuts**  | true          | Navigation keyboard shortcuts `right`, `left`, `escape` |
| **closeIcon**          | svg data      | Set the close button icon, should be a svg data         | 
