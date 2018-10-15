Each carousel item is represented like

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

Loop over an array of items

```html
<carousel>

  <ng-template slideItem ngFor let-item [ngForOf]="items">
      {{item}}
  </ng-template>

</carousel>
```

If you prefer the sugar syntax

```xml
<carousel>

  <ng-container *ngFor="let item of items">
    <ng-template slideItem>
       {{item}}
    </ng-template>
  </ng-container>

</carousel>
```

Add carousel dots and navigation buttons

```xml
<carousel>

  <ng-template slideItem ngFor let-item [ngForOf]="items">
      {{item}}
  </ng-template>

  <carousel-dots></carousel-dots>
  <carousel-nav></carousel-nav>
</carousel>
```