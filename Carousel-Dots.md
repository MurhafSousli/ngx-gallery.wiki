To add the navigation dots on a carousel, use the component `<carousel-dots>` inside the `<carousel>` component

**Example:**

```html
<carousel>
  <ng-template slideItem ngFor let-item [ngForOf]="items">
      ...
  </ng-template>

  <carousel-dots></carousel-dots>
</carousel>
```

### Dots events

```html
<carousel>
   ...
  <carousel-dots (dotClick)="onDotClick($event)"></carousel-dots>
</carousel>
```


#### Related

* [Carousel](https://github.com/MurhafSousli/ngx-gallery/wiki/Carousel)
* [Carousel Navigation](https://github.com/MurhafSousli/ngx-gallery/wiki/Carousel-Navigation)