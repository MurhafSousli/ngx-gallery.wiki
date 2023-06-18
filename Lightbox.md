## Installation

**NPM**

```bash
npm i ng-gallery @angular/cdk
```

## Usage

- Import the CDK overlay-prebuilt CSS file in your global styles.

```css
@import '~@angular/cdk/overlay-prebuilt.css';
```

 > If you're already using Material, you can skip importing the prebuilt overlay styles.

- See [Lightbox Usage](https://ngx-gallery.netlify.app/#/lightbox) and [Gallerize Usage](https://ngx-gallery.netlify.app/#/gallerize).



### Global Configuration

To set global configuration that applies on all lightbox overlays across the app, set the config value using `LIGHTBOX_CONFIG` token

**Example:**

```ts
import { LIGHTBOX_CONFIG, LightboxConfig } from 'ng-gallery/lightbox';

bootstrapApplication(AppComponent, {
  providers: [
    {
      provide: LIGHTBOX_CONFIG,
      useValue: {
        keyboardShortcuts: false,
        exitAnimationTime: 1000
      } as LightboxConfig
    }
  ]
})
```