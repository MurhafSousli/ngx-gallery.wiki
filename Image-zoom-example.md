**The image zoom feature is not built-in feature in @ngx-gallery**! however, you can integrate any image zoom plugins in the gallery.

Here is a [stackblitz example](https://stackblitz.com/edit/ngx-gallery-imageviewer) how to integrate [ngx-imageviewer](https://github.com/hallysonh/ngx-imageviewer)

```xml
<gallery id="basic-test" fluid [items]="items" [itemTemplate]="itemTemplate" [gestures]="false"></gallery>

<ng-template #itemTemplate let-index="index" let-type="type" let-data="data" let-currIndex="currIndex">
  <ng-container *ngIf="type === 'imageViewer' && index === currIndex">

    <ngx-imageviewer [src]="data.src"></ngx-imageviewer>

  </ng-container>
</ng-template>
```