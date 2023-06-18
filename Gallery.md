
## Installation

**NPM**

```bash
npm i ng-gallery @angular/cdk
```

## Usage

- For basic usage, see [Gallery Example](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-Usage) | [Basic Example Demo](https://ngx-gallery.netlify.app/#/gallery).
- For adding mutliple items types (image, video, youtube, iframe), see [Mixed Content](https://github.com/MurhafSousli/ngx-gallery/wiki/Mixed-Content-Usage) | [Mixed Content Demo](https://ngx-gallery.netlify.app/#/advanced)
- For custom templates, see the [Advanced Example](https://github.com/MurhafSousli/ngx-gallery/wiki/Advanced-Usage) | [Advanced Example Demo](https://ngx-gallery.netlify.app/#/advanced).

## Set global config

To set global config without loading the library in the root module, use the `GALLERY_CONFIG` token

**Example:**

```ts
import { GALLERY_CONFIG, GalleryConfig } from 'ng-gallery';

bootstrapApplication(AppComponent, {
  providers: [
    {
      provide: GALLERY_CONFIG,
      useValue: {
        autoHeight: true,
        imageSize: 'cover'
      } as GalleryConfig
    }
  ]
})
```

## Mouse Sliding (optional)

The gallery relies on HammerJS to support dragging the slider using the mouse, if you don't want this feature you can skip installing HammerJS.

*You can add HammerJS to your application via [npm](https://www.npmjs.com/package/hammerjs), a CDN (such as the [Google CDN](https://developers.google.com/speed/libraries/#hammerjs)), or served directly from your app.*

To install via npm, use the following command:

**NPM**

```bash
npm i hammerjs
```

After installing, import it in `main.ts`

```ts
import 'hammerjs';
```