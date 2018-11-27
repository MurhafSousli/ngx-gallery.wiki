## Overview

The directive `gallerize` is used to create lightbox gallery from image elements or gallery components.

**Gallerize** has 2 modes:

 - If used on `HTMLElement`, it detects the images and hooks their clicks to the lightbox.
 - If used on `<gallery>`, it hooks the images click to the lightbox.

## Installation

**NPM**

```bash
npm i -S @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk @angular/animations
```

**YARN**

```bash
yarn add @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk @angular/animations
```

## Usage

#### 1. Import `GalleryModule`, `LightboxModule` and `GallerizeModule`

```ts
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { GalleryModule } from  '@ngx-gallery/core';
import { LightboxModule } from  '@ngx-gallery/lightbox';
import { GallerizeModule } from  '@ngx-gallery/gallerize';

@NgModule({
 imports: [
    BrowserAnimationsModule,
    GalleryModule,
    GalleryLightbox,
    GallerizeModule
 ]
})
```

**Example:**

```html
<div class="container" gallerize>
  <img *ngFor="let srcPath of images" src="{{srcPath}}">
</div>
```

See [Gallerize Examples](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallerize-Examples)
