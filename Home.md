<p align="center">
  <img height="150px" width="150px" src="https://rawgit.com/MurhafSousli/ng-gallery/master/src/assets/logo.svg" style="max-width:100%;">
</p>
<h1 align="center">Angular Gallery</h1>

**Angular Gallery** simplifies the process of creating beautiful galleries for the web and mobile devices.


[![npm](https://img.shields.io/badge/demo-online-ed1c46.svg)](https://murhafsousli.github.io/ng-gallery/)
[![npm](https://img.shields.io/npm/v/ng-gallery.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ng-gallery)
[![Travis branch](https://travis-ci.org/MurhafSousli/ng-gallery.svg?branch=master)](https://travis-ci.org/MurhafSousli/ng-gallery)
[![npm](https://img.shields.io/npm/dt/ng-gallery.svg?maxAge=2592000?style=plastic)](https://www.npmjs.com/package/ng-gallery)
[![npm](https://img.shields.io/npm/l/express.svg?maxAge=2592000)](/LICENSE)

![image](https://user-images.githubusercontent.com/8130692/35766060-82ee43a4-08e1-11e8-9fd9-f52a9a731ec4.png)


## Installation

Install it with npm

`$ npm install --save @angular/cdk @ngx-gallery/core`

This plugin depends on Angular CDK for the lightbox feature, you don't need to import anything from the CDK, just make sure that it is installed in the project.

### SystemJS

If you are using SystemJS, you should also adjust your configuration to point to the UMD bundle.

In your systemjs config file, `map` needs to tell the System loader where to look for `cdk` and `ng-gallery`:

```js
map: {
  '@angular/cdk': 'node_modules/@angular/cdk/bundles/cdk.umd.js',
  '@angular/cdk/bidi': 'node_modules/@angular/cdk/bundles/cdk-bidi.umd.js',
  '@angular/cdk/coercion': 'node_modules/@angular/cdk/bundles/cdk-coercion.umd.js',
  '@angular/cdk/keycodes': 'node_modules/@angular/cdk/bundles/cdk-keycodes.umd.js',
  '@angular/cdk/platform': 'node_modules/@angular/cdk/bundles/cdk-platform.umd.js',
  '@angular/cdk/portal': 'node_modules/@angular/cdk/bundles/cdk-portal.umd.js',
  '@angular/cdk/overlay': 'node_modules/@angular/cdk/bundles/cdk-overlay.umd.js',
  '@angular/cdk/scrolling': 'node_modules/@angular/cdk/bundles/cdk-scrolling.umd.js',
  '@ngx-gallery/core': 'node_modules/@ngx-gallery/core/bundles/ngx-gallery-core.umd.js',
}
```

## Usage

#### 1. Import `GalleryModule` in the root module

```ts
import { BrowserAnimationsModule } from  '@angular/platform-browser/animations';
import { GalleryModule } from 'ng-gallery';

@NgModule({
 imports: [
    // ...
    BrowserAnimationsModule,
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