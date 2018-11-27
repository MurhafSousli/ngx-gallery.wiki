
## Installation

**NPM**

```bash
npm i -S @ngx-gallery/core @angular/animations
```

**YARN**

```bash
yarn add @ngx-gallery/core @angular/animations
```

## Usage

#### 1. Import `GalleryModule`

```ts
import { GalleryModule } from '@ngx-gallery/core';

@NgModule({
 imports: [
    // ...
    GalleryModule
 ]
})
```

Use `GalleryModule.withConfig({ ... })` to set config that applies on the module and its children.

#### 2. Load items into the gallery

- For basic usage, see [Gallery Example](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallery-Usage) | [Basic Example Demo](https://murhafsousli.github.io/ngx-gallery/#/gallery).
- For adding mutliple items types (image, video, youtube, iframe), see [Mixed Content](https://github.com/MurhafSousli/ngx-gallery/wiki/Mixed-Content-Usage) | [Mixed Content Demo](https://murhafsousli.github.io/ngx-gallery/#/advanced)
- For custom templates, see the [Advanced Example](https://github.com/MurhafSousli/ngx-gallery/wiki/Advanced-Usage) | [Advanced Example Demo](https://murhafsousli.github.io/ngx-gallery/#/advanced).

## Set global config

To set global config without loading the library in the root module, use the `GALLERY_CONFIG` token

**Example:**

```ts
import { GALLERY_CONFIG } from '@ngx-gallery/core';

@NgModule({
  providers: [
    {
      provide: GALLERY_CONFIG,
      useValue: {
        dots: true,
        imageSize: 'cover'
      }
    }
  ]
})
export class AppModule { }
```

And just import `GalleryModule` in the feature module(s) 

## Gesture Support (optional)

Gallery Module relies on HammerJS for gestures, make sure it is loaded into the application.

*You can add HammerJS to your application via [npm](https://www.npmjs.com/package/hammerjs), a CDN (such as the [Google CDN](https://developers.google.com/speed/libraries/#hammerjs)), or served directly from your app.*

To install via npm, use the following command:

**NPM**

```bash
npm i -S hammer.js
```

**YARN**

```bash
yarn add hammer.js
```

After installing, import it into your app's root module

```ts
import 'hammerjs';
```