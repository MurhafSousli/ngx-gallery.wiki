
## Installation

**NPM**

```bash
npm install --save @ngx-gallery/core
```

**YARN**

```bash
yarn add @ngx-gallery/core
```

## Usage

#### 1. Import `GalleryModule` in the root module

```ts
import { GalleryModule } from '@ngx-gallery/core';

@NgModule({
 imports: [
    // ...
    GalleryModule.forRoot(config?)
 ]
})
```

#### 2. Import gallery styles `src/styles.scss`

```scss
@import '~@ngx-gallery/core/styles/gallery';
```

#### 3. Load items into the gallery

- See [Basic Example Wiki](https://github.com/MurhafSousli/ngx-gallery/wiki/Basic-Usage) | [Basic Example Demo](https://murhafsousli.github.io/ngx-gallery/#/basic).
- See [Mixed Content Example Wiki](https://github.com/MurhafSousli/ngx-gallery/wiki/Mixed-Content-Usage) | [Mixed Content Example Demo](https://murhafsousli.github.io/ngx-gallery/#/mixed).
- See [Advanced Example Wiki](https://github.com/MurhafSousli/ngx-gallery/wiki/Advanced-Usage) | [Advanced Example Demo](https://murhafsousli.github.io/ngx-gallery/#/advanced).

## Gesture Support (optional)

Gallery Module relies on HammerJS for gestures, make sure it is loaded into the application.

*You can add HammerJS to your application via [npm](https://www.npmjs.com/package/hammerjs), a CDN (such as the [Google CDN](https://developers.google.com/speed/libraries/#hammerjs)), or served directly from your app.*

To install via npm, use the following command:

**NPM**

```bash
npm install --save hammer.js
```

**YARN**

```bash
yarn add hammer.js
```

After installing, import it into your app's root module

```ts
import 'hammerjs';
```