In version 11.0.0 and above, a custom set of directives were added to the package to make it easy to customize different gallery templates.

The directives are: `*galleryItemDef`, `*galleryImageDef`, `*galleryThumbDef`, `*galleryBoxDef`

### GalleryItemDef

`GalleryItemDef`: overrides gallery item template, useful if you want create your own gallery template for any type from scratch.

**Example:**

```html
<gallery>
  <div *galleryItemDef="let item; type as type">
    <div *ngIf="type === 'image'">
      <img [src]="item.src">
    </div>
    <div *ngIf="type === 'video'">
      <video>  
        <source src="item.src">
      </video>
    </div>
  </div>
</gallery>
```

### GalleryImageDef

`galleryImageDef`: applies only on image items - the image will still be displayed, but this adds an custom inner template, useful to add text overlay on top of the image.

**Example:**

```html
<gallery>
  <ng-container *galleryImageDef="let item; let active = active">
    <span *ngIf="active" @slideAnimation class="item-text">
      {{ item?.alt }}
    </span>
  </ng-container>
</gallery>
```

### GalleryThumbDef

`galleryThumbDef`: applies on all thumbnails types, image will still displayed, but adds an custom inner template.



**Example:** the following adds a Youtube icon on Youtube thumbnail and video icon on video thumbnails:

```html
<gallery>
  <ng-container *galleryThumbDef="let item; let type = type">
    <span *ngIf="type === 'youtube'" class="item-type">
      <fa-icon [icon]="youtubeIcon" size="lg"></fa-icon>
    </span>
    <span *ngIf="type === 'video'" class="item-type">
      <fa-icon [icon]="videoIcon" size="lg"></fa-icon>
    </span>
  </ng-container>
</gallery>
```

#### Additional context properties that comes with `GalleryItemDef`, `GalleryImageDef` and `GalleryThumbDef` are:

```ts
{
  /** Index of the item. */
  index?: number;

  /** The type of the item, default ones are 'image', 'video', 'youtube', 'iframe' */
  type?: string;

  /** True if this item is the active one. */
  active?: boolean;

  /** The number of total items. */
  count?: number;

  /** True if this item is first. */
  first?: boolean;

  /** True if this item is last. */
  last?: boolean;
}
```

### GalleryBoxDef

`galleryBoxDef` Adds a single static template on top of the gallery items

```html
<gallery>
  <div *galleryBoxDef="let state = state; let config = config">
    {{ state.currIndex + 1 }} / {{ state.items.length }}
  </div>
</gallery>
```

Available context variables are `state` and `config`

> You can use these directives on DOM elements and components or even `ng-container` and `ng-template`