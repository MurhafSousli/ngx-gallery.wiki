
## Installation

**NPM**

```bash
npm install --save @ngx-gallery/core @ngx-gallery/lightbox @angular/cdk
```

**YARN**

```bash
yarn add @ngx-gallery/core @ngx-gallery/lightbox @angular/cdk
```

## Usage

#### 1. Import `GalleryModule` and `GalleryModule` in the root module

```ts
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { GalleryModule } from  '@ngx-gallery/core';
import { LightboxModule } from  '@ngx-gallery/lightbox';

@NgModule({
 imports: [
    BrowserAnimationsModule,
    GalleryModule,
    LightboxModule
 ]
})
```

Use `LightboxModule.withConfig({ ... })` to set config that applies on the module and its children

#### 2. Pass the gallery reference id to the lightbox service to open

check the [Lightbox Usage](https://github.com/MurhafSousli/ngx-gallery/wiki/Lightbox-Usage) or see it in action in the [Lightbox Example](https://murhafsousli.github.io/ngx-gallery/#/advanced).


## Lazy loading

To set global config that applies on all lightbox overlays across the app, set the config value using `LIGHTBOX_CONFIG` token

**Example:**

```ts
import { LIGHTBOX_CONFIG } from '@ngx-gallery/lightbox';

@NgModule({
  providers: [
    {
      provide: LIGHTBOX_CONFIG,
      useValue: {
        dots: true,
        imageSize: 'cover'
      }
    }
  ]
})
export class AppModule { }
```

And just import `LightboxModule` in the feature module(s)
