
## Installation

**NPM**

`$ npm install --save @ngx-gallery/core @ngx-gallery/lightbox @angular/cdk`

**YARN**

`$ yarn add @ngx-gallery/core @ngx-gallery/lightbox @angular/cdk`

## Usage

#### 1. Import `GalleryModule` in the root module

```ts
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { GalleryModule } from  '@ngx-gallery/core';
import { GalleryLightbox } from  '@ngx-gallery/lightbox';

@NgModule({
 imports: [
    BrowserAnimationsModule,
    GalleryModule.forRoot(galleryConfig?),
    GalleryLightbox.forRoot(lightboxConfig?)
 ]
})
```

#### 2. Import gallery styles `src/styles.scss`

```scss
@import '~@ngx-gallery/core/styles/gallery';
@import '~@ngx-gallery/core/styles/lightbox';
```

#### 3. Load items into the gallery, See [Lightbox Example](https://murhafsousli.github.io/ngx-gallery/#/advanced).
