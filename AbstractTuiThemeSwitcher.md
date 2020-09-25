An abstract class for dynamic theme switching. 

Extend it with your component and use `encapsulation: ViewEncapsulation.None` so your styles are globally applied.

Then you can use `*ngIf` on your component to toggle theme — this abstract class will remove component styles from `head`
if component is removed.