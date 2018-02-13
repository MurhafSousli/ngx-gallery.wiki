<p align="center">
  <img width="150px" src="https://user-images.githubusercontent.com/8130692/36171173-ad0da54c-1112-11e8-85bf-843c5f70efdc.png" style="max-width:100%;">
</p>
<h1 align="center">Angular Gallery v2.0.0 beta</h1>

**Angular Gallery** simplifies the process of creating beautiful galleries for the web and mobile devices.


[![npm](https://img.shields.io/badge/demo-online-ed1c46.svg)](https://angular-gallery.herokuapp.com)
[![npm](https://img.shields.io/npm/v/@ngx-gallery/core.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ng-gallery)
[![Travis branch](https://travis-ci.org/MurhafSousli/@ngx-gallery/core.svg?branch=master)](https://travis-ci.org/MurhafSousli/ng-gallery)
[![npm](https://img.shields.io/npm/dt/@ngx-gallery/core.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ng-gallery)
[![npm](https://img.shields.io/npm/l/express.svg?maxAge=2592000)](/LICENSE)

![image](https://user-images.githubusercontent.com/8130692/35766060-82ee43a4-08e1-11e8-9fd9-f52a9a731ec4.png)


## Installation

### GalleryModule

Creates Gallery component

Install it with npm or yarn

`$ npm install --save @ngx-gallery/core`

or 

`$ yarn add @ngx-gallery/core`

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

- See [Basic Example](https://murhafsousli.github.io/ng-gallery/#/basic).
- See [Mixed Content Example](https://murhafsousli.github.io/ng-gallery/#/mixed).
- See [Lightbox Example](https://murhafsousli.github.io/ng-gallery/#/lightbox).
- See [Advanced Example](https://murhafsousli.github.io/ng-gallery/#/advanced).
- See [Auto-detect Example](https://murhafsousli.github.io/ng-gallery/#/auto-detect).

## Gesture Support (optional)

Gallery Module relies on HammerJS for gestures, make sure it is loaded into the application.

*You can add HammerJS to your application via [npm](https://www.npmjs.com/package/hammerjs), a CDN (such as the [Google CDN](https://developers.google.com/speed/libraries/#hammerjs)), or served directly from your app.*

To install via npm, use the following command:

`$ npm install --save hammer.js`

After installing, import it into your app's root module

```ts
import 'hammerjs';
```

## Issues

If you identify any errors in this module or have an idea for an improvement, please open an [issue](https://github.com/MurhafSousli/ng-gallery/issues). I am excited to see what the community thinks of this project, and I would love your input!

## Author

 **[Murhaf Sousli](http://murhafsousli.com)**

- [github/murhafsousli](https://github.com/MurhafSousli)
- [twitter/murhafsousli](https://twitter.com/MurhafSousli)