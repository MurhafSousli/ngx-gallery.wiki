
## Installation

**NPM**

`$ npm install --save @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk`

**YARN**

`$ yarn add @ngx-gallery/core @ngx-gallery/lightbox @ngx-gallery/gallerize @angular/cdk`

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
    GallerizeLightbox
 ]
})
```

#### 2. Import gallery styles `src/styles.scss`

```scss
@import '~@ngx-gallery/core/styles/gallery';
@import '~@ngx-gallery/core/styles/lightbox';
```

#### 3. Add `[gallerize]` on images container

```html
<div class="grid" gallerize innerHtml="{{htmlThatHasImages}}"></div>
<!-- OR -->
<div class="grid" gallerize="galleryId" forClass="lightbox-img">
  <img class="lightbox-img" *ngFor="let item of items" src="{{item.src}}">
</div>
```
See [Auto-detect Example](https://github.com/MurhafSousli/ngx-gallery/wiki/Gallerize-directive)