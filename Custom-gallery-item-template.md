Each gallery item consists of 2 component and a data property that looks like this

```ts
Interface GalleryItem {
  component: Component<T>;
  thumbComponent: Component<T>;
  data: any;
}
```

In this example will use a custom component that is very similar to the default image template but has a click event

### 1. Create a custom component
```ts
import { ChangeDetectionStrategy, Component, Input, HostListener } from '@angular/core';
import { GalleryItemComponent } from '@ngx-gallery/core';

@Component({
  selector: 'custom-image-item',
  changeDetection: ChangeDetectionStrategy.OnPush,
  preserveWhitespaces: false,
  template: `
    <div [lazyImage]="data?.src" (loading)="loading = $event"></div>
    <i class="g-loading" *ngIf="loading"></i>
  `,
  styles: [`
    :host {
      position: relative;
      display: block;
      width: 100%;
      height: 100%;
    }
    div {
      background-position: center center;
      background-size: cover;
      width: 100%;
      height: 100%;
    }
  `],
})
export class CustomImageItemComponent implements GalleryItemComponent {
  loading: boolean;

  // gallery item data
  @Input() data: any;

  // Image click event
  @HostListener('click', ['$event']) onClick() {
     // do something
     this.myService.DoSomething();
  }
  constructor(private myService: MyService) {
  }
}
```
### 2. Add it to the `entryComponents` and `declarations` in the parent module

in parent module, add it to `declarations` and `entryComponents`

```ts
import { CustomImageItemComponent } from 'PATH_TO_CUSTOM_COMPONENT';

@NgModule({
  imports: [
    // ...
  ],
  declarations: [
   // ...
    CustomImageItemComponent,
  ],
  entryComponents: [
    CustomImageItemComponent
  ]
})
export class ParentModule { }
```

### 3. Create `CustomImageItem` class to ease the creation of your custom gallery items (Optional)

```ts
import { GalleryItem } from '@ngx-gallery/core';
import { CustomImageItemComponent } from 'PATH_TO_CUSTOM_COMPONENT';

export class CustomImageItem implements GalleryItem {
  public component = CustomImageItemComponent;  // <= here is your custom template
  public thumbComponent = ThumbnailItemComponent;  // <= you can also do the same for the thumbnails
  public data: any;

  constructor(src: string, thumb?: string) {
    this.data = {
      src: src,
      thumbSrc: thumb
    };
  }
}
```
### 4. Create new items using your new custom component

Now in your parent component, you can use it like

```ts
import { CustomImageItem } from 'PATH_TO_CUSTOM_IMAGE_CLASS';

@Component({
  template: `<gallery [items]="images"></gallery>`
})
export class ParentComponent implements OnInit {
  images: GalleryItem[];

  ngOnInit() {
    this.images = [
      new CustomImageItem('SRC_PATH', 'SRC_THUMB'),
      new CustomImageItem('SRC_PATH', 'SRC_THUMB'),
      new CustomImageItem('SRC_PATH', 'SRC_THUMB'),
       // ...
    ];
  }
```