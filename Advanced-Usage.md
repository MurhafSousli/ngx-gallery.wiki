![image](https://user-images.githubusercontent.com/8130692/35766121-d44c4344-08e2-11e8-955a-8f33501a4073.png)

```ts 
import { Component, OnInit } from '@angular/core';
import { GalleryItem } from '@ngx-gallery/core';

import { SlideOneComponent } from './steps/slide-one';
import { SlideTwoComponent } from './steps/slide-two';
import { SlideThreeComponent } from './steps/slide-three';
import { TabComponent } from './steps/tab';

@Component({
  template: `
    <gallery id="slides"
             [items]="slides"
             [gestures]="false"
             [nav]="false"
             [counter]="false"
             [thumbPosition]="'top'"
             [thumbWidth]="200"
             [disableThumb]="true">
    </gallery>
  `
})

export class AdvancedExampleComponent implements OnInit {

  slides: GalleryItem[];

  ngOnInit() {
    this.slides = [
      {
        component: SlideOneComponent,
        thumbComponent: TabComponent,
        data: {
          index: 1,
          title: 'Identity',
          subtitle: 'Personal info!'
        }
      },
      {
        component: SlideTwoComponent,
        thumbComponent: TabComponent,
        data: {
          index: 2,
          title: 'Travel',
          subtitle: 'Which Suits You Best?'
        }
      },
      {
        component: SlideThreeComponent,
        thumbComponent: TabComponent,
        data: {
          index: 3,
          title: 'Summary',
          subtitle: 'Get lottery code!'
        }
      }
    ];
  }
}
```

See [How to create custom component template](https://github.com/MurhafSousli/ngx-gallery/wiki/Custom-gallery-item-template)

See [Advanced Example Demo](https://murhafsousli.github.io/ngx-gallery/#/advanced).


![image](https://user-images.githubusercontent.com/8130692/35766128-fe3accc0-08e2-11e8-98ba-3fcb07846b8d.png)