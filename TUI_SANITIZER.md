from `@taiga-ui/core`

Custom [`Sanitizer`](https://angular.io/api/core/Sanitizer) used by Taiga UI features.

For example it is used for inlining SVG icons because Angular built-in [`DomSanitizer`](https://angular.io/api/core/DomSanitizer) doesn't handle SVG.

You can add [ng-dompurify](https://github.com/TinkoffCreditSystems/ng-dompurify) to use [DOMPurify](https://github.com/cure53/DOMPurify) or provide your own implementation.