**The image zoom feature is not implemented yet in this @ngx-gallery**! however, you can use other image zoom plugins in the gallery.

Here is a [stackblitz example](https://stackblitz.com/edit/ngx-gallery-imageviewer) how to integrate [ngx-imageviewer](https://github.com/hallysonh/ngx-imageviewer)

```ts
<ng-template #itemTemplate let-index="index" let-type="type" let-data="data" let-currIndex="currIndex">
	<span *ngIf="type === 'imageViewer' && index === currIndex" [@slideAnimation] class="item-text">

    <ngx-imageviewer [src]="data.src"></ngx-imageviewer>

  </span>
</ng-template>
```