## Overview

The directive `gallerize` is used to create lightbox gallery from image elements or gallery components.

**Gallerize** has 2 modes:

 - If used on `HTMLElement`, it detects the images and hooks their clicks to the lightbox.
 - If used on `<gallery>`, it hooks the images click to the lightbox.

## Installation

**NPM**

```bash
npm i -S @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk
```

**YARN**

```bash
yarn add @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk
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

#### 2. Add `[gallerize]` on images container

##### Auto-detect images

There are use cases when images are received as HTML format, this directive takes the headache of fetching the src paths for you and connect them automatically to the lightbox.

```html
<div class="container" gallerize>
  <img *ngFor="let srcPath of images" src="{{srcPath}}">
</div>
```

> By default, Gallerize will process all img elements, but you can limit that to elements with a specific selector.

#### Selector example

Detect background images of elements with selector `.gallery-img`

```html
<div class="container" gallerize selector=".gallery-img">
  <div *ngFor="let srcPath of images" class="gallery-img" [style.backgroundImage]="'url(' + srcPath + ')'"></div>
</div>
```

See [Gallerize Usage](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallerize-directive)
