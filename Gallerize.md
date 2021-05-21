## Overview

The directive `gallerize` is used to create lightbox gallery from image elements or gallery components.

**Gallerize** has 2 modes:

 - If used on `HTMLElement`, it detects the images and hooks their clicks to the lightbox.
 - If used on `<gallery>`, it hooks the images click to the lightbox.

## Usage

#### 1. Import `GalleryModule`, `LightboxModule` and `GallerizeModule`

```ts
import { GalleryModule } from  'ng-gallery';
import { LightboxModule } from  'ng-gallery/lightbox';

@NgModule({
 imports: [
    GalleryModule,
    LightboxModule
 ]
})
```

**Example:**

```html
<div class="container" gallerize>
  <img *ngFor="let srcPath of images" src="{{srcPath}}">
</div>
```

See [Gallerize Examples](https://ngx-gallery.netlify.app/#/gallerize)

#### 2. Import the CDK overly-prebuilt CSS file in your global styles

```scss
@import '~@angular/cdk/overlay-prebuilt.css';
```

 > If you are using Angular Material then you don't need to import the CDK overlay prebuilt CSS file