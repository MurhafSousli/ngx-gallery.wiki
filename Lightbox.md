
## Installation

**NPM**

```bash
npm i ng-gallery @angular/cdk
```

## Usage

#### 1. Import `GalleryModule` and `LightboxModule` in the root module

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

Use `LightboxModule.withConfig({ ... })` to set config that applies on the module and its children

#### 2. Pass the gallery reference id to the lightbox service to open

check the [Lightbox Usage](https://ngx-gallery.netlify.app/#/lightbox).


### Global Configuration

To set global configuration that applies on all lightbox overlays across the app, set the config value using `LIGHTBOX_CONFIG` token

**Example:**

```ts
import { LIGHTBOX_CONFIG } from 'ng-gallery/lightbox';

@NgModule({
  providers: [
    {
      provide: LIGHTBOX_CONFIG,
      useValue: {
        keyboardShortcuts: false
      }
    }
  ]
})
export class AppModule { }
```

And just import `LightboxModule` in the feature module(s)


#### 3. Import the CDK overly-prebuilt CSS file in your global styles

```scss
@import '~@angular/cdk/overlay-prebuilt.css';
```

 > If you are using Angular Material then you don't need to import the CDK overlay prebuilt CSS file
