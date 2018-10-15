

Each carousel item is wrapped inside `<ng-template slideItem>`

```html
<carousel>

  <ng-template slideItem>
      Item 1
  </ng-template>

  <ng-template slideItem>
       Item 2
  </ng-template>

  <ng-template slideItem>
       Item 3
  </ng-template>

</carousel>
```

Use `ngFor` to loop over an array of items

```html
<carousel>

  <ng-template slideItem ngFor let-item [ngForOf]="items">
      {{item}}
  </ng-template>

</carousel>
```

If you prefer the sugar syntax

```html
<carousel>

  <ng-container *ngFor="let item of items">
    <ng-template slideItem>
       {{item}}
    </ng-template>
  </ng-container>

</carousel>
```

Add carousel dots and navigation components

```html
<carousel>

  <ng-template slideItem ngFor let-item [ngForOf]="items">
      {{item}}
  </ng-template>

  <carousel-dots></carousel-dots>
  <carousel-nav></carousel-nav>
</carousel>
```

#### Related

* [Carousel Navigation](https://github.com/MurhafSousli/ngx-gallery/wiki/Carousel-Navigation)
* [Carousel Dots](https://github.com/MurhafSousli/ngx-gallery/wiki/Carousel-Dots)