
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
import { RouterModule } from '@angular/router';
import { GalleryModule } from  '@ngx-gallery/core';
import { LightboxModule } from  '@ngx-gallery/lightbox';

@NgModule({
 imports: [
    BrowserAnimationsModule,
    RouterModule.forRoot([...]),
    GalleryModule.forRoot(galleryConfig?),
    LightboxModule.forRoot(lightboxConfig?)
 ]
})
```

#### 2. Import gallery styles `src/styles.scss`

```scss
@import '~@ngx-gallery/core/styles/scss/gallery';
@import '~@ngx-gallery/core/styles/scss/lightbox';
```

#### 3. Pass the gallery reference id to the lightbox service to open

check the [Lightbox Usage](https://github.com/MurhafSousli/ngx-gallery/wiki/Lightbox-Usage) or see it in action in the [Lightbox Example](https://murhafsousli.github.io/ngx-gallery/#/advanced).
