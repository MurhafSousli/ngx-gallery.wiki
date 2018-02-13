## Gallerize Usage

1. Make sure `@ngx-gallery/core @ngx-gallery/lightbox @angular/cdk` are installed

2. Install it with npm or yarn

`$ npm install --save @ngx-gallery/gallerize` 

or

`$ yarn add @angular/gallerize`

3. Import the module

```ts
import { BrowserAnimationsModule } from  '@angular/platform-browser/animations';
import { GalleryModule } from '@ngx-gallery/core';
import { LightboxModule} from '@ngx-gallery/lightbox';
import { GallerizeModule } from '@ngx-gallery/gallerize';

@NgModule({
 imports: [
    // ...
    BrowserAnimationsModule,
    GalleryModule.forRoot(galleryConfig?),
    LightboxModule.forRoot(lightboxConfig?),
    GallerizeModule
 ]
})
```

4. In your component template

```html
<div class="container" gallerize>
   <img src="https://preview.ibb.co/jrsA6R/img12.jpg">
   <img src="https://preview.ibb.co/kPE1D6/clouds.jpg">
   <img src="https://preview.ibb.co/mwsA6R/img7.jpg">
   <img src="https://preview.ibb.co/kZGsLm/img8.jpg">
</div>
```

Now when the image click will open it in the gallery lightbox