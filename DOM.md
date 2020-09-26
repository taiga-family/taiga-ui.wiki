A set of tools for easy DOM manipulations

[tuiCustomEvent](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/custom-event.ts) — generates a custom event

[getActualTarget](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/get-actual-target.ts) — returns target of event from Shadow Root if it was inside it. Otherwise returns `target` from common DOM event

[getClipboardDataText](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/get-clipboard-data-text.ts) — returns a text from `data` of `clipboardEvent`. Works also in IE and Edge browsers

[getClosestElement](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/get-closest-element.ts) — returns nearest parent element matched with selector. Otherwise returns `null`

[getDocumentOrShadowRoot](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/get-document-or-shadow-root.ts) — returns node's shadowRoot if there is. Otherwise returns `Document` object

[getScrollableParent](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/get-scrollable-parent.ts) — get the closest parent element with scroll

[isElementAtPoint](https://github.com/TinkoffCreditSystems/taiga-ui/blob/main/projects/cdk/utils/dom/get-scrollable-parent.ts) — checks the point to be inside an element

### How to use

```
import {isElementAtPoint} from '@taiga-ui/cdk';

// ...
isAtPoint = isElementAtPoint(element, point.x, point.y)
// ...
```
