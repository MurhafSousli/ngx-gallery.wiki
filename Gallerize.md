## Overview

The `gallerize` directive is used to create lightbox gallery from image elements or gallery components.

**Gallerize** has 2 modes:

 - If used on `HTMLElement`, it detects the images and hooks their clicks to the lightbox.
 - If used on `<gallery>`, it hooks the images click to the lightbox.

## Installation

**NPM**

```bash
npm install --save @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk
```

**YARN**

```bash
yarn add @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk
```

## Usage

#### 1. Import `GalleryModule` in the root module

```ts
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { GalleryModule } from  '@ngx-gallery/core';
import { LightboxModule } from  '@ngx-gallery/lightbox';
import { GallerizeModule } from  '@ngx-gallery/gallerize';

@NgModule({
 imports: [
    BrowserAnimationsModule,
    GalleryModule.forRoot(galleryConfig?),
    GalleryLightbox.forRoot(lightboxConfig?),
    GallerizeModule
 ]
})
```

#### 2. Import gallery styles `src/styles.scss`

```scss
@import '~@ngx-gallery/core/styles/gallery';
@import '~@ngx-gallery/core/styles/lightbox';
```

#### 3. Add `[gallerize]` on images container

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

**Gallerize** is also compatible with the `<gallery>` component, if you want to trigger the lightbox on a gallery item's click, just add `gallerize` on your gallery component.

```html
<gallery gallerize [items]="cameraImages"></gallery>
```

See [Auto-detect Example](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallerize-directive)
